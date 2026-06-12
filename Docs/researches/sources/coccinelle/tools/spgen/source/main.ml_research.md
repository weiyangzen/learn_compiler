# Research: sources/coccinelle/tools/spgen/source/main.ml

## Purpose
CLI front end for `spgen`, responsible for argument parsing and dispatch to either regression testing or normal generation.

## Important APIs/Data Structures
- Mutable option refs: `file`, `config`, `interactive`, `default`, `output`, `hide`, `test_dir`
- `speclist` defines the CLI flags
- `main` parses flags and calls `Spgen.run` or `Spgen_test.regression_test`

## Control Flow
Arguments are parsed through `Arg.parse`; `--test` short-circuits into regression mode, otherwise the code constructs `Spgen.options` and runs the generator on the provided source file.

## Dependencies
Uses the OCaml `Arg` module plus `Spgen` and `Spgen_test`.

## Integration Points
This is the binary entry point built by the surrounding makefiles and invoked by the install wrapper script.

## Risks
Option state is stored in global refs and there is minimal validation beyond what `Spgen.run` enforces. Interface behavior is tightly coupled to the exact CLI flag set.

## Test/Build Signals
The `--test` mode is the main built-in verification path; otherwise successful generation or standard `Arg` usage output are the observable signals.
