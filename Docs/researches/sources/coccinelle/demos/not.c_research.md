# Research: sources/coccinelle/demos/not.c

## Purpose
A negative-match demo containing repeated `this(..., x)` calls plus similar `bar` and `foo` calls. It is useful for rules that need to exclude or negate specific callees while leaving neighbors intact.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `this`, `bar`, `foo`.

## Control Flow
`main` performs six calls in fixed order with one local variable. Because there is no branching, the only discriminant is the callee name and argument form.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `this`, `bar`, `foo`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
