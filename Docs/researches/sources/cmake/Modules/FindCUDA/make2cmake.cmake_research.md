# Research: sources/cmake/Modules/FindCUDA/make2cmake.cmake

## Purpose
`make2cmake.cmake` is a helper script used by `FindCUDA.cmake` during build-time dependency generation. It converts an `nvcc -M` dependency file from makefile syntax into a small CMake script that defines `CUDA_NVCC_DEPEND`, allowing later `include()` calls to inject source/header dependencies back into the configure/build graph.

## Important APIs/data structures
- Inputs are passed as `-D` variables:
  - `input_file`
  - `output_file`
  - `verbose`
- `file(READ ...)` loads the raw dependency text.
- String rewrites normalize makefile formatting:
  - `string(REPLACE "\\ " " " ...)` unescapes spaces.
  - `string(REGEX REPLACE "^.* : " "" ...)` strips the target prefix.
  - `string(REGEX REPLACE "[ \\\\]*\n" ";" ...)` converts continuations/newlines into a list.
- `dependency_list` accumulates normalized, absolute, deduplicated file paths.
- `file(WRITE ...)` emits a generated script containing `SET(CUDA_NVCC_DEPEND ...)`.

## Control flow
1. Read the makefile-style dependency file.
2. If it is non-empty, normalize escaping and remove the left-hand target portion.
3. Split the remaining dependency payload into candidate file paths.
4. For each candidate:
   - trim leading spaces,
   - handle a special UNC-path repair case by prepending `/` when `nvcc` emitted a malformed network path,
   - drop nonexistent files, optionally warning in verbose mode,
   - discard directories,
   - convert surviving entries to absolute paths and append them.
5. Remove duplicates, sort the list, and serialize it into a generated CMake include file.

The output format is intentionally simple because it is later consumed by `include(<depend-file>)` inside `CUDA_INCLUDE_NVCC_DEPENDENCIES`.

## Dependencies
- Called from `FindCUDA/run_nvcc.cmake`.
- Uses only core CMake script commands (`file`, `string`, `list`, `foreach`, `get_filename_component`, `message`).
- Relies on `nvcc -M` output format remaining compatible with the regex cleanup logic.

## Integration points
- Produces the `.depend` file that `FindCUDA.cmake` includes on subsequent configure/build passes.
- Acts as the bridge between NVIDIA’s dependency output and CMake’s dependency tracking model.
- Verbose warnings integrate with `CUDA_VERBOSE_BUILD` / `verbose` plumbing from the parent build script.

## Risks
- The parser is regex-driven and tuned to the expected `nvcc -M` layout; changes in output format could silently produce incomplete dependency lists.
- UNC path repair is heuristic and only covers one malformed-path pattern.
- Nonexistent dependencies are dropped rather than causing failure, which can hide issues until later rebuild behavior becomes inconsistent.
- Directory entries are silently ignored, so malformed dependency records may go unnoticed.

## Test/build signals
- Main success signal is generation of an output script defining `CUDA_NVCC_DEPEND`.
- In verbose mode, warnings identify dropped nonexistent files.
- There are no assertions or fatal checks; failures typically manifest later as stale or missing rebuild triggers rather than an immediate configure error.
