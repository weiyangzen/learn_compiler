# Research: sources/cmake/Tests/CMakeLib/testCTestResourceGroups.cxx

## Purpose
Checks parsing of textual CTest resource-group specifications into structured resource requirement groups.

## Important APIs/Data Structures
- `ExpectedParseResult` fixture with input string, expected success flag, and parsed `cmCTestTestHandler::cmCTestTestResourceRequirement` groups.
- `cmCTestTestHandler` parsing support.

## Control Flow
- Populates a static table of valid and invalid input strings, covering repeated groups, counts, separators, empty elements, and multiple resource kinds.
- The test entry iterates the cases, parses the string, and compares both return value and resulting grouped requirements to expectations.

## Dependencies
- Includes `cmCTestTestHandler.h`.
- Uses standard strings and vectors.

## Integration Points
- Validates the textual format consumed by resource-aware CTest execution, connecting user-facing test property syntax to the internal grouped representation.
- Works alongside allocator/bin-packer tests to cover the parser side of the same feature family.

## Risks
- The grammar is encoded entirely in fixtures; parser changes require synchronized updates across many string cases.
- Empty-separator handling is permissive in several rows, so future strictness changes could alter behavior significantly.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Static fixture coverage spans singular groups, repeated counts, mixed resources, and malformed/edge inputs.
