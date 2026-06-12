# Research: sources/cmake/Tests/RunCMake/string/RunCMakeTest.cmake

## Purpose
String command regression harness that enumerates positive and negative `string(...)` subcommand cases through the shared RunCMake driver.

## Important APIs/Data Structures
Uses `include(RunCMake)`, `run_cmake(...)`, and `run_cmake_script(...)` to dispatch named cases such as JSON, regex, timestamp, UUID, encoding, repeat, and hex behaviors.

## Control Flow
The file loads the RunCMake helpers, registers each test case in sequence, and conditionally skips `Timestamp2038` on platforms called out by comments and guards.

## Dependencies
Depends on the shared `RunCMake` module, the sibling `*.cmake` case files, and expected `*-result.txt` / `*-stderr.txt` fixtures consumed by the harness.

## Integration Points
Acts as the suite entry point for CMake string-command coverage under `Tests/RunCMake`; individual case files are resolved by basename through the harness.

## Risks
Platform guards and `run_cmake_script` special cases mean adding new fixtures without updating this dispatcher can silently drop coverage.

## Test/Build Signals
Strong test signal: every `run_cmake(...)` line maps to a regression case whose output is compared against sibling expectation files.
