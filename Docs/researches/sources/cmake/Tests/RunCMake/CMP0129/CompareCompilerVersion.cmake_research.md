# Research: sources/cmake/Tests/RunCMake/CMP0129/CompareCompilerVersion.cmake

## Purpose
Scenario implementation file for `CompareCompilerVersion.cmake` within the RunCMake policy suite. It holds the concrete commands that produce the mode-specific diagnostic or build behavior under test.

## Important APIs/Data Structures
Important commands and structures: `function, cmake_policy, if, execute_process, set, else, message, endif, endfunction`. Notable links: policies `CMP0129`.
Policy markers visible in this file: CMP0129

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
Build/test evidence comes from its paired golden outputs or downstream build invocations. Source preview: `function(compare_compiler_version lang) |   cmake_policy(GET CMP0129 LCC_FALLBACK_MODE) |   if(${CMAKE_${lang}_COMPILER} STREQUAL "LCC" OR ${CMAKE_${lang}_COMPILER} STREQUAL "GNU") |     execute_process(COMMAND ${CMAKE_${lang}_COMPILER} --version OUTPUT_VARIAB`.
Listed source size: 2533 bytes.
