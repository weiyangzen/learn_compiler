# Research: sources/cmake/Tests/RunCMake/file/INSTALL-MESSAGE-bad.cmake

## Purpose
This CMake script defines or exercises the `INSTALL-MESSAGE-bad` scenario in the `file` test area. It uses commands such as `file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `file` entry point and any data it feeds into the surrounding harness.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `file`. File snapshot: file(INSTALL DESTINATION dir MESSAGE_ALWAYS MESSAGE_LAZY) file(INSTALL DESTINATION dir MESSAGE_ALWAYS MESSAGE_NEVER) file(INSTALL DESTINATION dir MESSAGE_LAZY MESSAGE_NEVER) file(INSTALL DESTINATION dir PATTERN *.txt MESSAGE_ALWAYS)
