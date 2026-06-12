# Research: sources/cmake/Source/cmGlobalVisualStudio14Generator.h

## Purpose
Declares the Visual Studio 14 generator interface, including the factory entry point and the Windows SDK/platform-version extension hooks introduced for VS 2015 and reused by later versioned generators.

## Important APIs/Data Structures
- `NewFactory()` exposes generator registration.
- `MatchesGeneratorName(...)` allows aliases such as yearless generator names to match this generator instance.
- `GetAndroidApplicationTypeRevision()` returns `"2.0"` for VS14 Android projects.
- `InitializeWindowsStore`, `InitializeAndroid`, and `SelectWindowsStoreToolset` provide VS14 behavior refinements.
- `InitializePlatformWindows`, `VerifyNoGeneratorPlatformVersion`, and `ProcessGeneratorPlatformField` define the `version=` platform parsing and validation pipeline.
- `GetWindows10SDKMaxVersion`, `GetWindows10SDKMaxVersionDefault`, `SelectWindows10SDK`, `SetWindowsTargetPlatformVersion`, and `GetWindows10SDKVersion` support Windows 10 SDK discovery and constraint logic.
- `GeneratorPlatformVersion` stores the parsed optional `version=` field.

## Control Flow
This class sits between VS12 and the later versioned generator. Configuration enters through standard generator matching and platform parsing, then Windows-specific setup uses the declared methods to validate platform fields, choose a compatible SDK, and publish the chosen target platform version.

## Dependencies
- Inherits from `cmGlobalVisualStudio12Generator`.
- Uses `cmGlobalGeneratorFactory`, `cm::optional`, and `cmMakefile`.
- Keeps implementation details such as SDK probing and toolset lookup abstract enough for `cmGlobalVisualStudioVersionedGenerator` to override selectively.

## Integration Points
- Later VS 2017+ generators reuse this interface to inherit Windows SDK selection while swapping out installation discovery and toolset defaults.
- The optional `GeneratorPlatformVersion` member is a persistent integration point between generator-platform parsing and project-file generation.

## Risks
- The interface is broad and version-sensitive, so subclasses can easily override only part of the Windows SDK selection pipeline and introduce inconsistent behavior.
- The separation between “max version” helpers and “select SDK” helpers means compatibility constraints may be split across multiple methods.

## Test/Build Signals
- Compile signal: the header confirms VS14 is the first VS generator in this subset to advertise explicit factory construction and platform-version parsing hooks.
- Behavioral signal: consumers should expect `version=` parsing support when this class or a subclass is active.
- Inheritance signal: the versioned generator’s ability to reuse Windows SDK logic depends on this interface remaining stable.
