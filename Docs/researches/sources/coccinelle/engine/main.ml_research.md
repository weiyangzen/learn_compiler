# Research: sources/coccinelle/engine/main.ml

## Purpose
This is a small standalone executable that parses a SmPL file, lowers its rules to CTL, and emits a TeX document. It is separate from the main `spatch` driver and appears aimed at inspecting CTL encodings.

## Important APIs/Data Structures
- Mutable CLI refs `in_file` and `out_file`.
- `anonymous` captures the two positional arguments.
- `main` orchestrates parsing, CTL conversion, and TeX output through `Parse_cocci.process`, `Asttoctl.asttoctl`, and `Ctltotex.totex`.

## Control Flow
`Arg.parse` consumes two anonymous arguments. The program requires an input file, calls `Parse_cocci.process !in_file None false` to obtain rule ASTs and auxiliary lowering data, maps `Asttoctl.asttoctl` over rules, then passes the result to `Ctltotex.totex`.

## Dependencies
It depends on the parser (`Parse_cocci`), CTL lowering (`Asttoctl`), and the TeX renderer (`Ctltotex`). It uses only basic `Arg` parsing for the frontend.

## Integration Points
The engine test Makefile invokes the compiled executable as `../engine test1 test1.tex`, so this file is the user-facing entrypoint for those TeX tests. It is a thin composition layer over deeper engine modules.

## Risks
There is no real option handling or validation beyond the input filename check. The empty `speclist` and positional-only interface make it brittle if callers provide too few or too many arguments.

## Test/Build Signals
`sources/coccinelle/engine/tests/Makefile` is the direct build signal for this executable. Successful LaTeX generation implies that parsing, CTL lowering, and TeX printing all composed correctly enough for documentation output.
