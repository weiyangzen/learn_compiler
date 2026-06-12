# Research: sources/cmake/Source/cmGlobalVisualStudio11Generator.h

## Purpose
Declares the Visual Studio 11 global generator specialization that extends the VS10 generator with Windows Phone/Store initialization and depfile support. This header is the contract layer for VS11-specific platform-toolset selection and deployment capability decisions.

## Important APIs/Data Structures
- `cmGlobalVisualStudio11Generator : public cmGlobalVisualStudio10Generator` is the core type.
- `EnableLanguage(...)` overrides base language enablement to inject VS11 behavior.
- `SupportsCustomCommandDepfile()` and `DepfileFormat()` advertise support for depfiles in `MSBuildAdditionalInputs` format.
- `InitializeWindowsPhone`, `InitializeWindowsStore`, `SelectWindowsPhoneToolset`, and `SelectWindowsStoreToolset` define the Windows app-family setup hooks used by later implementations.
- `IsWindowsDesktopToolsetInstalled`, `IsWindowsPhoneToolsetInstalled`, `IsWindowsStoreToolsetInstalled`, and `GetInstalledWindowsCESDKs()` form the SDK/toolset detection surface.
- `TargetSystemSupportsDeployment()` decides whether solution/project deployment should be enabled for the target system.

## Control Flow
Language enablement starts in `EnableLanguage`, then platform-specific initialization flows through the Windows Phone and Windows Store hooks. Those hooks are expected to validate installed SDKs/toolsets before enabling deployment-oriented behaviors. Depfile handling is simple: callers query capability via `SupportsCustomCommandDepfile()` and consume the fixed depfile format from `DepfileFormat()`.

## Dependencies
- Inherits from `cmGlobalVisualStudio10Generator`, so most generation behavior remains in the older VS generator stack.
- Uses `cmDepfileFormat` and `cm::optional` for depfile capability reporting.
- Uses `cmMakefile` and `cmake` forward declarations for configuration-time interaction.
- Includes `cmTransformDepfile.h`, indicating coordination with depfile transformation logic.

## Integration Points
- Downstream VS12/VS14/versioned generators override these hooks to refine toolset and SDK detection while preserving the interface declared here.
- The broader Visual Studio generator pipeline can treat VS11 as a depfile-capable backend through the advertised capability methods.
- Windows deployment and store/phone support feed into solution generation and target property handling in base Visual Studio generator code.

## Risks
- The header exposes non-virtual comments around `IsWindowsPhoneToolsetInstalled` and `IsWindowsStoreToolsetInstalled`, so later subclasses must preserve the intended “selected version” semantics carefully.
- Deployment behavior depends on accurate platform-toolset probing; stale registry assumptions in implementations would surface as generator misconfiguration.
- Because this file is declarative only, behavioral mismatches can arise if corresponding `.cxx` implementations diverge from the documented contract.

## Test/Build Signals
- Build-time signal: successful compilation requires the VS11 generator class to satisfy the VS10 virtual interface, including depfile overrides.
- Runtime signal: callers can detect VS11 depfile support without attempting a build because `SupportsCustomCommandDepfile()` is unconditional.
- Configuration signal: Windows Phone/Store support should fail during generator setup, not during project build, because the interface is designed around initialization-time validation.
