# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-NEW-Test9-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^(CMake Warning \(author\) at subdir-Common-Test9/CMakeLists\.txt:[0-9]+ \(set_property\):` `Unsetting the 'GENERATED' property is not allowed under CMP0118!` `This warning is for project developers\.  Use -Wno-author to suppress it\.`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
Dependencies visible in the file include the external `RunCMake` test harness module.

## Integration Points
Its closest sibling integration points are `CMP0118-NEW-Test9-result.txt`, `CMP0118-NEW-Test9.cmake`, `CMP0118-NEW-Test9b-result.txt`, `CMP0118-NEW-Test9b-stderr.txt`, `CMP0118-NEW-Test9b.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
