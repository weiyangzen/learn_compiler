# Research: sources/coccinelle/demos/python_iteration.c

## Purpose
A Python iteration/demo-analysis sample that propagates an error pointer through two helpers into a dereference. It is a compact interprocedural chain for scripts that walk calls or reason about tainted values.

## Important APIs/Data Structures
- Concrete call/definition surface includes `f`, `ERR_PTR`, `g`, `h`.

## Control Flow
`f` returns `ERR_PTR(foo)`, `g` returns `f()`, and `h` stores `g()` into `x` before dereferencing `x->foo`. The important path is the one-step wrapper chain followed by use.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`, `ERR_PTR`, `g`, `h`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
