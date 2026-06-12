# Research: sources/coccinelle/ocaml/Makefile

## Purpose
This Makefile registers the `ocaml` library subcomponent in the shared build system.

## Important APIs/Data Structures
- `LIBRARY=ocaml`
- `include ../Makefile.library`

## Control Flow
There is no local recipe logic; the common library make rules do the actual work.

## Dependencies
It depends on `../Makefile.library`.

## Integration Points
This Makefile ensures `coccilib.ml` and related OCaml scripting support artifacts are built as part of the project.

## Risks
All behavior is inherited from shared infrastructure, so local diagnosis is limited if builds fail.

## Test/Build Signals
The build system’s ability to produce the OCaml scripting library is the primary validation path.
