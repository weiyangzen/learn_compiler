# Research: sources/gcc/gcc/rust/checks/errors/feature/contrib/regen

## Purpose
This convenience script reruns local feature-definition regeneration from the `contrib` directory.

## Important APIs/Data Structures
- Performs three actions: `cd` into its directory, remove `../rust-feature-defs.h`, and run `make all`.

## Control Flow
- It changes to the script directory to ensure relative paths in the makefile resolve correctly.
- Deletes the previous generated header before rebuilding.

## Dependencies
- Depends on the adjacent makefile and all of that pipeline's external tools.

## Integration Points
- Intended for maintainers updating the feature table from upstream Rust sources.

## Risks
- Unconditionally removes the current generated header before the rebuild succeeds.
- Inherits all network and toolchain risks from the makefile/fetch/parser pipeline.

## Test/Build Signals
- A successful `make all` run and regenerated `rust-feature-defs.h` are the observable signals.
