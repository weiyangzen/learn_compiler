# Research: sources/cmake/Tests/RunCMake/cmake-E-bin2c/verify_binary.cmake

## Purpose
`sources/cmake/Tests/RunCMake/cmake-E-bin2c/verify_binary.cmake` belongs to the `cmake -E bin2c`
RunCMake suite. It is an executable CMake test script or helper that drives one scenario, setting
variables, invoking CMake commands, and relying on the RunCMake harness to compare observable
outputs. The file is 173 bytes across approximately 4 line(s). Its leading non-empty content is
`file(SHA256 "${FILENAME}" hash) | if(NOT hash STREQUAL "${SHA256SUM}") |   message(FATAL_ERROR
"Expected hash of ${FILENAME}:\n  ${SHA256SUM}\nActual hash:\n  ${hash}")`.

## Important APIs/Data Structures
prominent commands include `file`, `if`, `message`, `endif` and the script relies on control
commands such as `if`, `message`, `file`. The relevant data structures are CMake variables, lists,
and path strings passed between commands.

## Control Flow
Execution is top-to-bottom and scenario-driven. It uses branching or iteration to cover multiple
variants from one script; reads or writes fixture files as part of validation. Any mismatch is
surfaced through `message(FATAL_ERROR)`, command failure, or the `RunCMake_TEST_FAILED` variable
depending on the harness contract.

## Dependencies
The file depends on commands, includes, or helper contracts such as `file`, `if`, `message`,
`endif`. In practice those dependencies are mediated by the `cmake -E bin2c` RunCMake suite rather
than by a standalone build target.

## Integration Points
This script integrates directly with the `cmake -E bin2c` RunCMake suite. Depending on the file
name, it either acts as a top-level driver invoked by `RunCMakeTest.cmake` or as a helper/template
consumed by a scenario script in the same directory.

## Risks
Key risks are that the script inherits CMake-language pitfalls such as eager variable expansion,
list splitting, and host-specific command behavior; because the file participates in a larger
fixture set, renaming or relocating it would silently break lookup-by-convention even if the content
stayed the same.

## Test/Build Signals
Useful test/build signals include location under `sources/cmake/Tests/RunCMake/` marks it as test
infrastructure rather than production CMake code; the file currently weighs 173 bytes over about 4
line(s), which is consistent with focused regression fixtures.
