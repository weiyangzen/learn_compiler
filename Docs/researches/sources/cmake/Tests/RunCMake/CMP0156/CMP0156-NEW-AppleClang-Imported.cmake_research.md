# Research: sources/cmake/Tests/RunCMake/CMP0156/CMP0156-NEW-AppleClang-Imported.cmake

## Purpose
Scenario implementation file for `CMP0156-NEW-AppleClang-Imported.cmake` within the RunCMake policy suite. It holds the concrete commands that produce the mode-specific diagnostic or build behavior under test.

## Important APIs/Data Structures
Important commands and structures: `cmake_policy, set, include`. Notable links: policies `CMP0156`.
Policy markers visible in this file: CMP0156

## Control Flow
Control flow follows the command sequence in the file, using variables, property mutations, file generation, target creation, or helper functions to provoke a specific policy-sensitive outcome.

## Dependencies
Depends only on sibling listed files in this batch: paired wrappers, golden outputs, subdirectory fixtures, C sources, or helper fragments referenced by `include(...)`/`add_subdirectory(...)`.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Integrated through the directory harness and paired sibling artifacts such as ``.

## Risks
Policy tests are intentionally edge-case heavy, so the main risk is that a small semantic change in property scope, path handling, toolchain behavior, or command validation changes the expected transcript.

## Test/Build Signals
Build/test evidence comes from its paired golden outputs or downstream build invocations. Source preview: `cmake_policy(SET CMP0156 NEW) | set(APPLE_TEST TRUE) | include (CMP0156-Common-Imported.cmake)`.
Listed source size: 93 bytes.
