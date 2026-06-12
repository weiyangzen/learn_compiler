# Research: sources/cmake/Tests/RunCMake/CMP0115/CMP0115-WARN-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^CMake Warning \(policy\) at CMP0115\.cmake:[0-9]+ \(add_executable\):` `Policy CMP0115 is not set: Source file extensions must be explicit\.  Run` `"cmake --help-policy CMP0115" for policy details\.  Use the cmake_policy`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
Dependencies visible in the file include the external `RunCMake` test harness module.

## Integration Points
Its closest sibling integration points are `CMP0115-WARN-result.txt`, `CMP0115-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
