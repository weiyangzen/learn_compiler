# Research: sources/cmake/Source/cmExtraKateGenerator.h

## Purpose
Declares the deprecated Kate extra generator and its small helper set for building `.kateproject` files.

## Important APIs/Data Structures
- Inherits from `cmExternalMakefileProjectGenerator`.
- Public surface includes constructor, `GetFactory`, and `Generate`.
- Helpers cover project-file emission, dummy-file emission, build-target output, file discovery, and project-name/path normalization.
- Member state is limited to `ProjectName` and `UseNinja`.

## Control Flow
The class offers a compact one-shot generation path: `Generate` initializes member state, then the helpers emit the final Kate files.

## Dependencies
- Shared extra-generator base class.
- Forward declarations for `cmGeneratedFileStream` and `cmLocalGenerator`.

## Integration Points
The class relies on the primary generator choice and root local generator to tailor make/ninja build commands and naming conventions for the Kate ecosystem.

## Risks
- The small amount of stored mutable state still makes call ordering important.
- Because command emission differs for Ninja and non-Ninja backends, support changes in primary generators can affect generated project usability.

## Test/Build Signals
Compilation is straightforward. Runtime tests should focus on target command generation, project naming, and file-discovery mode selection.
