# Research: sources/coccinelle/demos/hello/helloworld.c

## Purpose
A classic hello-world sample kept under the demos tree as a trivial end-to-end input. It provides a known-good, low-noise translation unit for parser or tool smoke tests.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `printf`.

## Control Flow
`main` prints a fixed string and returns zero. No helper routines or conditional behavior are present.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `printf`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
