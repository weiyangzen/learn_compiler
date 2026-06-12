# Research: sources/cmake/Source/cmInstallSubdirectoryGenerator.cxx

## Purpose
Implements the generator that includes a subdirectory's `cmake_install.cmake` from a parent install script when policy `CMP0082` uses new behavior.

## Important APIs/Data Structures
- Constructor stores the source `cmMakefile`, target binary directory, and backtrace context.
- `HaveInstall()` scans the subdirectory makefile's install generators to determine whether anything installable exists.
- `CheckCMP0082(...)` reports whether a subdirectory install is present.
- `GenerateScript(std::ostream&)` emits the conditional `include(...)` stanza.

## Control Flow
`HaveInstall` recursively inspects the subdirectory makefile's registered install generators. `GenerateScript` then short-circuits when `EXCLUDE_FROM_ALL` is set. Otherwise it checks `CMP0082`: `OLD/WARN` do nothing here because the old path is handled elsewhere, while `NEW` emits `if(NOT CMAKE_INSTALL_LOCAL_ONLY) include("<subdir>/cmake_install.cmake") endif()`.

## Dependencies
Depends on `cmInstallGenerator`, `cmMakefile`, `cmLocalGenerator`, `cmPolicies`, `cmScriptGenerator`, `cmSystemTools`, and `cmDiagnosticContext`.

## Integration Points
This file links parent and child install scripts. It is explicitly coordinated with `cmLocalGenerator::GenerateInstallRules()` for old-policy behavior.

## Risks
Policy-dependent split behavior means regressions can hide if only one policy mode is tested. The implementation assumes Unix-style slash normalization before emitting the include path.

## Test/Build Signals
Relevant signals are `EXCLUDE_FROM_ALL`, `CMP0082` old vs. new behavior, empty vs. non-empty child install generator lists, and `CMAKE_INSTALL_LOCAL_ONLY` gating.
