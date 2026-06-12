# Research: sources/coccinelle/demos/poscon.c

## Purpose
A position/constant demo built from one `f(0)` call followed by many `g(0)` calls. It gives location-sensitive rules repeated constant arguments to compare against one leading outlier.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `f`, `g`.

## Control Flow
`main` is a fixed-length call sequence with no locals or branching. Positional analysis matters more than execution semantics.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`, `g`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
