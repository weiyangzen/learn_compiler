# Research: sources/cmake/Source/cmInstallCxxModuleBmiGenerator.cxx

## Purpose
Implements install-script generation for prebuilt C++ module BMI artifacts by including per-configuration helper scripts generated elsewhere.

## Important APIs/Data Structures
- Constructor stores target name, destination, file permissions, optional flag, and marks `ActionsPerConfig = true`.
- `Compute` resolves the `cmGeneratorTarget` locally first, then globally.
- `GetScriptLocation` derives a config-specific helper script under the target’s CMF support directory.
- `GenerateScriptForConfig` emits `include(<script> OPTIONAL)`.

## Control Flow
At compute time the generator binds itself to a target and local generator. For each configuration it derives the helper-script path from the target support directory and includes that script if present, rather than emitting direct `file(INSTALL)` statements itself.

## Dependencies
Depends on `cmInstallGenerator`, `cmGeneratorTarget`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmGeneratorExpression`, and `cmScriptGenerator`.

## Integration Points
Works with target-side C++ module support that precomputes install snippets. `cmInstallCommand.cxx` creates this generator for `CXX_MODULES_BMI` sections.

## Risks
This generator assumes the target-specific helper scripts are created elsewhere and named exactly as expected. Missing scripts degrade to silent no-op because the include is marked `OPTIONAL`.

## Test/Build Signals
Tests should verify helper-script path formation and installation across configs, especially when targets are discovered through the global generator rather than locally.
