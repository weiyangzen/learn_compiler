# Research: sources/cmake/Tests/RunCMake/ctest_build/ParallelLevel-check.cmake

## Purpose
`sources/cmake/Tests/RunCMake/ctest_build/ParallelLevel-check.cmake` belongs to the `ctest_build()`
RunCMake suite. It is a post-processing assertion script that inspects generated files and converts
semantic mismatches into a `RunCMake_TEST_FAILED` failure recognized by the shared harness. The file
is 429 bytes across approximately 11 line(s). Its leading non-empty content is `file(GLOB
build_xml_file "${RunCMake_TEST_BINARY_DIR}/Testing/*/Build.xml") | if(build_xml_file) |
file(STRINGS "${build_xml_file}" build_cmd LIMIT_COUNT 1 REGEX "<BuildCommand>" ENCODING UTF-8)`.

## Important APIs/Data Structures
This validator script is built around CMake file and string primitives. Important commands include
`file`, `if`, `set`, `endif`, and 1 more, with `RunCMake_TEST_FAILED` acting as the key result
variable consumed by the harness.

## Control Flow
Execution is top-to-bottom and scenario-driven. It uses branching or iteration to cover multiple
variants from one script; reads or writes fixture files as part of validation. Any mismatch is
surfaced through `message(FATAL_ERROR)`, command failure, or the `RunCMake_TEST_FAILED` variable
depending on the harness contract.

## Dependencies
The file depends on commands, includes, or helper contracts such as `file`, `if`, `set`, `endif`,
and 1 more. In practice those dependencies are mediated by the `ctest_build()` RunCMake suite rather
than by a standalone build target.

## Integration Points
This script plugs into the `ctest_build()` RunCMake suite as a post-run validator. It reads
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
phase semantic validator run after the main scenario; the file currently weighs 429 bytes over about
11 line(s), which is consistent with focused regression fixtures.
