# Research: sources/cmake/Modules/FortranCInterface/Detect.cmake

## Purpose
This script is the active detection engine behind `FortranCInterface`. It decides when the probe project must be rebuilt, runs it with `try_compile()`, extracts embedded symbol markers from the resulting executable, interprets those markers with regexes, and writes the final mangling result cache.

## Important APIs/data structures
- Cache invalidation inputs: `Input.cmake`, `Output.cmake.in`, `CMakeLists.txt`, and the detector script itself.
- `try_compile(FortranCInterface_COMPILED PROJECT FortranCInterface TARGET FortranCInterface ...)`.
- Parsed symbol list: `FortranCInterface_SYMBOLS`.
- Regex patterns: `_global_regex`, `_global__regex`, `_module_regex`, `_module__regex`, plus reverse-order module variants.
- Output variables: `FortranCInterface_GLOBAL*`, `FortranCInterface_MODULE*`, `*_MACRO`, `*_FOUND`.

## Control flow
The script first configures `Input.cmake.in` into `Input.cmake`, then compares timestamps to decide whether detection can be skipped. If detection is needed, it invalidates prior verification cache entries and constrains macOS multi-arch probing to one architecture for simpler output.

It then `try_compile()`s the probe project in `Release`, loads the generated executable path from `exe-Release.cmake`, and scans the executable bytes with `file(STRINGS ... REGEX "INFO:...")`. The extracted symbol names are matched against global and module regex templates, including both module-then-symbol and symbol-then-module ordering. Once one of the patterns matches, the script records prefixes, middles, suffixes, case, and ordering. From those pieces it constructs preprocessor macro fragments and computes `GLOBAL_FOUND` / `MODULE_FOUND`. Finally it configures `Output.cmake` and reports a check result message.

## Dependencies
- Internal probe project: [`sources/cmake/Modules/FortranCInterface/CMakeLists.txt`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/FortranCInterface/CMakeLists.txt:1).
- Generated probe metadata: `exe-Release.cmake`.
- CMake features: `try_compile`, `file(STRINGS)`, regex matching, `configure_file`, `message(CHECK_START/CHECK_PASS/CHECK_FAIL)`.
- Policy dependency: `CMP0159` for `file(STRINGS)` updating `CMAKE_MATCH_<n>`.

## Integration points
`FortranCInterface.cmake` includes this script when it needs to populate `FortranCInterface_BINARY_DIR`. The generated `Output.cmake` becomes the stable interface consumed by later includes and by header/verification generation.

## Risks
- The detection logic depends on parsing executable contents for marker strings, which is clever but sensitive to optimizer/linker changes.
- Regex-based classification can misclassify if multiple candidate symbols coexist in surprising ways.
- Timestamp invalidation is practical but not exhaustive; hidden toolchain changes can still require manual cache cleanup.

## Test/build signals
Success is signaled by a passing “Detecting Fortran/C Interface” check and a generated `Output.cmake` containing `*_FOUND` flags and mangling fragments. Failure modes include failed `try_compile()`, missing executable extraction, no matching `INFO:symbol[...]` strings, or an incomplete global/module pair.
