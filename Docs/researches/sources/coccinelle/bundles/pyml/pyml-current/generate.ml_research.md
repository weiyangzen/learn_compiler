# Research: sources/coccinelle/bundles/pyml/pyml-current/generate.ml

## Purpose
Code generator for PyML's wrapper layer, describing Python C-API symbols once and emitting OCaml externals, C declarations, dlsym tables, and stub glue.

## Important APIs/Data Structures
- Type model: `ty`, `arguments`, and `wrapper`.
- Large wrapper inventories: `wrappers`, plus version/Unicode-specific extension lists such as `wrappers_python2`, `wrappers_python3`, `wrappers_ucs2`, and `wrappers_ucs4`.
- Emitters: `print_external`, `print_pycaml`, `print_dlsym`, `print_declaration`, `print_stub`, and grouped `print_all_*` functions.
- `write_file` and the final `let ()` orchestrate file generation.

## Control Flow
The file defines metadata for many Python API symbols, classifies them by version/features, and then uses a set of pretty-printers to generate multiple output artifacts. The final entrypoint writes those generated source/include fragments to disk in a consistent batch.

## Dependencies
Depends on `Stdcompat`, standard formatting/string modules, and the local source tree that consumes generated files such as `pywrappers.ml` and `pyml_wrappers.inc`.

## Integration Points
This is the heart of PyML's FFI maintenance strategy: instead of hand-writing wrappers for each Python API symbol, the build runs this generator and compiles the emitted OCaml/C glue.

## Risks
Generator correctness is critical because many downstream files are derived from it. The wrapper inventories encode Python-version and Unicode-width subtleties, so stale symbol metadata can produce missing-symbol or ABI mismatch failures.

## Test/Build Signals
Successful execution of `generate`, successful compilation of the generated wrapper artifacts, and passing PyML tests are the effective validation signals. Because this is generated-code infrastructure, failures often surface downstream rather than in the generator itself.
