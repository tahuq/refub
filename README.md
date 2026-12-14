# refub

refub validates UUIDs and IDs for case fold and reports problems in a stable, sortable format.

Case fold checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/refub
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx refub sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: UUID version 7 is time-ordered, version 4 is random; and separately, some systems store UUIDs with braces or without hyphens.

## Checks

- The nil UUID (all zeros) often slips through validation.
- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[FIXABLE] refub identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] refub identifier=2 some systems store UUIDs with braces or without hyphens
[WARN] refub identifier=3 the nil UUID (all zeros) often slips through validation
[WARN] refub identifier=4 uppercase and lowercase hex forms denote the same UUID
[WARN] refub identifier=5 ULIDs use Crockford base32 and sort lexically by time
[WARN] refub identifier=6 byte order of UUIDs differs in some Microsoft formats
[OK] refub identifier=7 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
