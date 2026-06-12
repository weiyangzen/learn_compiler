# Research: sources/cmake/Source/CPack/cmCPackNuGetGenerator.h

## Purpose
Declares the NuGet-specific CPack generator specialization. The header exposes a compact override set because most packaging logic is delegated to CMake script code.

## Important APIs/Data Structures
- Inherits from `cmCPackGenerator`.
- `CanGenerate()` returns `true`, reflecting tool-independence at the C++ layer.
- Overrides `SupportsComponentInstallation()`, `PackageFiles()`, `GetOutputExtension()`, and `SupportsAbsoluteDestination()`.
- Helper methods `SetupGroupComponentVariables(bool)` and `AddGeneratedPackageNames()` define the C++/script boundary.

## Control Flow
The declared lifecycle is simple: package generation enters through `PackageFiles()`, which prepares component variables and delegates to script logic. The helper names show that group flattening and output-list reconstruction are the only notable C++-side responsibilities.

## Dependencies
- `cmCPackGenerator` base API.
- No extra data members; it relies on inherited component maps, options, and output-file tracking.

## Integration Points
- Registered through the CPack generator factory.
- Works with the shared component-install model and the script-side `CPackNuGet.cmake` implementation.
- Forces `.nupkg` output and disallows absolute destination support at the interface level.

## Risks
- Since the header advertises very little native behavior, downstream expectations are almost entirely tied to script contracts.
- Capability queries such as `SupportsComponentInstallation()` influence generator selection and packaging-mode branching elsewhere in CPack.

## Test/Build Signals
Compilation is straightforward; the main behavioral signal is whether `PackageFiles()` correctly cooperates with the NuGet CMake script and component-mode options. Tests should validate the output extension, component-install gating, and generated package name collection.
