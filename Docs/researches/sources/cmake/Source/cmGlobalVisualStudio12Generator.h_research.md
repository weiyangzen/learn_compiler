# Research: sources/cmake/Source/cmGlobalVisualStudio12Generator.h

## Purpose
Declares the Visual Studio 12 generator subclass that specializes the VS11 generator for VS 2013. It exposes the override points implemented in the companion `.cxx` file for toolset-field parsing and Windows Phone/Store SDK validation.

## Important APIs/Data Structures
- `cmGlobalVisualStudio12Generator : public cmGlobalVisualStudio11Generator` is the central class.
- `ProcessGeneratorToolsetField` is the key parsing override for additional `CMAKE_GENERATOR_TOOLSET` fields.
- `InitializeWindowsPhone`, `InitializeWindowsStore`, `SelectWindowsPhoneToolset`, and `SelectWindowsStoreToolset` provide VS12-specific platform setup.
- `IsWindowsDesktopToolsetInstalled` overrides the desktop-toolset probe from VS11.
- `IsWindowsPhoneToolsetInstalled` and `IsWindowsStoreToolsetInstalled` remain concrete local helpers for version-specific SDK checks.

## Control Flow
The class is meant to slot into the inherited Visual Studio generator initialization pipeline. Toolset parsing reaches `ProcessGeneratorToolsetField`, then Windows-target initialization reaches the phone/store overrides, which in turn use the installation probes to determine whether configuration can proceed.

## Dependencies
- Inherits the bulk of behavior from `cmGlobalVisualStudio11Generator`.
- Depends on `cmMakefile` and `cmake` for configuration-time orchestration.
- Uses standard string ownership and polymorphic dispatch only; the header keeps implementation dependencies minimal.

## Integration Points
- Serves as the immediate base for `cmGlobalVisualStudio14Generator`, so its override contract is part of the versioned Visual Studio generator lineage.
- The declared methods connect platform parsing, SDK detection, and generator-state mutation inside the CMake configure phase.

## Risks
- The class introduces more specialized probing without changing the public interface, so later subclasses must understand which methods are intentionally virtual and which are intentionally local.
- Because the constructor is protected, factory code elsewhere must instantiate subclasses correctly; mistakes there would bypass this specialization entirely.

## Test/Build Signals
- Compile signal: the header verifies that VS12 continues to satisfy the VS11 virtual interface with explicit overrides.
- Behavioral signal: successful use depends on the `.cxx` implementation honoring the version-specific installation checks declared here.
- Inheritance signal: subclasses such as VS14 can safely rely on these declarations being present for further override chaining.
