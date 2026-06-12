# Research: sources/cmake/Source/cmInstallRuntimeDependencySetGenerator.cxx

## Purpose
Implements the install-script emitter for runtime dependency sets. The file turns a resolved dependency list variable into `file(INSTALL)`, `file(RPATH_*)`, `execute_process(install_name_tool ...)`, and optional strip actions, with separate Apple and non-Apple behavior.

## Important APIs/Data Structures
- `cmInstallRuntimeDependencySetGenerator::Compute(cmLocalGenerator*)` stores the `cmLocalGenerator` used for generator-expression evaluation and message reporting.
- `GenerateScriptForConfig(...)` is the main entry point. It evaluates install-name and RPATH expressions, emits a `foreach()` over the dependency list, and dispatches to Apple helpers.
- Helper methods `GenerateAppleLibraryScript`, `GenerateAppleFrameworkScript`, `GenerateInstallNameFixup`, and `GenerateStripFixup` encode platform-specific post-install logic.
- State is carried in `Type`, `InstallRPaths`, `InstallNameDir`, `Permissions`, `DepsVar`, `RPathPrefix`, `TmpVarPrefix`, and `LocalGenerator`.

## Control Flow
`Compute` only captures `lg`, so all real work happens during script generation. `GenerateScriptForConfig` first decides whether `CMAKE_INSTALL_NAME_TOOL` is available and whether install-name rewriting is allowed. It then evaluates generator expressions for install-name/RPATH values, opens a `foreach()` over the runtime dependency variable, and either emits Apple-specific install/fixup code or generic shared-library install rules. On Linux without Apple install-name handling, it additionally emits `file(RPATH_REMOVE)` or `file(RPATH_SET)` against the installed copy.

## Dependencies
Direct dependencies are `cmInstallGenerator`, `cmGeneratorExpression`, `cmScriptGenerator`, `cmLocalGenerator`, `cmMakefile`, `cmMessageType`, `cmInstallType`, and `cmake`.

## Integration Points
This generator plugs into CMake's install rule pipeline through the `cmInstallGenerator` base class. It expects an external runtime dependency discovery phase to populate `DepsVar` and the RPATH map prefix variables it references in generated script.

## Risks
An `INSTALL_NAME_DIR` that evaluates to an empty string is treated as a fatal error. Apple and Linux branches diverge materially, so platform coverage matters. The implementation assumes `Compute` ran first; otherwise `LocalGenerator` would be unset.

## Test/Build Signals
`ActionsPerConfig` is forced on, so per-config script generation is intentional. Good coverage points are Apple dylib/framework installs, Linux RPATH removal vs. setting, empty-expression filtering, and `CMAKE_INSTALL_DO_STRIP` handling.
