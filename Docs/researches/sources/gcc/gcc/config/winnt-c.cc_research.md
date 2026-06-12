# Research: sources/gcc/gcc/config/winnt-c.cc

## Purpose
This file defines a single Windows-specific C-family target hook for C++ name handling: certain Win32 entry points should be treated as implicitly `extern "C"` even in C++ mode.

## Important APIs/data structures
- `winnt_implicit_extern_c(const char *ident)`: recognizes `wmain`, `DllMain`, `WinMain`, and `wWinMain`.
- `TARGET_CXX_IMPLICIT_EXTERN_C`: hook macro bound to that predicate.
- `struct gcc_targetcm targetcm = TARGETCM_INITIALIZER`: C-family hook table instance.

## Control flow
The hook compares the queried identifier against four hardcoded Windows entry-point names and returns true on a match. GCC C++ front-end logic then suppresses C++ mangling for those names.

## Dependencies
It depends on the C-family target hook interfaces from `c-family/c-target.h` and `c-family/c-target-def.h`, plus the generic GCC runtime.

## Integration points
The hook is consumed by the C++ front end for declarations with these names on Windows targets. It complements platform ABI expectations rather than backend code generation.

## Risks
The list is intentionally small and manual. If additional special entry points matter for a Windows ABI variant, they must be added here or users will get mangled names unexpectedly.

## Test/build signals
C++ tests that declare or define these entry points and inspect symbol names are the best signal. Build success of the hook table also confirms the targetcm API has not changed.
