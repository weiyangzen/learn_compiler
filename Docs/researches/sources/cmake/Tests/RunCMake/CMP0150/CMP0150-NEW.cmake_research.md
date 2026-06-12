# Research: sources/cmake/Tests/RunCMake/CMP0150/CMP0150-NEW.cmake

## Purpose
Scenario implementation file for `CMP0150-NEW.cmake` within the RunCMake policy suite. It holds the concrete commands that produce the mode-specific diagnostic or build behavior under test.

## Important APIs/Data Structures
Important commands and structures: `set, configure_file, initGitRepo, file, cmake_minimum_required, project, message, execGitCommand, add_subdirectory, add_custom_target, add_dependencies`. Notable links: policies `CMP0150`.
Policy markers visible in this file: CMP0150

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
Build/test evidence comes from its paired golden outputs or downstream build invocations. Source preview: `set(policyCommand "cmake_policy(SET CMP0150 NEW)") | # Need to keep paths and file names short to avoid hitting limits on Windows. | # Directory names "a" through to "g" are used here according to the following: | #   a   = Top project | #   b/c = Middle proje`.
Listed source size: 1587 bytes.
