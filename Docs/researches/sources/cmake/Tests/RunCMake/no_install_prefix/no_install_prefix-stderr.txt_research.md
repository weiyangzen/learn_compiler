# Research: sources/cmake/Tests/RunCMake/no_install_prefix/no_install_prefix-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `CMake Error at do_test\.cmake:16 \(find_package\):` `By not providing "FindNoPrefix\.cmake" in CMAKE_MODULE_PATH this project has` `asked CMake to find a package configuration file provided by "NoPrefix",`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `CMakeLists.txt`, `no_install_prefix-result.txt`, `no_install_prefix.cmake`. At the suite level it depends on the `no_install_prefix` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMakeLists.txt`, `no_install_prefix-result.txt`, `no_install_prefix.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `no_install_prefix-result.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
