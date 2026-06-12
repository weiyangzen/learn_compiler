# Research: sources/coccinelle/tools/obsolete/generate_dependencies.ml

## Purpose
Builds a dependency graph for C source files in a directory using Coccinelle’s C parser and symbol analysis helpers, then emits a `.dot` graph and a makefile-style dependency file.

## Important APIs/Data Structures
- `generate_dependencies dir` drives parsing and graph generation.
- `Parse_c.parse_cache` returns parsed C ASTs.
- `C_info.defined_stuff`, `used_stuff`, `extra_stuff` derive symbol metadata.
- `C_info.mk_global_definitions_index` and `build_graph` assemble cross-file dependency state.

## Control Flow
`main` expects one directory argument, calls `generate_dependencies`, glob-loads `*.c`, parses each file, normalizes external uses, validates duplicate globals, then writes `depgraph.dot` and `depcocci.dep`.

## Dependencies
Depends on `Common`, `Parse_c`, and `C_info`. It also relies on filesystem layout and cached parsing behavior.

## Integration Points
This is a standalone CLI utility under `tools/obsolete`; its outputs are intended for graph inspection and make-based downstream tooling.

## Risks
The glob pattern `*.[c]` is simplistic, directory-local only, and the tool is marked obsolete. Error handling is minimal, so parse failures or duplicate-definition issues abort the run.

## Test/Build Signals
No local tests or build hooks appear in the file. The only signal is successful CLI execution producing `depgraph.dot` and `depcocci.dep`.
