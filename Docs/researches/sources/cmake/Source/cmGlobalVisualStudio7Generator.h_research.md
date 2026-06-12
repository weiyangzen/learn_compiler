# Research: sources/cmake/Source/cmGlobalVisualStudio7Generator.h

## Purpose
Declares the legacy Visual Studio 7 global generator base used by older IDE generators. The header defines the public generator contract for local-generator creation, build command generation, make-program discovery, flag-table exposure, and assembler capability tracking.

## Important APIs/Data Structures
- `cmGlobalVisualStudio7Generator : public cmGlobalVisualStudioGenerator` is the class anchor.
- `CreateLocalGenerator(...)`, `EnableLanguage(...)`, `GenerateBuildCommand(...)`, `AppendDirectoryForConfig(...)`, and `FindMakeProgram(...)` are the main operational overrides.
- `GetCMakeCFGIntDir()` returns `$(ConfigurationName)`, the configuration placeholder used throughout VS7-family project generation.
- `NeedLinkLibraryDependencies(...)` is virtual and defaults to `false`, allowing newer generators to opt in.
- `GetIntelProjectVersion()` and `GetPlatformToolsetFortran()` expose Fortran-related generator information.
- `IsMarmasmEnabled`, `IsMasmEnabled`, and `IsNasmEnabled` publish assembler-language enablement state.
- `ExtraFlagTable` points to the IDE flag-conversion table for this generator family.
- `SupportsCxxModuleDyndep()` is explicitly disabled here.

## Control Flow
The header shows that VS7 owns key configure/build stages itself rather than only delegating to the shared Visual Studio base. Callers configure languages, discover the build tool, ask for generated build commands, and retrieve configuration-directory conventions through this interface.

## Dependencies
- Inherits from `cmGlobalVisualStudioGenerator`.
- Uses `cmValue`, `cm::optional`, JSON support, and generator/model forward declarations.
- Exposes `cmIDEFlagTable` and build-command related types from the wider CMake generator subsystem.

## Integration Points
- The `ExtraFlagTable` pointer is consumed by project writers that translate compiler flags into IDE settings.
- `GetVSMakeProgram()` is implemented privately in terms of `GetDevEnvCommand()`, tying this header into the generic Visual Studio make-program lookup flow.
- The `CMAKE_CHECK_BUILD_SYSTEM_TARGET` macro constant defined here is reused by newer VS generators when they add regeneration support.

## Risks
- The class carries several legacy behaviors that newer generators inherit implicitly, so changing defaults here would have wide blast radius.
- Private caching around `DevEnvCommand` means initialization order matters if subclasses override discovery behavior.
- The header claims no toolset/platform support, so factory code for later generators must override that elsewhere.

## Test/Build Signals
- Compile signal: this header defines the baseline Visual Studio generator surface expected by VS8 and later subclasses in this subset.
- Runtime signal: `GetCMakeCFGIntDir()` should drive object/output path expansion for all VS7-derived generators.
- Capability signal: module dyndep support is explicitly absent for this generator family unless a descendant overrides it.
