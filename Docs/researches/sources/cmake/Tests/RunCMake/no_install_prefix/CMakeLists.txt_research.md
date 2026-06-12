# Research: sources/cmake/Tests/RunCMake/no_install_prefix/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `no_install_prefix` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake coverage for projects that omit or provide `CMAKE_INSTALL_PREFIX` and the resulting diagnostics.

## Important APIs/Data Structures
Primary commands: `cmake_minimum_required()`, `project()`, `include()`. Notable variables/properties: `RunCMake_TEST`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_minimum_required()` -> `project()` -> `include()`.

## Dependencies
Directly referenced dependencies from the file content are `${RunCMake_TEST}.cmake`. At the suite level it depends on the `no_install_prefix` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `no_install_prefix-result.txt`, `no_install_prefix-stderr.txt`, `no_install_prefix.cmake`. The listed suite harness invokes this case via `run_cmake(no_install_prefix)` semantics. Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `no_install_prefix-result.txt`; expected output captured by `no_install_prefix-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
