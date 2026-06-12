# Research: sources/coccinelle/demos/fg2.c

## Purpose
Another copy of the `fg1.c` shape used as an additional fixture. Parallel fixtures like this are useful when demonstrating file-level grouping or ensuring a rule matches repeated top-level layouts consistently.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `keep1`, `keep2`.

## Control Flow
Like `fg1.c`, every function is a trivial constant-return leaf with no control-flow edges between functions.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `keep1`, `keep2`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
