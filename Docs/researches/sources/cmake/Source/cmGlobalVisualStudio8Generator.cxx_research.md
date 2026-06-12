# Research: sources/cmake/Source/cmGlobalVisualStudio8Generator.cxx

## Purpose
Implements the Visual Studio 8-era generator layer that adds platform parsing, regeneration targets, deployment heuristics, and updated IDE flag mappings on top of the VS7 generator.

## Important APIs/Data Structures
- The constructor sets the generator display name and installs the VS8-specific extra flag table.
- `FindDevEnvCommand()` prefers `VCExpress.exe` from the VCExpress registry location before falling back to VS7 `devenv` lookup.
- `EnableLanguage(...)` detects `ASM_MASM`, records `MasmEnabled`, adds platform definitions, and then delegates to VS7 setup.
- `SetGeneratorPlatform(...)` and `ParseGeneratorPlatform(...)` parse a comma-separated generator-platform string whose first field may be the platform and later fields must be unique `key=value` pairs.
- `GetTargetFrameworkVersion`, `GetTargetFrameworkIdentifier`, and `GetTargetFrameworkTargetsVersion` expose default framework metadata.
- `AddCheckTarget()` builds the `ZERO_CHECK` target, emits `generate.stamp.list`, wires glob verification, and creates the custom command that reruns CMake with `--check-stamp-list`.
- `AddExtraIDETargets()` adds inherited IDE targets and makes every real target depend on `ZERO_CHECK` when regeneration is enabled.
- `NeedsDeploy(...)` and `TargetSystemSupportsDeployment()` decide whether a solution configuration should deploy a target.
- `NeedLinkLibraryDependencies(...)` enables `LinkLibraryDependencies` when a utility dependency points at an external MS project.
- `cmVS8ExtraFlagTable` expands the IDE flag mapping for calling conventions, PREfast, exception handling, and wchar settings.

## Control Flow
Platform parsing occurs during generator selection and validates all fields early with detailed fatal diagnostics. During generation, `AddExtraIDETargets` delegates to `AddCheckTarget`, which scans listfiles, writes stamp-list metadata, optionally adds glob verification as a pre-build step, and creates a custom command that reruns CMake when any tracked input changes. Deployment decisions happen later during solution generation by checking target type, explicit `VS_SOLUTION_DEPLOY` or `VS_NO_SOLUTION_DEPLOY` properties, and finally the generator’s platform support.

## Dependencies
- Inherits from `cmGlobalVisualStudio7Generator`.
- Uses `cmCustomCommand`, `cmGeneratorTarget`, `cmLocalVisualStudio7Generator`, `cmSourceFile`, and `cmTarget` to create regeneration targets.
- Depends on `cmPolicies`, `cmGeneratorExpression`, and `cmSystemTools` for policy-sensitive behavior, property evaluation, and command construction.
- Uses list/tokenization helpers and the global `cmake` instance for glob verification and warning-as-error flags.

## Integration Points
- Defines `CMAKE_VS_TARGET_FRAMEWORK_*` variables that downstream project writers can consume.
- Connects configure-time file dependency tracking to IDE builds through `ZERO_CHECK`.
- Reads target properties like `VS_SOLUTION_DEPLOY`, `VS_NO_SOLUTION_DEPLOY`, and `EXTERNAL_MSPROJECT` that are authored elsewhere in the project model.
- Serves as the base for VS10+ generator families that continue using this platform-parsing and regeneration pattern.

## Risks
- The generator-platform parser rejects duplicates and malformed fields aggressively; user-facing errors are clear but compatibility with loosely formatted inputs is intentionally low.
- `ZERO_CHECK` correctness depends on complete listfile and stamp tracking. Missing inputs here would create stale IDE builds.
- Deployment defaults still include legacy hardcoded platform behavior, which can surprise users unless explicit target properties are set.

## Test/Build Signals
- Configuration signal: malformed `CMAKE_GENERATOR_PLATFORM` strings should fail with deterministic diagnostics.
- Generation signal: successful generation should create `CMakeFiles/generate.stamp.list` and wire all build targets to `ZERO_CHECK` unless regeneration is suppressed.
- Build signal: when glob verification is enabled, `ZERO_CHECK` should include a `PRE_BUILD` step and set `VS_GLOBAL_DisableFastUpToDateCheck=true`.
- Project signal: external utility dependencies should cause link-library-dependency behavior to activate.
