# Research: sources/cmake/Tests/RunCMake/CMP0119/CMP0119-Common.cmake

## Purpose
Scenario implementation file for `CMP0119-Common.cmake` within the RunCMake policy suite. It holds the concrete commands that produce the mode-specific diagnostic or build behavior under test.

## Important APIs/Data Structures
Important commands and structures: `enable_language, add_executable, set_property`. Its main state is carried in normal CMake variables, target properties, and file paths.
Policy markers visible in this file: None declared in this file.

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
Build/test evidence comes from its paired golden outputs or downstream build invocations. Source preview: `enable_language(C) | add_executable(AltExtC AltExtC.zzz) | set_property(SOURCE AltExtC.zzz PROPERTY LANGUAGE C)`.
Listed source size: 109 bytes.
