# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLog-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `ConfigureLog` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `^CMake Debug Log at ConfigureLog\.cmake:[0-9]+ \(find_package\):; find_package considered the following paths for FindViaConfig\.cmake:; .*/Tests/RunCMake/find_package/ConfigureLog/cmake/FindViaConfig\.cmake; .*/Modules/FindViaConfig\.cmake`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `ConfigureLog` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes. Larger fixtures and logs are harder to audit and may accumulate coupled assumptions.

## Test/Build Signals
Representative expected lines: `^CMake Debug Log at ConfigureLog\.cmake:[0-9]+ \(find_package\):; find_package considered the following paths for FindViaConfig\.cmake:; .*/Tests/RunCMake/find_package/ConfigureLog/cmake/FindViaConfig\.cmake`. File snapshot: ^CMake Debug Log at ConfigureLog\.cmake:[0-9]+ \(find_package\): find_package considered the following paths for FindViaConfig\.cmake: .*/Tests/RunCMake/find_package/ConfigureLog/cmake/FindViaConfig\.cmake .*/Modules/FindViaConfig\.cmake
