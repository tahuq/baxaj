# baxaj

A tiny TypeScript checker: heading levels for HTML pages, readable in one sitting.

Heading levels checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Browsers repair broken markup differently than strict parsers. That alone justifies a check. Add the fact that heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx baxaj sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.
- A canonical link only helps when it points to a reachable page.

## Setup

```sh
npm install github:tahuq/baxaj
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page.

## Example run

```
[OK] baxaj page=1 browsers repair broken markup differently than strict parser
[OK] baxaj page=2 heading levels are often skipped, which hurts navigation for
[WARN] baxaj page=3 inline event handlers block a strict content security policy
[WARN] baxaj page=4 the lang attribute affects hyphenation and screen reader voi
[WARN] baxaj page=5 relative links resolve against the base element when one is 
[WARN] baxaj page=6 a canonical link only helps when it points to a reachable pa
[WARN] baxaj page=7 browsers repair broken markup differently than strict parser
[FIXABLE] baxaj page=8 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
