# Research: sources/cmake/Tests/RunCMake/LinkFlags/CMAKE_LANG_LINK_FLAGS-CMP0210-WARN-stdout.txt

## Purpose
This golden stdout file records the normal console output expected from the paired RunCMake scenario. It acts as a stable assertion surface for build, install, or execution behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Warning \(policy\) in CMakeLists\.txt:; Policy CMP0210 is not set: CMAKE_<LANG>_LINK_FLAGS adds link flags to all; target types\.  Run "cmake --help-policy CMP0210" for policy details\.  Use; the cmake_policy command to set the policy and suppress this warning\.`.

## Control Flow
There is no executable control flow in the file itself. The file models the ordered console events that a successful command path should emit.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `CMAKE_LANG_LINK_FLAGS-CMP0210-WARN` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Warning \(policy\) in CMakeLists\.txt:; Policy CMP0210 is not set: CMAKE_<LANG>_LINK_FLAGS adds link flags to all; target types\.  Run "cmake --help-policy CMP0210" for policy details\.  Use`. File snapshot: CMake Warning \(policy\) in CMakeLists\.txt: Policy CMP0210 is not set: CMAKE_<LANG>_LINK_FLAGS adds link flags to all target types\.  Run "cmake --help-policy CMP0210" for policy details\.  Use
