# Research: sources/cmake/Tests/RunCMake/CPackSymlinks/SrcSymlinksCheck.cmake

File profile: CMake script; 21 lines / 622 characters.
Suite context: `CPackSymlinks`. RunCMake coverage for source symlink handling in CPack source archives.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `execute_process()`, `message()`, `set()`. Representative data values: `Extracting ${tarball} in ${dir}...`, `result='${result}'`, `output='${output}'`, `Cannot unpack source tarball`, `${extrdir}/dirlink/src.h not found`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPackSymlinks` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CPackSymlinks` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
