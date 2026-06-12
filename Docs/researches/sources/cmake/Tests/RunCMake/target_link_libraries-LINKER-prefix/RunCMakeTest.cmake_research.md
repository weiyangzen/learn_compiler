# Research: sources/cmake/Tests/RunCMake/target_link_libraries-LINKER-prefix/RunCMakeTest.cmake

## Purpose
Harness for `LINKER:` and `SHELL:` expansion inside `target_link_libraries(...)`, especially around CMP0181 and platform-specific linker flag templates.

## Important APIs/Data Structures
Built around `run_cmake_target(...)`, `run_cmake_with_options(...)`, and helper scripts that generate encoded literal references and post-build validation.

## Control Flow
The suite configures baseline and policy-varied projects, builds concrete targets, and then uses sibling `*-check.cmake` validators to compare generated linker flags to expected expansions.

## Dependencies
Depends on `RunCMake`, compiled helper binaries, generator-specific verbose output, and many `*-check.cmake` / `*-result.txt` fixtures.

## Integration Points
Bridges declarative LINKER-prefix scenarios to build outputs that reveal how CMake rewrites linker flags for consumers.

## Risks
The behavior is highly backend-specific, so check scripts must track platform templates closely or they risk false failures when toolchain formatting evolves.

## Test/Build Signals
Strong build/test signal due to direct inspection of produced linker command lines and policy transitions.
