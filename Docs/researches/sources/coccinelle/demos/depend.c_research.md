# Research: sources/coccinelle/demos/depend.c

## Purpose
A minimal dependency-ordering demo that sequences `aa()` before `c()` from `main`. It exists to give SmPL rules a tiny call-order sample with no distracting syntax.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `aa`, `c`.

## Control Flow
Execution is linear: `main` invokes `aa()` and then `c()` with no branching, loops, or local state. Any interesting behavior comes from how a semantic patch constrains ordering between these calls.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `aa`, `c`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
