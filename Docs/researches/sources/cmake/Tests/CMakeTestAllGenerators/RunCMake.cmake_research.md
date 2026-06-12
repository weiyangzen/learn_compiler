# Research: sources/cmake/Tests/CMakeTestAllGenerators/RunCMake.cmake

## Purpose
This script drives an out-of-source CMake execution loop across generators to expand generator coverage. It is a harness file, not project logic.

## Important APIs/Data Structures
Primary CMake commands exercised: `if`, `message`, `endif`, `execute_process`, `set`, `string`, `foreach`, `list`, `endforeach`. Important variables/data holders include `generators`, `gen`.

## Control Flow
The script is driven by foreach=2, if=4, execute_process=5. The file alternates between local variable setup and subprocess execution, then validates the returned status/output before continuing.

## Dependencies
Direct dependencies include `the current CMake executable and its script/configure modes`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. It depends on subprocess behavior, which makes it sensitive to host tools, environment variables, and platform-specific command output.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Subprocess return codes and captured stdout/stderr are part of the observable test signal.
