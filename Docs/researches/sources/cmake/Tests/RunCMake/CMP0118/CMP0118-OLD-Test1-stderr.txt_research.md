# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-OLD-Test1-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^CMake Warning \(deprecated\) at CMP0118-OLD-Test1\.cmake:[0-9]+ \(cmake_policy\):` `The OLD behavior for policy CMP0118 will be removed from a future version` `of CMake\.`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
Dependencies visible in the file include the external `RunCMake` test harness module.

## Integration Points
Its closest sibling integration points are `CMP0118-OLD-Test1-result.txt`, `CMP0118-OLD-Test1.cmake`, `CMP0118-OLD-Test10-result.txt`, `CMP0118-OLD-Test10-stderr.txt`, `CMP0118-OLD-Test10.cmake`, `CMP0118-OLD-Test11-result.txt`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
