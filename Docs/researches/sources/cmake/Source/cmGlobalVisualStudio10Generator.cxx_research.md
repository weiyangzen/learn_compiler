# Research: sources/cmake/Source/cmGlobalVisualStudio10Generator.cxx

## Purpose
`cmGlobalVisualStudio10Generator.cxx` implements the Visual Studio 10+ global generator family layer used by multiple Visual Studio backends. It handles system and platform initialization, parsing and validation of `CMAKE_GENERATOR_TOOLSET`, MSBuild and VCTargetsPath discovery, solution/project build command synthesis, rule-file naming, path-length diagnostics specific to VS10 IDE limitations, and loading of JSON-based flag tables for Visual Studio toolchains.

## Important APIs and data structures
- System and toolset initialization:
  - `SetSystemName(...)`
  - `SetGeneratorToolset(...)`
  - `ParseGeneratorToolset(...)`
  - `ProcessGeneratorToolsetField(...)`
  - `InitializeSystem(...)`
  - `InitializeWindows*` and `InitializeAndroid*` family methods
  - `InitializePlatform(...)`, `InitializePlatformWindows(...)`, `VerifyNoGeneratorPlatformVersion(...)`
- Generator lifecycle:
  - `CreateLocalGenerator(cmMakefile*)`
  - `Generate()`
  - `EnableLanguage(...)`
  - `FindMakeProgram(cmMakefile*)`
  - `FindMSBuildCommandEarly(cmMakefile*)`
- External-tool discovery:
  - `GetMSBuildCommand()`
  - `FindMSBuildCommand()`
  - `FindDevEnvCommand()`
  - `FindVCTargetsPath(cmMakefile*)`
- Build execution:
  - `GenerateBuildCommand(...)` synthesizes MSBuild or devenv invocations and handles package-restore decisions.
- Rule/output helpers:
  - `GenerateRuleFile(...)`
  - `PathTooLong(...)`
  - `Encoding()`
  - `GetToolsVersion()`
- Toolset and platform accessors:
  - `GetPlatformToolset*`, `GetSystemName()`, `GetSystemVersion()`, `GetWindowsTargetPlatformVersion()`, `TargetsWindowsCE()`, `TargetsWindowsPhone()`, `TargetsWindowsStore()`, `TargetsWindowsKernelModeDriver()`, `TargetsAndroid()`
- Flag-table loading:
  - `FindFlagTable(...)`
  - `LoadFlagTable(...)`
  - `GetClFlagTable()`, `GetCSharpFlagTable()`, `GetRcFlagTable()`, `GetLibFlagTable()`, `GetLinkFlagTable()`, `GetCudaFlagTable()`, `GetCudaHostFlagTable()`, `GetMarmasmFlagTable()`, `GetMasmFlagTable()`, `GetNasmFlagTable()`
  - static cache `loadedFlagJsonFiles`
- Important state:
  - toolset-related strings such as `GeneratorToolset`, `GeneratorToolsetVersion`, `GeneratorToolsetVersionProps`, CUDA and Fortran variants, custom flag-table directory, custom VC targets path, and platform defaults.
  - system booleans such as `SystemIsWindowsCE`, `SystemIsWindowsPhone`, `SystemIsWindowsStore`, `SystemIsWindowsKernelModeDriver`, `SystemIsAndroid`.
  - `MSBuildCommand` plus `MSBuildCommandInitialized`.
  - `LongestSource` path-length diagnostic record.
  - `AndroidExecutableWarnings`, `CudaEnabled`, `SupportsUnityBuilds`, `PlatformToolsetNeedsDebugEnum`.

## Control flow
1. Construction sets default JSON flag-table names for CUDA, CUDA host, MARMASM, and NASM support.
2. `SetSystemName()` stores `SystemName` and `SystemVersion`, then calls `InitializeSystem()`. Only if that succeeds does it delegate upward to the Visual Studio 8 generator layer.
3. `InitializeSystem()` dispatches on `SystemName`:
  - `Windows` uses `InitializeWindows()`;
  - `WindowsCE`, `WindowsPhone`, `WindowsStore`, `WindowsKernelModeDriver`, and `Android` each set a mode flag and invoke specialized initialization;
  - Tegra Android is selected via generator platform value `"Tegra-Android"`.
4. `SetGeneratorToolset()` performs most of the heavy validation:
  - enforces Windows CE toolset requirements;
  - parses `CMAKE_GENERATOR_TOOLSET` through `ParseGeneratorToolset()`;
  - early-outs in build mode;
  - discovers `VCTargetsPath` unless custom targets are already supplied;
  - validates `customFlagTableDir`;
  - probes `link.xml` for v140 debug enum behavior;
  - computes `SupportsUnityBuilds` from Visual Studio version and target files;
  - auto-detects CUDA toolset versions or validates a custom CUDA integration directory;
  - validates Fortran toolset values;
  - validates toolset minor-version compatibility and auxiliary props files;
  - publishes resolved settings as `CMAKE_VS_*` definitions on the current makefile.
5. `ParseGeneratorToolset()` tokenizes the toolset string by commas. The first field may be a plain toolset name; later fields must be `key=value`. Duplicate keys or malformed fields are fatal.
6. `ProcessGeneratorToolsetField()` handles known keys:
  - `cuda` accepts either a version string or a custom directory path;
  - `customFlagTableDir`, `fortran`, `version`, and `VCTargetsPath` set corresponding state;
  - unknown keys fail validation.
7. `EnableLanguage()` marks `ASM_NASM` and `CUDA` enablement flags, adds platform definitions, and delegates to the base Visual Studio generator layer.
8. `Generate()` wraps inherited project emission with post-pass diagnostics:
  - warns about Android executables that lack `ANDROID_GUI`;
  - warns when the longest observed source-reference path suggests the Visual Studio 10 IDE path-length bug may blank property dialogs;
  - marks `CMAKE_VS_NUGET_PACKAGE_RESTORE` as a used CLI cache entry when present.
9. `FindMakeProgram()` delegates to the base implementation and then publishes `CMAKE_VS_MSBUILD_COMMAND`.
10. `GetMSBuildCommand()` memoizes `FindMSBuildCommand()`, which primarily searches the registry under `MSBuild\\ToolsVersions\\<toolsversion>` and falls back to `MSBuild.exe`.
11. `FindVCTargetsPath()` is a notable control path:
  - it skips special internal test cases;
  - uses a persisted `VCTargetsPath.txt` cache if available;
  - otherwise creates a small probe `.vcxproj` under a CMake-versioned working directory;
  - invokes MSBuild on that project;
  - parses `VCTargetsPath=` from command output;
  - writes the detected path back to `VCTargetsPath.txt`.
12. `GenerateBuildCommand()` decides between MSBuild and devenv:
  - explicit caller preference for devenv/vcexpress forces that route;
  - otherwise it parses the solution or slnx content to detect Intel Fortran `.vfproj` projects, which also force devenv;
  - for normal MSBuild cases it builds per-target command lines, handles `clean`, resolves the actual project path, evaluates NuGet package restore behavior, injects configuration/platform/IDE version, configures `/m` parallelism and `/v:n` or `/v:m` verbosity, and returns one or more `GeneratedMakeCommand` objects.
13. Flag-table loading uses JSON files, caches parsed contents in `loadedFlagJsonFiles`, filters entries by minimum Visual Studio instance version when needed, and raises fatal errors when required tables are missing or unreadable.

## Dependencies
- Inherited generator stack: `cmGlobalVisualStudio8Generator`, `cmGlobalVisualStudio7Generator`, `cmGlobalVisualStudioGenerator`, `cmGlobalGenerator`.
- Local generation: `cmLocalVisualStudio10Generator`, `cmLocalGenerator`, `cmGeneratorTarget`, `cmSourceFile`, `cmMakefile`.
- Tool and file discovery: `cmSystemTools`, `cmsys::Glob`, registry access, regular expressions, and filesystem streams.
- XML and solution parsing: `cmXMLParser`, `cmXMLWriter`, `cmVisualStudioSlnParser`, `cmVisualStudioSlnData`.
- JSON flag-table parsing: `Json::Reader`, `Json::Value`, and `cmIDEFlagTable`.
- Utility support: `cmCryptoHash`, `cmVersion`, `cmMessageType`, `cmStringAlgorithms`, `cmext` string-view helpers.
- External environment dependencies:
  - Visual Studio / MSBuild installation,
  - Windows registry values,
  - installed VC targets and optional CUDA / Intel Fortran tooling.

## Integration points
- This file forms the middle layer for newer Visual Studio generators; subclasses such as the VS11 generator override platform-selection methods while reusing toolset parsing and MSBuild discovery here.
- It integrates tightly with `cmake --build` through `GenerateBuildCommand()`, which is the backend-specific runtime command generator.
- `FindVCTargetsPath()` bridges CMake generation with MSBuild evaluation semantics by creating and executing a probe project.
- JSON flag-table loading integrates this generator with CMake’s MSBuild template data under `Templates/MSBuild/FlagTables` and optional custom flag-table directories.
- Platform/toolset results are exported into makefile definitions like `CMAKE_VS_PLATFORM_TOOLSET`, `CMAKE_VS_PLATFORM_TOOLSET_CUDA`, and `CMAKE_VS_MSBUILD_COMMAND`, which other generator components can consume.

## Risks
- Toolset parsing is dense and stateful. Small formatting mistakes in `CMAKE_GENERATOR_TOOLSET` produce fatal errors, and invalid combinations can fail only after several environment probes.
- The code relies heavily on the Windows registry and installed Visual Studio layout. Broken or partial installs can cause configuration-time fatal errors.
- `FindVCTargetsPath()` depends on MSBuild output parsing. Changes in command output or probe-project behavior would break discovery.
- Build-command synthesis has many conditional paths: devenv fallback for Intel Fortran, package restore mode, Visual Studio version-specific restore support, and project-path resolution through solution parsing. These branches are easy places for regressions.
- The VS10 path-length diagnostic is heuristic. It warns based on the longest source path seen, which can generate false positives or miss edge cases.
- JSON flag tables are cached process-wide in `loadedFlagJsonFiles`, so changes on disk during a long-running process would not be picked up.

## Test/build signals
- Fatal/warning signals are explicit throughout the file:
  - unsupported platforms such as Windows Phone, Windows Store, or Android in this base class emit fatal errors;
  - invalid toolset syntax, duplicate keys, unknown fields, or missing custom directories emit fatal errors;
  - invalid or missing CUDA / Fortran / auxiliary toolset configuration also emits fatal errors;
  - package restore on unsupported Visual Studio versions emits a warning;
  - Android executable and VS10 path-length issues emit warnings during `Generate()`.
- External probe signals:
  - registry lookup for MSBuild path;
  - generated `VCTargetsPath.vcxproj` plus `MSBuild` execution;
  - solution or slnx parsing to detect `.vfproj` projects.
- Runtime build-command signals:
  - `/t:Clean`, `/t:Restore`, `/restore`
  - `/p:Configuration=...`
  - `/p:Platform=...`
  - `/p:VisualStudioVersion=...`
  - `/m` or `/m:<jobs>`
  - `/v:n` versus `/v:m`
- Artifact naming signals:
  - `.rule` files are placed under `CMakeFiles/<md5(path)>/...`
  - generated project files are written with UTF-8 encoding.
