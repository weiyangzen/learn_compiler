# Research: sources/cmake/Modules/CheckFunctionExists.cmake

## Purpose
Implements `CHECK_FUNCTION_EXISTS`, a legacy C/C++ link probe that tests whether a named function can be resolved by the current toolchain and required libraries.

## Important APIs/Data Structures
Public API: `macro(CHECK_FUNCTION_EXISTS FUNCTION VARIABLE)`. Important data are `MACRO_CHECK_FUNCTION_DEFINITIONS`, optional link/include arguments derived from `CMAKE_REQUIRED_*`, the selected source file name `_cfe_source`, and the probe payload `CheckFunctionExists.c` copied from `CMAKE_ROOT`.

## Control Flow
If the result variable is undefined, the macro constructs compile definitions containing the target function name, collects optional include paths, link options, libraries, and link directories, chooses a C or C++ wrapper source depending on which language is loaded, then calls `try_compile()` on the shared probe source. It caches `1` on success or an empty string on failure and emits `CHECK_PASS`/`CHECK_FAIL` messages unless the caller requested quiet mode.

## Dependencies
The module depends on either the C or CXX language already being enabled, on the companion probe source `CheckFunctionExists.c`, and on caller-supplied `CMAKE_REQUIRED_*` state for include and link customization.

## Integration Points
Projects use it for configure-time symbol availability checks, typically as a fallback when header-based probes are insufficient.

## Risks
This probe intentionally does not verify declarations and misses inline functions or macros, so it can report a linkable function even when including the right headers would still fail. It also has platform-specific blind spots such as Win32 calling-convention mismatches.

## Test/Build Signals
The internal cache variable is the primary signal, backed by the success or failure of the `try_compile()` link step.
