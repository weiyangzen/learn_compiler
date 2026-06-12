# Research: sources/cmake/Source/CPack/WiX/cmCPackWIXGenerator.h

## Purpose
Declares the main WiX CPack generator and its internal source-generation/build state.

## Important APIs/Data Structures
- Overrides `InitializeInternal()`, `PackageFiles()`, `GetOutputExtension()`, and install-behavior queries.
- Defines helper methods for WiX configuration, source generation, feature/file traversal, shortcut creation, tool invocation, id generation, namespace/extension collection, and install-scope resolution.
- Stores path-to-id caches, extension sets for WiX/candle/light, custom namespace mappings, `CPackTopLevel`, patch manager ownership, WiX version, and component GUID policy.

## Control Flow
The header reveals a pipeline-oriented design: configure, emit includes/fragments, optionally inject user sources/objects, then invoke the appropriate WiX toolchain. It also separates cross-cutting policy helpers such as path-to-id normalization and install-scope resolution.

## Dependencies
Inherits from `cmCPackGenerator` and includes WiX patch/shortcut/install-scope types. Forward-declares specialized writer classes to keep interface dependencies narrow.

## Integration Points
This class is the owner of all WiX build artifacts and of the patch manager shared with feature/file/product fragment emission.

## Risks
The number of helper methods and cached maps indicates high internal coupling. Small interface changes can perturb MSI identity, feature/component references, or tool invocation in ways that compile cleanly but break package semantics.

## Test/Build Signals
Header changes should trigger broad WiX integration testing. Compile success is insufficient because most correctness concerns are semantic and toolchain-driven.
