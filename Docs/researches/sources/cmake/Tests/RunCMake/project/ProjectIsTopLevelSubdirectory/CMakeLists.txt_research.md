# Research: sources/cmake/Tests/RunCMake/project/ProjectIsTopLevelSubdirectory/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `project` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `message()`, `project()`. Notable variables/properties: `PROJECT_IS_TOP_LEVEL`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `message()` -> `project()` -> `message()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
the filename itself signals comparison against actual command output.
