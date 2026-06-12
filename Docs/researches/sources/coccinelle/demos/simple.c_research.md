# Research: sources/coccinelle/demos/simple.c

## Purpose
A starter demo with one plain `f("ca va")` call and one nested `f(g("ca va pas"))` call. It is small enough to illustrate match versus nested-match behavior immediately.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `f`, `g`.

## Control Flow
`main` performs two calls in sequence; the second nests a `g` invocation inside the `f` argument list.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`, `g`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
