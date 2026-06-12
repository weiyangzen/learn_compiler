# Research: sources/cmake/Tests/RunCMake/ctest_instrumentation/InstrumentationInCTestXML-check.cmake

## Purpose
`sources/cmake/Tests/RunCMake/ctest_instrumentation/InstrumentationInCTestXML-check.cmake` belongs
to the CTest instrumentation RunCMake suite. It is a post-processing assertion script that inspects
generated files and converts semantic mismatches into a `RunCMake_TEST_FAILED` failure recognized by
the shared harness. The file is 2739 bytes across approximately 59 line(s). Its leading non-empty
content is `set(timingDir "${RunCMake_TEST_BINARY_DIR}/.cmake/instrumentation/v1") | file(READ
"${timingDir}/query/generated/query-0.json" jsonData) | string(JSON options GET "${jsonData}"
options)`. Nearby assigned companions include `InstrumentationInCTestXMLWithCmd-check.cmake`.

## Important APIs/Data Structures
This validator script is built around CMake file and string primitives. Important commands include
`set`, `file`, `string`, `if`, and 4 more, with `RunCMake_TEST_FAILED` acting as the key result
variable consumed by the harness.

## Control Flow
Execution is top-to-bottom and scenario-driven. It uses branching or iteration to cover multiple
variants from one script; reads or writes fixture files as part of validation. Any mismatch is
surfaced through `message(FATAL_ERROR)`, command failure, or the `RunCMake_TEST_FAILED` variable
depending on the harness contract.

## Dependencies
The file depends on commands, includes, or helper contracts such as `set`, `file`, `string`, `if`,
and 4 more. In practice those dependencies are mediated by the CTest instrumentation RunCMake suite
rather than by a standalone build target. Assigned neighboring fixtures include
`InstrumentationInCTestXMLWithCmd-check.cmake`.

## Integration Points
This script plugs into the CTest instrumentation RunCMake suite as a post-run validator. It reads
artifacts produced by the associated scenario and reports a `RunCMake_TEST_FAILED` diagnostic when
the generated build or test metadata diverges from expectations.

## Risks
Key risks are that the script inherits CMake-language pitfalls such as eager variable expansion,
list splitting, and host-specific command behavior; because the file participates in a larger
fixture set, renaming or relocating it would silently break lookup-by-convention even if the content
stayed the same.

## Test/Build Signals
Useful test/build signals include location under `sources/cmake/Tests/RunCMake/` marks it as test
infrastructure rather than production CMake code; the `-check.cmake` suffix identifies a second-
phase semantic validator run after the main scenario; the assigned peer set in the same directory
shows the scenario is part of a matrix rather than an isolated one-off fixture; the file currently
weighs 2739 bytes over about 59 line(s), which is consistent with focused regression fixtures.
