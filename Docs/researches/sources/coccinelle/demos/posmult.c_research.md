# Research: sources/coccinelle/demos/posmult.c

## Purpose
A position-multiplicity demo involving two allocations and two null checks. It can support rules that reason about paired resource acquisition and error checking.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `ALLOC`.

## Control Flow
`main` initializes `x` and `y` to `NULL`, optionally assigns `x`, always assigns `y`, then returns early if either pointer is falsey. The two checks provide repeated guard structure over similar variables.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `ALLOC`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
