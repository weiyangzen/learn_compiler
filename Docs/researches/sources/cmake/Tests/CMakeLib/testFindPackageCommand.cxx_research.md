# Research: sources/cmake/Tests/CMakeLib/testFindPackageCommand.cxx

## Purpose
Checks sorting behavior in `cmFindPackageCommand::Sort` for natural and name-based ordering in both ascending and descending directions.

## Important APIs/Data Structures
- `cmFindPackageCommand::Sort`.
- Sorting mode enums `Natural` and `Name_order`.
- Direction enums `Asc` and `Dec`.
- Local macros `cmPassed` and `cmFailed`.

## Control Flow
- Builds a vector of version-like library names.
- Sorts the vector four ways and checks exact element order after each sort.
- Prints a pass message if all checks succeed, otherwise emits failure lines and returns nonzero.

## Dependencies
- Includes `cmFindPackageCommand.h`, `cmConfigure.h`, and standard containers.

## Integration Points
- Protects package candidate ordering, which can affect which install prefix or library version `find_package` prefers.

## Risks
- The test uses a small handcrafted dataset; alternative edge cases around mixed numeric/text tokens are outside this file.
- Failure messages still mention `cmSystemTools::Sort`, suggesting the wording may lag the actual API under test.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Focuses entirely on deterministic ordering results.
