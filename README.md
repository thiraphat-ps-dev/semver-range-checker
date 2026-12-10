# Semver Range Checker

Type an npm version range such as `^1.2.3` and see what it really allows: the comparators it expands to, which versions match, whether two ranges can agree, and what a package.json lets in.

**Live:** https://thiraphat-ps-dev.github.io/semver-range-checker/

One HTML file. No build step, no dependencies, no network requests. The semver logic is written into the page and follows [node-semver](https://github.com/npm/node-semver), the parser npm, pnpm and Yarn use.

## What it does

- **Explain a range.** The normalized comparator sets exactly as `semver.validRange()` prints them, how each token expands (`^0.2.3` becomes `>=0.2.3 <0.3.0-0`), a plain sentence ("any 1.x from 1.2.3 up, never 2.0.0"), and the allowed intervals on a number line. Dependency specs that are not ranges are recognised too: tags, git, URLs, files, `workspace:`, `npm:` aliases.
- **Which versions match.** Paste versions one per line, the JSON from `npm view <pkg> versions --json`, or a table. You get the highest match (what an install would pick), the lowest, the first version excluded above the pick, and for every version that does not match, the comparator that fails.
- **Compare versions.** Sorts a list the way `semver.sort()` does and gives the reason for every step: why `1.0.0-alpha.9 < 1.0.0-alpha.10`, why `1.0.0-rc.1 < 1.0.0`, numeric against alphanumeric identifiers, and build metadata being ignored.
- **Two ranges.** Do they overlap (the peer dependency question), is one a subset of the other, what is left when both must hold, with a concrete version that satisfies both, all on one number line.
- **package.json check.** Paste a whole package.json or a `dependencies`, `peerDependencies` or `overrides` block. Each spec gets its kind (range, exact pin, tag, git, URL, file, workspace, alias), what it allows, and notes.
- **Bump helper.** What `semver.inc()` returns for `major`, `minor`, `patch`, `premajor`, `preminor`, `prepatch`, `prerelease` and `release`, with an optional prerelease identifier.

Options: `includePrerelease` and `loose`.

## Traps it points out

- `^0.2.3` only allows patch updates, and `^0.0.3` allows one version. Below 1.0.0 the caret is much narrower than people expect.
- `~1` allows minor updates, `~1.2` and `~1.2.3` allow patch updates only.
- A bare `1` or `1.2` is a range, not a version. `>1` means `>=2.0.0` and `<=1.2` means `<1.3.0`.
- A space means AND, `||` means OR. A comma is not a separator.
- A prerelease version only matches when a comparator has a prerelease on the same major.minor.patch, so `1.3.0-beta.1` does not satisfy `^1.2.3`.
- `>=1.0.0` has no upper limit. `*` and `latest` accept anything.
- npm reads package.json ranges in loose mode, and loose mode drops the parts it cannot parse without an error: `>=1.0.0, <2.0.0` is read as `<2.0.0`.
- `1.2.3-2.0.0` is one version with a prerelease tag. A hyphen range needs spaces.
- `workspace:` is a pnpm, Yarn and Bun protocol. npm rejects it.

## How it was checked

The reference is the real `semver` package: version 7.8.5 as bundled with npm, and 7.8.6 from a project's `node_modules`. The page's functions were extracted and run in Node against it.

- **Differential fuzzing: 1,262,184 comparisons per run, 0 mismatches**, against 7.8.5 and again against 7.8.6 with different seeds. That includes `satisfies` on 360,000 (version, range) pairs with and without `includePrerelease` and `loose`, where ranges come from a grammar covering every operator, x-ranges, hyphen ranges, carets and tildes on 0.x and 0.0.x, partial versions, prerelease comparators, `||`, odd whitespace and deliberately invalid input. Also compared: `validRange` output and the parsed comparator sets (24,000 each), `maxSatisfying` and `minSatisfying` (24,000 each), `minVersion` (18,000), `valid`, `clean` and `parse` (24,000 each), `inc` for every release type with identifiers and bases (180,000), `coerce` (15,130), `compare`, `rcompare` and `compareBuild` (120,000 each), `diff` (20,000), `sort` and `rsort`, `intersects` and `subset` (60,000 each). Both sides had to reject the same strings.
- **Real specs.** 11,630 dependency specs (2,093 distinct) collected from 998 package.json files on one machine. `validRange` matched on every spec under all four option sets (46,520 checks), `satisfies` matched on 105,216 real version and spec pairs, and the spec kind matched `npm-package-arg` on all of them plus over 100 synthetic git, URL, file, alias and protocol specs.
- **The other modes: 651,019 checks, 0 failed.** Highest and lowest match against `maxSatisfying` and `minSatisfying`, every "fails comparator X" reason re-checked against the real package, sort order and each step's reason, overlap and subset answers, the combined range sampled against "A and B", every bump row against `semver.inc`, and the package.json check on 868 real files (11,639 entries).
- **The number line.** 98 drawings were read back from the generated SVG in headless Edge and compared with the comparator sets of the real package at 4,224 probe versions, on and next to every boundary.
- **The page itself** in headless Edge: every sample under every option combination (86 renders) and 102 renders of hostile input (markup, script, very long strings) with no script errors and nothing injected; a 5,000 version list rendered in 42 ms with the first 400 rows and 158 ms with all rows, layout included; no horizontal scrolling and no element past the edge in a 375px wide frame across 194 layouts.

Two things the tests showed that differ from what the documentation suggests: `semver.validRange('^0.0')` prints `<0.1.0-0`, not `>=0.0.0 <0.1.0-0`, because a `>=0.0.0` comparator is dropped; and `semver.intersects()` can return true when no version satisfies both ranges (`<1.0.0` and `>=1.0.0-alpha`), so the page also looks for a concrete version and says when it finds none.

## Limits

- It follows semver 7.x. Older majors print ranges differently (6.x writes `<2.0.0` where 7.x writes `<2.0.0-0`).
- "What an install would pick" is the highest matching version in the list you paste. npm prefers the version tagged `latest` when it is inside the range, and lockfiles, overrides and deprecations can change the result.
- The number line is ordinal, not proportional, and shows the comparator bounds. The prerelease rule cannot be drawn as an interval, so it is explained in text.
- The combined range of two ranges is computed from the bounds. With prerelease comparators involved, check a concrete version.
- Spec kinds follow `npm-package-arg` as it behaves on Windows, where a path may use backslashes. `catalog:`, `link:`, `portal:`, `patch:` and `jsr:` are named but not resolved.
- node-semver's own test fixtures were not available on the test machine, so they were not run.
- Only checked in a Chromium browser.

## Credits

The semver logic is a port of the algorithms in [node-semver](https://github.com/npm/node-semver) (ISC License, Copyright (c) Isaac Z. Schlueter and Contributors). Its notice is kept in the source.

## License

MIT
