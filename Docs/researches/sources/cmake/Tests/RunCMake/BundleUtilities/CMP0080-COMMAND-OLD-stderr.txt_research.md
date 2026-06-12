# Research: sources/cmake/Tests/RunCMake/BundleUtilities/CMP0080-COMMAND-OLD-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^CMake Warning \(deprecated\) at [^` `]*/Tests/RunCMake/BundleUtilities/CMP0080-COMMAND\.cmake:[0-9]+ \(cmake_policy\):` `The OLD behavior for policy CMP0080 will be removed from a future version`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
Dependencies visible in the file include the external `RunCMake` test harness module.

## Integration Points
This file integrates as a golden artifact beside the case script with the same stem; the RunCMake harness loads it indirectly by naming convention.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
