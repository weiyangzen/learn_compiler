# Research: sources/coccinelle/demos/pythontococci.c

## Purpose
A bridge-style demo for generating semantic patches from Python-derived findings. It provides one call with an identifier argument and one unrelated call as a simple conversion target.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`, `bar`.

## Control Flow
`main` only calls `foo(a0)` and `bar()`, so conversion logic can focus on call recognition rather than control flow.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `bar`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
