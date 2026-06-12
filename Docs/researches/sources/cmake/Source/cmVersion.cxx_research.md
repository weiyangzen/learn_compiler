# Research: sources/cmake/Source/cmVersion.cxx

## Purpose
Provides the core compiled implementation of CMake version queries by forwarding to generated version macros.

## Important APIs/Data Structures
Implements `cmVersion::GetMajorVersion`, `GetMinorVersion`, `GetPatchVersion`, `GetTweakVersion`, and `GetCMakeVersion`. All values come from `cmVersionConfig.h`.

## Control Flow
Each function is a simple accessor. The only notable policy is that `GetTweakVersion()` always returns `0`, so tweak-level versioning is intentionally not sourced from generated metadata here.

## Dependencies
Depends solely on `cmVersionConfig.h` and the declarations in `cmVersion.h`.

## Integration Points
This is the canonical runtime source for version strings and numeric components used by commands, diagnostic output, and packaging/version-reporting code.

## Risks
The implementation is trivial, so risk is mostly in generated-config correctness. The hardcoded tweak version means callers must not infer that a generated tweak field exists elsewhere unless this file is updated.

## Test/Build Signals
A successful build confirms the generated `cmVersionConfig.h` contract is present. Functional testing would normally compare returned values against the expected configured version string.
