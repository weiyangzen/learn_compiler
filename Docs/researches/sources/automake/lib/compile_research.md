# Research: sources/automake/lib/compile

## Purpose
Wraps compilers that do not support `-c -o`, and also translates GCC-style arguments into Microsoft `cl`/`clang-cl`/`icl` forms when needed.

## Important APIs/Data Structures
Defines `func_file_conv`, `func_cl_dashL`, `func_cl_dashl`, and `func_cl_wrapper`. Main runtime state includes `ofile`, `cfile`, `cofile`, `lockdir`, `file_conv`, `lib_path`, `linker_opts`, and `shared`.

## Control Flow
The script handles `--help`/`--version`, dispatches Microsoft-family compilers into `func_cl_wrapper`, and otherwise scans arguments to remove only object-producing `-o` options. When no special handling is needed, it `exec`s the original compiler command. For legacy compilers, it compiles normally, then renames the produced object file to the requested destination. To make parallel builds safer, it serializes on a per-object lock directory before invoking the compiler.

## Dependencies
Requires POSIX shell utilities plus environment-specific converters like `cmd`, `cygpath`, and `winepath` for Windows path normalization. It expects a functioning compiler and, for Microsoft wrappers, appropriate library search semantics through `LIB`.

## Integration Points
Generated Automake build rules call this script when compiler capabilities are limited or when a Microsoft compiler toolchain needs GNU-style argument translation. Its path conversion logic closely parallels `ar-lib`, and both belong to the distributed helper-script set under `sources/automake/lib`.

## Risks
The lock-directory approach avoids many races but still documents a kill-time race between `mkdir` and `trap`. Argument rewriting for `cl` is heuristic and compiler-specific; unsupported flags may pass through incorrectly. The non-`cl` fallback only recognizes `.c` as the source trigger for `-c -o` emulation.

## Test/Build Signals
The script emits stable usage/version text and encodes several platform accommodations for Windows, MSYS, and MinGW. `scriptversion=2025-06-18.21` is a concrete build-helper revision marker. The lock-directory behavior is an explicit parallel-build signal.
