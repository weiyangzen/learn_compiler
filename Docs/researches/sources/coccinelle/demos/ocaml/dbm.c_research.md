# Research: sources/coccinelle/demos/ocaml/dbm.c

## Purpose
A call-name corpus for OCaml demos built around `foo`, `foobar`, `barfoo`, and `bar`. It lets scripts test string or prefix matching over callees.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`, `foobar`, `barfoo`, `bar`.

## Control Flow
`main` issues four direct calls in sequence. The runtime structure is trivial; the callee-name variation is the signal.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `foobar`, `barfoo`, `bar`.

## Integration Points
The file is a fixture for OCaml-backed Coccinelle scripting examples, where external scripts inspect the simple call patterns rather than relying on complex C semantics.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
