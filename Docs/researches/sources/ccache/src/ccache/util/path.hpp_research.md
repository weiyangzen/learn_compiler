# Research: sources/ccache/src/ccache/util/path.hpp
## Purpose
This header declares utility functions for path normalization, path-prefix checks, executable naming, current-directory presentation, and relative-path derivation.

## Important APIs/Data Structures
Notable APIs are `add_exe_suffix`, `apparent_cwd`, `lexically_normal`, `make_relative_path`, `path_starts_with`, `add_extension`, `with_extension`, and the `pstr` alias to `PathString`.

## Control Flow
Most runtime logic is implemented in `path.cpp`, while the header provides small inline helpers for path extension manipulation, `/dev/null` detection, and “is full path” checks with Windows-aware separator handling.

## Dependencies
It depends on `pathstring.hpp` and, on Windows, `string.hpp` for case-folding. Standard dependencies are filesystem, strings, and vectors.

## Integration Points
The entire util layer relies on this module for reliable path comparisons and for converting `std::filesystem::path` into C API strings via `pstr`.

## Risks
Path semantics differ materially across platforms, especially around case sensitivity and drive syntax. The header exposes that complexity directly to callers through cross-platform helper functions.

## Test/Build Signals
Compilation needs both POSIX and Windows branches to stay healthy. Runtime checks should validate case-insensitive prefix behavior and relative-path derivation.
