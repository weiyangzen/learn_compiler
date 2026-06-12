# Research: sources/coccinelle/demos/ocaml1.c

## Purpose
Another two-call OCaml demo fixture. It duplicates the `ocaml.c` pattern and can be used to compare multiple rule scripts over identical syntax.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `f`.

## Control Flow
`main` only calls `f` twice and returns implicitly.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`.

## Integration Points
The file is a fixture for OCaml-backed Coccinelle scripting examples, where external scripts inspect the simple call patterns rather than relying on complex C semantics.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
