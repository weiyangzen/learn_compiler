# Research: sources/cmake/Source/cmGlobalVisualStudioVersionedGenerator.h

## Purpose
Declares the unified Visual Studio 2017+ generator subclass. The header exposes factory entry points for multiple VS releases and the interfaces for instance selection, capability gating, setup-helper-backed tool discovery, and updated SDK/toolset probing.

## Important APIs/Data Structures
- `NewFactory15()`, `NewFactory16()`, `NewFactory17()`, and `NewFactory18()` register generator variants.
- `MatchesGeneratorName(...)` and `SetGeneratorInstance(...)` provide versioned name matching and `CMAKE_GENERATOR_INSTANCE` handling.
- `GetVSInstance(...)`, `FindMSBuildCommandEarly(...)`, `GetVSInstanceVersion()`, and `FindAuxToolset(...)` expose selected-instance and toolset lookup services.
- `IsStdOutEncodingSupported()`, `IsUtf8EncodingSupported()`, `IsScanDependenciesSupported()`, and `GetAndroidApplicationTypeRevision()` describe capability differences between VS releases.
- `CheckCxxModuleSupport(...)` and `SupportsCxxModuleDyndep()` enable C++ module dyndep support only for `VS17` and later.
- Protected overrides replace older VS14 probing methods: `SelectWindowsStoreToolset`, `IsWindowsDesktopToolsetInstalled`, `IsWindowsStoreToolsetInstalled`, `IsWin81SDKInstalled`, `GetWindows10SDKMaxVersionDefault`, `FindMSBuildCommand`, and `FindDevEnvCommand`.
- `ProcessGeneratorInstanceField(...)`, `ParseGeneratorInstance(...)`, and `SetVSVersionVar(...)` manage instance parsing internals.
- State members `vsSetupAPIHelper`, `GeneratorInstance`, `GeneratorInstanceVersion`, and `LastGeneratorInstanceString` hold selected instance information.

## Control Flow
The header indicates a configure-time path where generator factories create a versioned generator, instance parsing/selection chooses a concrete Visual Studio installation, and later capability probes decide which advanced features can be emitted. Tool discovery and SDK availability checks then reuse the chosen installation context.

## Dependencies
- Inherits from `cmGlobalVisualStudio14Generator`.
- Uses `cmVSSetupHelper` as a long-lived collaborator for installer-aware discovery.
- Includes both `cmGlobalVisualStudio10Generator.h` and `cmGlobalVisualStudioGenerator.h`, reflecting reuse of common VS facilities and auxiliary toolset types.

## Integration Points
- The header is the bridge between version-neutral Visual Studio generation logic and version-specific installer-aware discovery.
- C++ module support, Android application-type revisions, and instance build-number reporting all become queryable through this interface by the rest of the generator stack.

## Risks
- The class concentrates multiple responsibilities: generator registration, instance selection, feature detection, and tool discovery. Interface changes have broad downstream impact.
- Cached instance fields introduce statefulness that requires careful invalidation when configuration inputs change.

## Test/Build Signals
- Compile signal: this header is the public surface for all VS15+ generator variants in the subset.
- Capability signal: `SupportsCxxModuleDyndep()` should switch from false to true exactly at `VS17`.
- Configuration signal: callers can infer that `CMAKE_GENERATOR_INSTANCE` is a first-class supported input for these generators only.
