# Research: sources/cmake/Source/cmXCodeObject.h

## Purpose
Declares the core object model CMake uses to build and serialize Xcode project files.

## Important APIs/Data Structures
- `enum Type` distinguishes object lists, plain strings, attribute groups, object references, and full objects.
- `enum PBXType` enumerates supported Xcode object kinds.
- Core mutators include `AddAttribute`, `AddObject`, `AddUniqueObject`, `SetObject`, `SetString`, `SetTarget`, and `SetComment`.
- Core accessors include `GetType`, `GetIsA`, `GetId`, `GetTarget`, `GetAttribute`, typed `GetObject`, dependency getters, and object-list getters.

## Control Flow
The interface supports a builder pattern: callers create objects, attach nested objects or references, and then call `Print`/`PrintList` to serialize the graph. Utility helpers like `AddAttributeIfNotEmpty` and `SortObjectList` let generators shape output without manual filtering boilerplate.

## Dependencies
- Standard associative/sequential containers.
- `cm/string_view` and `cmext/algorithm`.
- Forward declaration of `cmGeneratorTarget`.

## Integration Points
This is the foundational type shared by Xcode project and scheme generation. Dependency maps and target/comment fields let higher-level generator code annotate otherwise generic object nodes with build-system semantics.

## Risks
The model mixes owned and non-owned relationships via raw pointers, so lifecycle is managed externally. Because many methods expose internal pointers directly, accidental aliasing or mutation order bugs can affect serialization.

## Test/Build Signals
Header-driven tests are indirect through generators that create and print object graphs. Good coverage includes list deduplication, attribute lookup, and sort behavior.
