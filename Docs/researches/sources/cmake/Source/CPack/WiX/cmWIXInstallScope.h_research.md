# Research: sources/cmake/Source/CPack/WiX/cmWIXInstallScope.h

## Purpose
Defines the install-scope enum shared across WiX generator and writer code.

## Important APIs/Data Structures
- `enum class cmWIXInstallScope { NONE, PER_MACHINE, PER_USER }`.

## Control Flow
There is no behavior here; other files branch on this enum to decide registry roots, directory cleanup components, and GUID/key-path strategy.

## Dependencies
No external dependencies besides the header guard/runtime type system.

## Integration Points
Used by `cmCPackWIXGenerator`, `cmWIXDirectoriesSourceWriter`, and `cmWIXFilesSourceWriter` to distinguish machine installs from per-user installs.

## Risks
Because callers switch on the enum, adding a new value would require coordinated updates across multiple writers or packaging behavior would silently degrade.

## Test/Build Signals
This header is a compile-time contract. Runtime correctness depends on switch coverage in writer/generator implementations.
