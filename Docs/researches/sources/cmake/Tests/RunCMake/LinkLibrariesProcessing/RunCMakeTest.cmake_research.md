# Research: sources/cmake/Tests/RunCMake/LinkLibrariesProcessing/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Primary CMake commands: `include, run_cmake`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkLibrariesProcessing` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) run_cmake(Invalid_ORDER) run_cmake(Invalid_DEDUPLICATION)
