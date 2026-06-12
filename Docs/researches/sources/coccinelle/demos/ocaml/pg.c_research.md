# Research: sources/coccinelle/demos/ocaml/pg.c

## Purpose
A sibling of `ocaml/dbm.c` that repeats the same call-name corpus in another directory. It likely exists so OCaml demos can be pointed at multiple input roots without changing the code shape.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`, `foobar`, `barfoo`, `bar`.

## Control Flow
Control flow is the same four-call linear sequence used in `dbm.c`.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `foobar`, `barfoo`, `bar`.

## Integration Points
The file is a fixture for OCaml-backed Coccinelle scripting examples, where external scripts inspect the simple call patterns rather than relying on complex C semantics.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
