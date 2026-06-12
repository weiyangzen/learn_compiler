# Research: sources/cmake/Tests/CMakeLib/testCMExtAlgorithm.cxx

## Purpose
Exercises utility algorithms from `cmext/algorithm`, mainly container appending plus key/value extraction helpers.

## Important APIs/Data Structures
- `cm::append`.
- `cm::keys` and `cm::values`.
- Mixed containers including `std::vector`, `std::map`, and `std::unique_ptr`.
- Global `failed` counter used by the individual test sections.

## Control Flow
- `testAppend()` checks appending by iterator range, by range object, and from `vector<unique_ptr<T>>` into `vector<T*>`, including memory cleanup.
- `testKeys()` and `testValues()` validate extraction from associative containers.
- `testCMExtAlgorithm()` runs the sections and returns nonzero on accumulated failures.

## Dependencies
- Includes `<cmext/algorithm>` and standard containers.

## Integration Points
- Protects convenience algorithms used throughout the codebase for terse container manipulation.
- The unique-pointer append case documents a nontrivial ownership-observing pattern expected to remain valid.

## Risks
- Manual memory cleanup in the raw-pointer append case means maintenance mistakes can hide sanitizer issues.
- The file uses a shared global failure counter rather than per-test isolation.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Prints named section headers before performing checks, which helps identify failing algorithm groups.
