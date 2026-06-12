# Research: sources/cmake/Source/cmGlobalVisualStudio10Generator.h

## Purpose
`cmGlobalVisualStudio10Generator.h` declares the Visual Studio 10+ global generator interface used by later Visual Studio backends. It defines the public capability surface for system selection, toolset handling, language enablement, build-command generation, platform accessors, MSBuild discovery, flag-table lookup, and Visual Studio-specific feature reporting.

## Important APIs and data structures
- Lifecycle and identity:
  - inheritance from `cmGlobalVisualStudio8Generator`
  - `IsVisualStudioAtLeast10()`
  - protected constructor `cmGlobalVisualStudio10Generator(cmake*, std::string const&)`
  - `CreateLocalGenerator(cmMakefile*)`
  - `Generate()`
  - `EnableLanguage(...)`
- System/toolset APIs:
  - `SetSystemName(...)`
  - `SetGeneratorToolset(...)`
  - `InitializeSystem(...)`
  - platform-specific initialization hooks for Windows, Windows CE, Windows Phone, Windows Store, kernel-mode driver, Tegra Android, and Android
  - `InitializePlatform(...)`, `InitializePlatformWindows(...)`, `VerifyNoGeneratorPlatformVersion(...)`
  - `ProcessGeneratorToolsetField(...)`
  - selection hooks `SelectWindowsCEToolset()`, `SelectWindowsPhoneToolset(...)`, `SelectWindowsStoreToolset(...)`
  - `FindAuxToolset(...)` with `AuxToolset` enum states `None`, `Default`, `PropsExist`, `PropsMissing`, `PropsIndeterminate`
- Build execution:
  - `GenerateBuildCommand(...)`
  - `FindMakeProgram(cmMakefile*)`
  - `FindMSBuildCommandEarly(cmMakefile*)`
  - `FindMSBuildCommand()`
  - `FindDevEnvCommand()`
  - `GetVSMakeProgram()`
- Accessors for resolved platform/toolset state:
  - `GetCustomVCTargetsPath()`
  - `GetPlatformToolset()`, `GetPlatformToolsetString()`
  - `GetPlatformToolsetVersionProps()`
  - `GetPlatformToolsetHostArchitecture()`, `GetPlatformToolsetHostArchitectureString()`
  - CUDA and Fortran accessors
  - `GetSystemName()`, `GetSystemVersion()`, `GetWindowsTargetPlatformVersion()`
  - mode booleans like `TargetsWindowsCE()`, `TargetsWindowsPhone()`, `TargetsWindowsStore()`, `TargetsWindowsKernelModeDriver()`, `TargetsAndroid()`
- Feature queries:
  - `IsNsightTegra()`, `GetNsightTegraVersion()`
  - `GetPlatformToolsetNeedsDebugEnum()`
  - `GetSupportsUnityBuilds()`
  - `IsStdOutEncodingSupported()`, `IsUtf8EncodingSupported()`, `IsScanDependenciesSupported()`
  - `IsMsBuildRestoreSupported()`, `IsBuildInParallelSupported()`
  - `SupportsShortObjectNames()`, `IsIPOSupported()`
- Output/diagnostic helpers:
  - `GenerateRuleFile(...)`
  - `PathTooLong(...)`
  - `Encoding()`
  - `GetToolsVersion()`
  - `GetApplicationTypeRevision()`
  - `GetAndroidApplicationTypeRevision()`
- Flag-table APIs:
  - `LoadFlagTable(...)`
  - getters for CL, CSharp, RC, LIB, Link, CUDA, CUDA host, MARMASM, MASM, NASM
  - name helpers `GetClFlagTableName()`, `GetCSharpFlagTableName()`, `GetRcFlagTableName()`, `GetLibFlagTableName()`, `GetLinkFlagTableName()`, `GetMasmFlagTableName()`, `CanonicalToolsetName(...)`, `FindFlagTable(...)`
- Key data members:
  - many resolved toolset/platform strings,
  - platform mode booleans,
  - `LongestSourcePath` record,
  - `MSBuildCommand`, `AndroidExecutableWarnings`, `CustomFlagTableDir`, `CustomVCTargetsPath`, `VCTargetsPath`, `CudaEnabled`, and `PlatformToolsetNeedsDebugEnum`.

## Control flow
1. The header shows a generator structured around a configurable platform/toolset resolution phase before actual project generation.
2. The intended sequence is:
  - select system name,
  - parse and validate generator toolset,
  - initialize platform-specific defaults,
  - discover MSBuild / VC targets,
  - enable languages,
  - run project generation,
  - later synthesize build commands.
3. Protected virtual initialization hooks let subclasses specialize only the parts that vary by Visual Studio release or target platform.
4. Build-command generation is treated as part of the same generator contract as project-file generation, allowing shared logic to choose between MSBuild and devenv.
5. The presence of a large accessor surface suggests that many downstream local-generator and project-writer components query this class for finalized toolset, platform, and feature state during emission.
6. The `AuxToolset` enum indicates a branchy control path for minor toolset version resolution, including cases where props files are missing or ambiguous.

## Dependencies
- Inherits from `cmGlobalVisualStudio8Generator`.
- Declares collaboration with `cmLocalGenerator`, `cmGeneratorTarget`, `cmMakefile`, `cmSourceFile`, `cmake`, and `cmIDEFlagTable`.
- Uses `cm::optional`, `cm::string_view`, and `cmBuildOptions`.
- Depends on standard containers such as `string`, `set`, and `vector`.

## Integration points
- `CreateLocalGenerator()` links the global generator to the Visual Studio 10 local generator implementation.
- The many `GetPlatformToolset*` and `Targets*` accessors are integration points for local project-file writers deciding which XML nodes, imports, and tool behaviors to emit.
- `FindMSBuildCommandEarly()` allows upstream code to query MSBuild before full generation if needed.
- Flag-table getters integrate the generator with CMake’s MSBuild flag translation layer.
- `GenerateBuildCommand()` is the main integration point for `cmake --build` or similar build-launching paths.

## Risks
- The header exposes a large number of mutable strings and booleans whose validity depends on running initialization in the right order.
- Subclassing is powerful but easy to misuse because many platform decisions are distributed across multiple virtual hooks.
- The interface mixes environment discovery, project generation, runtime build invocation, and flag-table lookup. Bugs in one concern can leak into another through shared state.
- Toolset and platform getters return empty strings or null pointers when unresolved, so downstream code must handle incomplete state carefully.

## Test/build signals
- The header advertises backend capabilities and constraints directly:
  - Visual Studio 10+ identity via `IsVisualStudioAtLeast10()`
  - `GetCMakeCFGIntDir()` returning `$(Configuration)`
  - depfile, IPO, short object name, and Unity-build support queries
  - stdout encoding, UTF-8 encoding, and dependency-scanning support hooks for derived generators to tighten.
- Tool/platform mode booleans such as `TargetsWindowsStore()` or `TargetsAndroid()` are direct build-shape signals consumed elsewhere.
- `GetToolsVersion()`, `GetVSInstanceVersion()`, `IsMsBuildRestoreSupported()`, and `IsBuildInParallelSupported()` expose version-sensitive runtime signals that affect both generation and build invocation.
