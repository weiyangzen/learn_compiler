# Research: sources/coccinelle/demos/ocaml2.c

## Purpose
A slightly richer OCaml scripting fixture with conditionals and a label. It is useful when a script needs examples of guarded calls, expressions as arguments, and `goto` labels.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `f`.

## Control Flow
`main` first checks `f(3)` and jumps to `l`, then conditionally updates `x` after `f(x)`, then returns if `f(x+y)` succeeds, and finally reaches the labeled return.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`.

## Integration Points
The file is a fixture for OCaml-backed Coccinelle scripting examples, where external scripts inspect the simple call patterns rather than relying on complex C semantics.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
