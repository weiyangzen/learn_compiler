# Research: sources/coccinelle/demos/vm.c

## Purpose
A tiny resource-lifetime demo with `kmalloc`, assignment to `r`, and `kfree`. It is suitable for matches over allocation/free pairing or virtual-memory-related API renames.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `kmalloc`, `kfree`.

## Control Flow
`main` allocates into `x`, writes `r = 15`, then frees `x`. No branches are present.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `kmalloc`, `kfree`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
