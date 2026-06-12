# Research: sources/cmake/Source/cmInstallImportedRuntimeArtifactsGenerator.cxx

## Purpose
Implements installation rules for runtime artifacts of imported targets, including Apple bundle/framework special handling.

## Important APIs/Data Structures
- Regex constants identify `.framework`, `.app`, and `.bundle` container paths.
- Constructor stores target name, destination, permissions, and optional flag, and enables per-config actions.
- `Compute` resolves the imported target, preferring local `FindGeneratorTargetToUse` and falling back to the global generator.
- `GenerateScriptForConfig` branches on target type (`EXECUTABLE`, `SHARED_LIBRARY`, `MODULE_LIBRARY`).

## Control Flow
For each configuration the generator gets the imported target location and selects install behavior by target type. Apple bundles/frameworks/CFBundles are installed as whole directories with `USE_SOURCE_PERMISSIONS`. Non-framework shared libraries install the main library plus SONAME symlink if distinct and not the archived AIX shared-library case. Executables and modules emit normal install rules otherwise.

## Dependencies
Depends on `cmGeneratorTarget`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmGeneratorExpression`, `cmInstallType`, `cmStateTypes`, `cmsys::RegularExpression`, and `cmStringAlgorithms`.

## Integration Points
Created by `install(IMPORTED_RUNTIME_ARTIFACTS ...)` handling and also referenced by runtime dependency set items as an imported-target path source.

## Risks
This code is platform- and target-type-sensitive. Regex-based container extraction assumes canonical Apple artifact paths, and incorrect target resolution could accidentally accept non-imported targets.

## Test/Build Signals
Tests should cover imported executables, frameworks, bundles, CFBundles, SONAME side files, and AIX shared-library edge cases.
