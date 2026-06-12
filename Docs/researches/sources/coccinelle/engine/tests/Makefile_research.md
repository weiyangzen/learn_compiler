# Research: sources/coccinelle/engine/tests/Makefile

## Purpose
This Makefile defines a tiny regression loop for the CTL-to-TeX engine executable. It verifies that sample semantic patches can be converted into LaTeX documents and compiled by `latex`.

## Important APIs/Data Structures
- Targets: `all`, `test1.tex`, `test2.tex`.
- Each target invokes `../engine <input> <output>` followed by `latex`.

## Control Flow
Running `make` builds both `test1.tex` and `test2.tex`. Each target depends on its source test file and the `../engine` executable, then generates a `.tex` file and compiles it with LaTeX.

## Dependencies
The Makefile depends on the engine binary from `sources/coccinelle/engine/main.ml` and a working `latex` command. The test inputs `test1` and `test2` are expected to live beside the Makefile.

## Integration Points
This is the most direct executable-level signal for `ctltotex.ml` and the CTL lowering pipeline. It couples parsing, CTL conversion, and document rendering.

## Risks
It assumes the binary is named `engine` and lives one directory up. It also depends on external LaTeX tooling, so build environments missing `latex` will fail even if the OCaml code is correct.

## Test/Build Signals
The file itself is the test/build signal: successful `make` proves the engine executable can produce compilable `.tex` for the included examples.
