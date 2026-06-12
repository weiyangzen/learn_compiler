# Research: sources/ccache/unittest/test_core_common.cpp

## Purpose
This file tests miscellaneous helpers from `ccache/core/common.hpp`, focused on filesystem preparation and compiler-diagnostic rewriting.

## Important APIs/data structures
- `core::ensure_dir_exists`.
- `core::rewrite_stderr_to_absolute_paths`.
- `core::strip_ansi_csi_seqs`.
- `core::get_diagnostics_path_length`.
- `core::Fatal`, `util::DirEntry`, and filesystem canonicalization.

## Control flow
The suite first checks directory creation, including the fatal case where a file blocks the requested directory path. It then feeds a large synthetic diagnostic string through the stderr rewriter, covering GCC/Clang-style `file:line:col`, MSVC-style `file(line)`, colored diagnostics, nested “included from” lines, module diagnostics, and inline-expansion traces. Separate tests validate ANSI CSI stripping and path-length detection, including Windows drive-letter variants under `_WIN32`.

## Dependencies
It depends on `ccache/core/common.hpp`, `ccache/core/exceptions.hpp`, `ccache/util/direntry.hpp`, `ccache/util/file.hpp`, `ccache/util/filesystem.hpp`, `ccache/util/format.hpp`, doctest, and `testutil.hpp`.

## Integration points
These helpers affect user-facing diagnostics and cache setup. `rewrite_stderr_to_absolute_paths` is especially integrated with path canonicalization and compiler output normalization, which impacts reproducibility and debuggability.

## Risks
The diagnostic rewriting expectations are deliberately strict and encode many formatting details, including ANSI escape placement. Compiler vendors changing message formats or path quoting could require coordinated updates. The suite also depends on canonical path resolution in the local filesystem.

## Test/build signals
This suite signals whether ccache still normalizes diagnostics and prepares directories in ways expected by downstream logging and user tooling.
