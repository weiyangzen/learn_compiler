# Research: sources/cmake/Source/cmGlobalGhsMultiGenerator.cxx

## Purpose
`cmGlobalGhsMultiGenerator.cxx` implements the Green Hills MULTI global generator. It adapts the base generator pipeline to emit `.gpj` project files, custom BOD customization files, Green Hills build commands, and extra IDE targets tailored to `gbuild`.

## Important APIs/Data Structures
- Static generator metadata includes `FILE_EXTENSION` (`.gpj`), `DEFAULT_BUILD_PROGRAM`, and `CHECK_BUILD_SYSTEM_TARGET`.
- `CreateLocalGenerator` constructs `cmLocalGhsMultiGenerator`, tying this global generator to its directory-level emitter.
- Toolchain/platform configuration lives in `SetGeneratorToolset`, `SetGeneratorPlatform`, `EnableLanguage`, `FindMakeProgram`, and helper `GetToolset`.
- Project-file emission is split across `WriteFileHeader`, `WriteTopLevelProject`, `WriteMacros`, `WriteHighLevelDirectives`, `WriteSubProjects`, `WriteTargets`, and `WriteProjectLine`.
- Dependency ordering for GHS-specific target project emission uses `ProjectTargets`, `TargetCompare`, `OrderedTargetDependSet`, `ComputeTargetBuildOrder`, and `VisitTarget`.
- IDE helper targets are added through `AddAllTarget`, `AddCheckTarget`, and `AddExtraIDETargets`.

## Control Flow
- Construction sets `SetGhsMultiIDE(true)` in the shared `cmState`.
- `SetGeneratorToolset` resolves a toolset directory, computes the concrete `gbuild` path, checks it against any cached `CMAKE_MAKE_PROGRAM`, and caches both the build tool path and a system-version marker.
- `SetGeneratorPlatform` synthesizes `GHS_PRIMARY_TARGET` from the requested platform or a default `arm` architecture plus `GHS_TARGET_PLATFORM`.
- `EnableLanguage` stamps `CMAKE_SYSTEM_NAME=GHS-MULTI` and `GHSMULTI=1` before delegating to the base language-enablement flow.
- `Generate` first runs the base `cmGlobalGenerator::Generate`, then emits one top-level `.top.gpj` per project root and writes `custom_rule.bod` plus `custom_target.bod` into `CMakeFiles/`.
- `OutputTopLevelProject` computes the transitive closure of project targets through the shared global dependency graph, sorts them, writes the top-level project file, generates per-target `.tgt.gpj` files, and appends predefined/non-predefined subprojects.
- `WriteTargets` computes a target-specific build order via `ComputeTargetBuildOrder`; a detected cycle is reported as an error.
- `GenerateBuildCommand` builds a single `gbuild` invocation with optional `-parallel`, `-top`, target `.tgt.gpj` arguments, `-clean`, and `-commands` flags.
- `AddCheckTarget` constructs a utility target and custom command that removes a stamp file, reruns CMake with `-S/-B`, and touches the stamp file; unlike many generators, it is intentionally not wired into `ALL_BUILD` because the tool cannot reload updated project files mid-build.

## Dependencies
- Depends on `cmLocalGhsMultiGenerator` and `cmGhsMultiGpj` for directory-level Green Hills file generation primitives.
- Uses `cmGeneratedFileStream` for copy-if-different file emission and `cmSystemTools` for globbing, path comparison, command construction, and error reporting.
- Reuses the base generator's `ProjectMap`, `GetTargetsForProject`, `GetTargetDirectDepends`, `UseFolderProperty`, and predefined-target folder logic.
- Interacts with `cmCustomCommand`, `cmTarget`, and `cmGeneratorTarget` when synthesizing the regeneration check target.

## Integration Points
- The file plugs into the generic factory system through `GetDocumentation` and the corresponding header's `NewFactory`.
- It relies on shared dependency data from `cmGlobalGenerator` but overlays Green Hills-specific file naming and project ordering.
- Build invocation uses the common `cmake --build` pathway through `GenerateBuildCommand`; users of generic build APIs still reach this implementation when the selected generator is Green Hills MULTI.

## Risks
- `FindMakeProgram` intentionally does almost nothing because tool discovery is deferred to toolset resolution; consumers that expect eager build-tool validation may get later failures.
- Toolset detection via directory globbing chooses `output.back()`, which effectively trusts filesystem ordering as "latest" and may not be semantically correct for versioned toolset directories.
- `AddCheckTarget` warns that glob-verify pre-check scripts are not run by `gbuild`, so file(GLOB CONFIGURE_DEPENDS) behavior is weaker than in generators that support such regeneration hooks.
- The DFS in `VisitTarget` detects cycles and returns a boolean, but error handling in callers only logs a generic cycle message rather than rich cycle diagnostics.

## Test/Build Signals
- Cached `CMAKE_MAKE_PROGRAM`, `GHS_PRIMARY_TARGET`, `GHSMULTI`, and `CMAKE_SYSTEM_NAME` values are concrete configuration outputs to validate.
- Successful generation should produce `.top.gpj`, `.tgt.gpj`, `custom_rule.bod`, `custom_target.bod`, and a regeneration stamp rule under `CMakeFiles/`.
- Cycle detection, missing toolset roots, mismatched cached build tools, and missing user-specified toolset paths all emit hard configuration errors.
- `GenerateBuildCommand` behavior is testable through command-line shape: parallel flags, clean handling, explicit targets, and fallback to `ALL_BUILD.tgt.gpj`.
