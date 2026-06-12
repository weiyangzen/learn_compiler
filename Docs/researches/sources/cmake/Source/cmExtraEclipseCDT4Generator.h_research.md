# Research: sources/cmake/Source/cmExtraEclipseCDT4Generator.h

## Purpose
Declares the deprecated Eclipse CDT4 extra generator and its large helper surface for generating Eclipse metadata from a CMake build graph.

## Important APIs/Data Structures
- Inherits from `cmExternalMakefileProjectGenerator`.
- `LinkType` distinguishes virtual folders, folder links, and file links.
- Public entry points are constructor, `GetFactory`, `EnableLanguage`, and `Generate`.
- Private helpers cover file emission, path conversion, project naming, scanner/build target XML, linked resources, source-group writing, and environment propagation.
- Member state tracks linked resources, Eclipse natures, source/output roots, feature flags, and C/C++ enablement.

## Control Flow
The header establishes a multi-file generation path: language enabling happens before `Generate`, then helper methods emit each Eclipse artifact and supporting XML fragments based on the recorded state.

## Dependencies
- Shared extra-generator base class.
- `cmSourceGroup` for source grouping support.
- Forward declarations for local-generator, makefile, and XML writer types.

## Integration Points
This class is the most deeply integrated extra generator in the subset, bridging source groups, include directories, toolchain settings, global properties, and target build commands into Eclipse’s multi-file project model.

## Risks
- The broad private helper surface signals a high-maintenance implementation with many internal invariants.
- Stateful feature flags must be initialized consistently before helper calls; the class is not a stateless formatter.
- Any Eclipse format/schema changes would require coordinated updates across many helpers.

## Test/Build Signals
Compilation should verify source-group and XML helper signatures. Runtime tests should cover flag initialization through `Generate`, language/nature selection, and the linked-resource/build-target output shape.
