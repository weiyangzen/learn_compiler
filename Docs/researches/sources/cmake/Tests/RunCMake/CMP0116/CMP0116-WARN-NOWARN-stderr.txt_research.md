# Research: sources/cmake/Tests/RunCMake/CMP0116/CMP0116-WARN-NOWARN-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^(CMake Warning \(policy\) at Subdirectory/CMakeLists\.txt:[0-9]+ \(add_custom_command\):` `Policy CMP0116 is not set: Ninja generators transform DEPFILEs from` `add_custom_command\(\)\.  Run "cmake --help-policy CMP0116" for policy`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Its closest sibling integration points are `CMP0116-WARN-NOWARN.cmake`.

## Risks
Key risks are that generator-specific branches can diverge as backends evolve; policy-oriented expectations can become stale when defaults or diagnostics change upstream; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
