# Research: sources/coccinelle/demos/fg1.c

## Purpose
A tiny multi-function demo with one `main` and two `keep*` helpers that all return the same constant. It is suitable for rules that filter entry points while ignoring sibling functions.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `keep1`, `keep2`.

## Control Flow
Each function is a single return statement. There are no cross-calls, so all distinctions are purely top-level and name-based.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `keep1`, `keep2`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
