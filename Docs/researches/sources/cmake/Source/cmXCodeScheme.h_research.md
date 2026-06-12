# Research: sources/cmake/Source/cmXCodeScheme.h

## Purpose
Declares the helper that writes shared Xcode scheme files for a target and its associated test targets.

## Important APIs/Data Structures
- Constructor takes a `cmLocalGenerator*`, the primary `cmXCodeObject*`, a list of test objects, available configurations, and the Xcode version.
- Public method `WriteXCodeSharedScheme` writes the scheme into an `.xcodeproj` directory.
- Private helpers break generation into action writers, reference writers, configuration lookup, and executability/testability checks.

## Control Flow
The API is intentionally one-shot: construct with all required generator context and then emit a scheme. The helper method list shows a layered design where action-specific XML generation is isolated behind private functions.

## Dependencies
- Forward declarations of `cmLocalGenerator`, `cmXCodeObject`, and `cmXMLWriter`.
- Standard strings, streams, and vectors.

## Integration Points
This type is called by the Xcode generator once it has already built the target object graph and knows the project container path and configuration list.

## Risks
The class stores references into caller-owned objects and vectors, so lifetime assumptions are important. The API surface is Xcode-specific and tightly coupled to target-property naming conventions elsewhere in CMake.

## Test/Build Signals
Compilation depends on generator types and XML writer availability. Behavioral validation is via generated `.xcscheme` files.
