# Research: sources/cmake/Source/cmGlobalNMakeMakefileGenerator.cxx

## Purpose
`cmGlobalNMakeMakefileGenerator.cxx` implements the NMake-specific policy layer on top of the Unix makefile generator base. It configures the environment as Microsoft NMake, probes the `nmake` executable for version-dependent features, tailors build commands to NMake's capabilities, and provides diagnostics for Visual C++ shell setup.

## Important APIs/Data Structures
- The constructor sets build-environment flags such as `FindMakeProgramFile`, `ForceUnixPaths`, `ToolSupportsColor`, `UseLinkScript`, `DefineWindowsNULL`, `PassMakeflags`, `UnixCD`, `MakeSilentFlag`, and `ToolSupportsLongLineDependencies`.
- `EnableLanguage` defaults both `CMAKE_GENERATOR_CC` and `CMAKE_GENERATOR_CXX` to `cl`.
- `FindMakeProgram` delegates to the base build-tool discovery and then runs `nmake -?`, capturing stderr to extract a version string with `cmsys::RegularExpression`.
- `CheckNMakeFeatures` derives `NMakeSupportsUTF8` from the parsed version.
- `GenerateBuildCommand` injects `/nologo` and forces `NO_BUILD_PARALLEL_LEVEL`.
- `PrintBuildCommandAdvice` warns when the caller requests parallel jobs because NMake does not support them.
- `PrintCompilerAdvice` emits Visual Studio command-prompt guidance when `cl` is unavailable.

## Control Flow
- Construction marks the shared state as `WindowsShell` and `NMake`, and disables long-line dependency support because `nmake` breaks on `!` in those lines.
- `FindMakeProgram` first ensures `CMAKE_MAKE_PROGRAM` is known, then actively interrogates the selected executable. If the command fails it emits a fatal error; if it succeeds and the version banner matches, feature flags are updated.
- `CheckNMakeFeatures` sets UTF-8 BOM output support only for NMake versions 9 and newer, which feeds the header-declared `GetMakefileEncoding`.
- `GenerateBuildCommand` intentionally suppresses any attempt at parallel build flags and centralizes quiet mode through `/nologo`.
- `PrintBuildCommandAdvice` is the user-facing fallback when higher-level callers still request jobs > 1.

## Dependencies
- Inherits most makefile behavior from `cmGlobalUnixMakefileGenerator3`.
- Uses `cmSystemTools` for process execution and version comparison, `cmsys::RegularExpression` for parsing the NMake banner, and `cmState`/`cmMakefile` for environment and cache definitions.
- Shares the generic global-generator build-command pathway by returning `GeneratedMakeCommand` vectors.

## Integration Points
- `GetMakefileEncoding` in the header depends on this file's version probe and `NMakeSupportsUTF8` flag.
- The generator integrates with Visual C++ toolchains through seeded `cl` compiler defaults and tailored advice text.
- CMake's generic build entry points delegate into this implementation whenever the selected generator is `NMake Makefiles`.

## Risks
- Feature probing depends on `nmake -?` producing a recognizable version string on stderr; localization or banner changes could silently disable UTF-8 support detection.
- Forcing serial build commands is correct for classic NMake, but any future backend compatibility layer that adds parallelism would need explicit changes here.
- The constructor's `ToolSupportsLongLineDependencies = false` captures a known limitation, but downstream code must actually respect that flag to avoid broken makefiles.

## Test/Build Signals
- A successful `FindMakeProgram` run should discover `CMAKE_MAKE_PROGRAM`, execute `nmake -?`, and populate `NMakeVersion`; failure is fatal.
- Version-dependent encoding behavior is externally visible through generated makefile encoding: ANSI for older NMake, UTF-8 with BOM for version 9+.
- Build commands should always include `/nologo` and ignore requested parallel job counts, with an accompanying warning path in `PrintBuildCommandAdvice`.
- Missing `cl` availability should produce the specialized Visual Studio command-prompt guidance.
