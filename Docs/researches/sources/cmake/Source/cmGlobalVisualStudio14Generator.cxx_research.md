# Research: sources/cmake/Source/cmGlobalVisualStudio14Generator.cxx

## Purpose
Implements the Visual Studio 14 generator and its factory. This file adds generator-name matching, Windows SDK version selection logic, `version=` parsing in `CMAKE_GENERATOR_PLATFORM`, and VS 2015-specific defaults such as toolset names and Android metadata.

## Important APIs/Data Structures
- `cmVS14GenName` normalizes generator names with or without the explicit `2015` suffix.
- `cmGlobalVisualStudio14Generator::Factory` creates the generator, publishes documentation, known platforms, and default platform name.
- The constructor sets `DefaultPlatformToolset`, Android toolset, flag table names, edition detection, and `Version = VS14`.
- `InitializePlatformWindows` is the main Windows SDK selection routine. It handles explicit `version=10.0`, `version=10.0.*`, `version=8.1`, empty values, and implicit fallback behavior.
- `VerifyNoGeneratorPlatformVersion` rejects `version=` when the target system is not a normal Windows platform that supports it.
- `ProcessGeneratorPlatformField` captures `version=` into `GeneratorPlatformVersion`.
- `SelectWindows10SDK` and `SetWindowsTargetPlatformVersion` finalize the chosen SDK version and publish `CMAKE_VS_WINDOWS_TARGET_PLATFORM_VERSION`.

## Control Flow
Factory matching runs first when CMake chooses a generator. During configuration, platform parsing stores a requested `version=` field. Windows initialization then examines that field: explicit requests are validated first, otherwise the generator chooses a Windows 10 SDK for Windows 10 targets or when no 8.1 SDK exists, optionally prefers a Windows 10 SDK under policy `CMP0149`, and otherwise falls back to Windows 8.1 semantics. Once a version is selected, `SetWindowsTargetPlatformVersion` stores it and emits a status message when the SDK target differs from `SystemVersion`.

## Dependencies
- Inherits from `cmGlobalVisualStudio12Generator`.
- Depends on `cmGlobalGeneratorFactory` for registration, `cmMakefile` for diagnostics and definitions, `cmPolicies` for `CMP0149`, and `cmSystemTools` for registry/version comparisons.
- Relies on inherited helpers such as `GetWindows10SDKVersion`, `IsWin81SDKInstalled`, `SelectWindowsStoreToolset`, and `IsWindowsDesktopToolsetInstalled`.

## Integration Points
- Platform-selection state written here is consumed later when generating `.vcxproj` files and solution metadata.
- The factory exposes this generator to the global generator registry with documented platform support.
- Diagnostics and `CMAKE_VS_WINDOWS_TARGET_PLATFORM_VERSION` definitions influence downstream toolchain files, project generation, and user-visible configure output.

## Risks
- SDK selection policy is sensitive to exact version-string handling; invalid or empty `version=` fields produce fatal errors by design.
- The implementation mixes historical behavior with policy-gated behavior, so policy changes can alter selected SDKs without code changes elsewhere.
- Registry- and host-installation-based assumptions may age poorly if Windows SDK packaging changes.

## Test/Build Signals
- Factory signal: requesting `Visual Studio 14` or `Visual Studio 14 2015` should resolve to this generator.
- Configuration signal: explicit unsupported `version=` values must fail immediately with targeted diagnostics.
- Status signal: successful selection of a non-default Windows SDK emits a status message and defines `CMAKE_VS_WINDOWS_TARGET_PLATFORM_VERSION`.
- Deprecation signal is not here directly, but later generation in the shared base uses `Version == VS14`, so this constructor’s version assignment is critical.
