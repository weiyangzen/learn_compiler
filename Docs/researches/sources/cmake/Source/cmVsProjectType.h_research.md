# Research: sources/cmake/Source/cmVsProjectType.h

## Purpose
Defines the minimal enumeration used to classify Visual Studio project file kinds inside the CMake source tree.

## Important APIs/Data Structures
- `enum class VsProjectType { vcxproj, csproj, proj };` is the entire data model.

## Control Flow
There is no runtime control flow in this header. It exists to let other code branch explicitly on project-file kind without relying on raw strings.

## Dependencies
- Only `cmConfigure.h` and the language support for scoped enums.

## Integration Points
Any Visual Studio generator, parser, or project-file selection code can use this enum to represent whether it is handling C++ (`.vcxproj`), C# (`.csproj`), or generic MSBuild (`.proj`) artifacts.

## Risks
The enumeration is intentionally small; adding new project types requires a source-level update everywhere consumers switch on the enum. There is no associated conversion helper in this file, so mapping to and from filenames is handled elsewhere.

## Test/Build Signals
Build signal is limited to compile-time use by consumers. Tests around this header are usually indirect, through generator logic that chooses different behavior per `VsProjectType`.
