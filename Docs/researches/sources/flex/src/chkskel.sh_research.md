# Research: sources/flex/src/chkskel.sh

## Purpose
This validation script checks that a generated skeleton header contains the expected number of section delimiters. It acts as a lightweight sanity gate in the skeleton-generation pipeline.

## Important APIs/data structures
- Accepts exactly one positional argument: the file to validate.
- Uses `grep -c '^  "%%'` to count skeleton section lines.
- Exits with status `2` when the expected count of `6` is not met.

## Control flow
- Verifies argument count.
- Counts matching delimiter lines in the target file.
- Emits an error and nonzero exit code if the count is wrong.

## Dependencies
- Depends on POSIX shell and `grep`.

## Integration points
- Invoked by `src/Makefile.am` immediately after `mkskel.sh` generates `cpp-flex.h`, `c99-flex.h`, and `go-flex.h`.

## Risks
- The check is intentionally shallow; it can pass malformed skeletons that still have six delimiter lines.
- It is tightly coupled to the formatting emitted by the skeleton generator.

## Test/build signals
- Its use in build rules indicates generated skeleton structure is important enough to fail the build early on obvious corruption.
