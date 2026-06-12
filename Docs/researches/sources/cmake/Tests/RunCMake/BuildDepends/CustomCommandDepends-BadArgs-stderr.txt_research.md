# Research: sources/cmake/Tests/RunCMake/BuildDepends/CustomCommandDepends-BadArgs-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `CMake Error at CustomCommandDepends-BadArgs\.cmake:[0-9]+ \(add_custom_command\):` `add_custom_command IMPLICIT_DEPENDS and DEPFILE can not both be specified\.` `Call Stack \(most recent call first\):`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Its closest sibling integration points are `CustomCommandDepends-BadArgs-result.txt`, `CustomCommandDepends-BadArgs.cmake`.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
