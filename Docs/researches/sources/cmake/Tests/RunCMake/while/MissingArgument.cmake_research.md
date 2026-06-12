# Research: sources/cmake/Tests/RunCMake/while/MissingArgument.cmake

## Purpose
This file is a RunCMake test script for RunCMake `while()` and `CMP0130` coverage. Its role is to invoke a small CMake scenario and let companion fixture files lock down the expected behavior.

## Important APIs/Data Structures
- Core CMake commands: `while`, `endwhile`.
- Key variables/properties: no long-lived variables are declared, so the important state is carried by command arguments.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `while()`, then `endwhile()`. The main branching points are 1 `while()` block.

## Dependencies
- Local file dependencies visible from the same subset: `MissingArgument-result.txt`, `MissingArgument-stderr.txt`, `CMP0130-NEW-result.txt`, `CMP0130-NEW-stderr.txt`, `CMP0130-NEW.cmake`, `CMP0130-OLD-stderr.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `MissingArgument-result.txt`, `MissingArgument-stderr.txt`, `CMP0130-NEW-result.txt`, `CMP0130-NEW-stderr.txt`, `CMP0130-NEW.cmake`, `CMP0130-OLD-stderr.txt`.
- At the suite level, it contributes to RunCMake `while()` and `CMP0130` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
