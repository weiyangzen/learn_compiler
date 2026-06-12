# Research: sources/cmake/Source/Checks/cm_c11_thread_local.cmake

## Purpose
Implements the configure-time probe for C11 `_Thread_local` support and known broken compiler cases.

## Important APIs/Data Structures
- Key cache/result variables are `CMake_C11_THREAD_LOCAL_WORKS` and `CMake_C11_THREAD_LOCAL_BROKEN`.
- The script uses `try_compile` on `cm_c11_thread_local.c` and performs a diagnostic-text check for a known GCC/LCC failure mode.

## Control Flow
- The script only runs for compilers/toolchains where a C11 standard compile option exists and the compiler id matches the targeted set.
- It invokes `try_compile`, optionally forces the cached result to false if a known syntax-diagnostic pattern appears, then logs pass/fail output and sets the broken flag accordingly.

## Dependencies
- Depends on `cm_message_checks_compat.cmake` and the companion C source file.

## Integration Points
- Its result feeds broader compiler-feature gating in the CMake build configuration.

## Risks
- Diagnostic-string matching is inherently brittle and compiler-version specific.
- The probe only checks acceptance, not performance or runtime semantics of thread-local storage.

## Test/Build Signals
- Signals include the broken flag, pass/fail status messages, and appended output/error log entries.
