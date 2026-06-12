# Research: sources/cmake/Modules/CheckSymbolExists.cmake

## Purpose
Implements a more capable symbol probe than `CheckFunctionExists`, checking whether a symbol is declared or defined after including one or more headers.

## Important APIs/Data Structures
Public entry points: `macro(CHECK_SYMBOL_EXISTS SYMBOL FILES VARIABLE)` plus helper macros `__CHECK_SYMBOL_EXISTS_FILTER_FLAGS`, `__CHECK_SYMBOL_EXISTS_RESTORE_FLAGS`, and `__CHECK_SYMBOL_EXISTS_IMPL`. Important data include the generated `_CSE_SOURCE`, saved/restored compiler flag variables, and the list of headers supplied in `FILES`.

## Control Flow
The module prepares a generated source that includes the requested headers and references the target symbol, temporarily filters relevant flag variables, runs the actual probe through `__CHECK_SYMBOL_EXISTS_IMPL`, and then restores the original flags. It caches success or failure and logs the result.

## Dependencies
The implementation depends on generated probe source, active language/compiler state, and caller-specified `CMAKE_REQUIRED_*` configuration. The helper macros indicate careful handling of compiler flags around the probe.

## Integration Points
Projects use it for configure-time availability checks where header declarations matter, making it a more accurate choice than pure link-based function probes.

## Risks
Generated header-based probes are still sensitive to feature macros, header ordering, and language mode. Because the module edits and restores flag state, mistakes there can leak into later checks.

## Test/Build Signals
The cache variable requested by the caller is the main output signal, with configure messages and probe-source generation providing the supporting trace.
