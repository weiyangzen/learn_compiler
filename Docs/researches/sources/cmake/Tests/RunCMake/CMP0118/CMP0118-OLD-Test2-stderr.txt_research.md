# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-OLD-Test2-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^CMake Warning \(deprecated\) at CMP0118-OLD-Test2\.cmake:[0-9]+ \(cmake_policy\):` `The OLD behavior for policy CMP0118 will be removed from a future version` `of CMake\.`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Its closest sibling integration points are `CMP0118-OLD-Test2.cmake`, `CMP0118-OLD-Test2b-stderr.txt`, `CMP0118-OLD-Test2b.cmake`, `CMP0118-OLD-Test2c-stderr.txt`, `CMP0118-OLD-Test2c.cmake`, `CMP0118-OLD-Test2d-stderr.txt`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
