# Research: sources/cmake/Source/cmGlobalVisualStudioVersionedGenerator.cxx

## Purpose
Implements the Visual Studio 2017+ generator family in one version-parameterized class. The file provides factories for VS15/16/17/18, host-platform detection, Visual Studio instance selection, MSBuild/devenv discovery, auxiliary toolset resolution, SDK/toolset probing through the setup API, and capability gating by concrete IDE version.

## Important APIs/Data Structures
- Static helpers such as `VSIsWow64`, `VSIsArm64Host`, `VSHasDotNETFrameworkArm64`, `VSIsWindows11OrGreater`, `VSHostPlatformName`, `VSHostArchitecture`, `VSVersionToMajor`, `VSVersionToToolset`, and `VSVersionToAndroidToolset` translate host/process state into generator defaults.
- Factory classes `Factory15`, `Factory16`, `Factory17`, and `Factory18` register versioned generators with documented names and supported platforms.
- The constructor parameterizes defaults from `VSVersion`, including host platform, host toolset architecture, target framework defaults, and `DefaultToolsetFortran = "ifx"` for VS18.
- `MatchesGeneratorName(...)` normalizes yearless or yearful generator names.
- `SetGeneratorInstance(...)` and `ParseGeneratorInstance(...)` parse `CMAKE_GENERATOR_INSTANCE`, validate optional `version=...`, ask `cmVSSetupAPIHelper` to select a VS instance, persist `CMAKE_GENERATOR_INSTANCE`, and refresh cached MSBuild lookup.
- `SetVSVersionVar(...)`, `GetVSInstance(...)`, and `GetVSInstanceVersion()` publish selected-instance metadata.
- `IsStdOutEncodingSupported()`, `IsUtf8EncodingSupported()`, and `IsScanDependenciesSupported()` gate features on minimum VS instance versions.
- `FindAuxToolset(...)` resolves side-by-side toolset props paths, translating between two-, three-, and four-component toolset version forms and returning `AuxToolset` state.
- `SelectWindowsStoreToolset`, `IsWindowsDesktopToolsetInstalled`, `IsWindowsStoreToolsetInstalled`, and `IsWin81SDKInstalled` replace older registry-only probes with setup-helper-backed checks.
- `FindMSBuildCommandEarly(...)`, `FindMSBuildCommand()`, and `FindDevEnvCommand()` locate executable tools from the selected VS instance, including ARM64/Windows 11 special cases.

## Control Flow
Generator creation starts with a version-specific factory. During configuration, the constructor seeds defaults from the chosen `VSVersion`, then `SetGeneratorInstance` parses any explicit instance string, validates its optional `version=` field against the generator major version, resolves an installation via `cmVSSetupAPIHelper`, persists the result, and clears cached MSBuild lookup. Later capability queries use the resolved instance version to decide whether stdout encoding, UTF-8 project settings, or scan-dependencies support can be enabled. Tool execution paths then use the selected instance directory to find `MSBuild.exe` or `devenv.com`.

## Dependencies
- Inherits from `cmGlobalVisualStudio14Generator`.
- Depends on Windows APIs and `cmVSSetupHelper` for installation detection.
- Uses `cmsys::Glob`, `cmsys::RegularExpression`, and `cmsys::ifstream` to inspect auxiliary VC toolset files.
- Uses `cmMakefile`, `cmStateTypes`, `cmStringAlgorithms`, and `cmSystemTools` for diagnostics, cache writes, and version/path handling.

## Integration Points
- `CMAKE_GENERATOR_INSTANCE` and `CMAKE_VS_VERSION_BUILD_NUMBER` are the main outward-facing configuration values produced here.
- The class feeds MSBuild/devenv paths and toolset defaults into the inherited Visual Studio project-generation pipeline.
- Feature-gating methods affect whether later code may emit UTF-8 or dependency-scanning related project settings.
- Windows SDK detection here plugs directly into the VS14 Windows platform initialization logic via overrides.

## Risks
- Instance resolution is stateful and cached; mismatches between `LastGeneratorInstanceString`, cache entries, and real installations could produce confusing behavior.
- Toolset-version resolution in `FindAuxToolset` handles multiple historical naming schemes and a few hardcoded compatibility mappings, which is inherently brittle.
- ARM64/Windows 11 MSBuild selection contains host-specific branches that are easy to regress without broad environment coverage.
- This file assumes setup-helper accuracy; if the installer API is incomplete, otherwise installed SDKs or toolsets may be treated as missing.

## Test/Build Signals
- Generator-selection signal: `Visual Studio 15 2017`, `16 2019`, `17 2022`, and `18 2026` should each resolve to this class with the correct `VSVersion`.
- Configuration signal: invalid `CMAKE_GENERATOR_INSTANCE` strings or mismatched `version=` fields should fail during configure with explicit fatal diagnostics.
- Capability signal: stdout encoding, UTF-8 support, and scan-dependencies support should toggle based on actual instance build numbers.
- Tool-discovery signal: resolved instances should produce concrete `MSBuild.exe`/`devenv.com` paths when the installation layout matches expected directories.
