# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/generate-dune-rules

## Purpose
This shell script converts `configure.ac` declarations into generated Dune rules. Its job is to keep the Dune build aware of files that should be produced by running `tools/stdcompatpp.exe` over `.in` templates or remapped source/destination pairs.

## Important APIs/data structures
The main data outputs are `dune-rules.inc` and `_generated-files`. Key helper functions are `write_dune_rule`, which appends a `(rule ...)` stanza for one output, plus `genrule1` and `genrule2`, which translate one-path and `dst:src` forms from `AC_CONFIG_FILES`. The `source_type` switch distinguishes C-oriented templates (`*.c.in`, `*.h.in`) from OCaml-oriented inputs.

## Control flow
The script clears previous generated outputs, scans `configure.ac` for `AC_CONFIG_FILES`, strips the macro syntax with `sed`, and processes each entry in a `while read` loop. Each item is dispatched through either `genrule1` or `genrule2`, which in turn call `write_dune_rule` to append the corresponding Dune stanza and track the generated file name.

## Dependencies
Dependencies include a POSIX shell, `grep`, `sed`, and a `configure.ac` file using the expected `AC_CONFIG_FILES` pattern. The generated rules depend downstream on `tools/stdcompatpp.exe` because that executable is embedded directly into each rule's action.

## Integration points
This script ties the autotools-style configuration source of truth to Dune's rule format, reducing duplication between build systems. The `_generated-files` side output can also support later packaging or cleanup steps that need to know which files are derived.

## Risks
The parsing strategy is deliberately lightweight and assumes a narrow `configure.ac` formatting style; unusual macro formatting or multiline constructs could be missed. Because the script rewrites `dune-rules.inc` wholesale, any manual edits there will be lost on regeneration.

## Test/build signals
The key signal is whether the produced `dune-rules.inc` contains valid Dune syntax matching the current `configure.ac` entries. A secondary signal is whether Dune can then materialize the generated targets by running `tools/stdcompatpp.exe` with the selected `source_type`.
