# Research: sources/cmake/Tests/RunCMake/CMP0102/CMP0102-WARN-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `CMake Warning \(policy\) at CMP0102-Common\.cmake:2 \(mark_as_advanced\):` `Policy CMP0102 is not set: The variable named "CMP0102_TEST_VARIABLE" is` `not in the cache\.  This results in an empty cache entry which is no longer`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Its closest sibling integration points are `CMP0102-WARN-Default.cmake`, `CMP0102-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
