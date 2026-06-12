# Research: sources/cmake/Modules/GoogleTestAddTests.cmake

## Purpose
This companion module performs the heavy lifting for `gtest_discover_tests()`. It runs a GoogleTest executable, parses its enumerated test list in either JSON or plain-text form, and writes a CTest script containing `add_test()` and `set_tests_properties()` calls for every discovered test case.

## Important APIs/data structures
- Helper functions: `generate_testname_guards`, `escape_square_brackets`.
- Macros: `write_test_to_file`, `parse_tests_from_output`, `get_json_member_with_default`, `parse_tests_from_json`.
- Main entry point: `gtest_discover_tests_impl(...)`.
- Internal script buffers: `script`, `tests`, `tests_buffer`.
- Generated JSON file: `cmake_test_discovery_<hash>.json`.

## Control flow
`gtest_discover_tests_impl()` parses arguments, removes any stale CTest output file, builds a `--gtest_filter` if requested, preserves executor arguments, and executes the test binary with `--gtest_list_tests` and `--gtest_output=json:<file>`. If JSON output is produced, `parse_tests_from_json()` walks the suite/test hierarchy and feeds each case into `write_test_to_file()`. Otherwise it falls back to parsing the plain-text list output.

`write_test_to_file()` normalizes disabled/value/type-parameterized names, constructs a safe quoted test name, emits the `add_test()` call, sets properties such as `WORKING_DIRECTORY`, `SKIP_REGULAR_EXPRESSION`, `DEF_SOURCE_LINE`, and optional XML output, and chunks large generated scripts to keep memory and string operations reasonable.

## Dependencies
- Invoked from [`sources/cmake/Modules/GoogleTest.cmake`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/GoogleTest.cmake:1).
- Requires a runnable GoogleTest executable supporting at least `--gtest_list_tests`; JSON output is preferred but optional.
- Uses CMake JSON parsing support via `string(JSON ...)`.

## Integration points
This file is not meant to be included directly by user projects. Instead, `GoogleTest.cmake` generates a discovery script that includes it and calls `gtest_discover_tests_impl()`. The generated CTest script becomes the integration point consumed by `ctest`.

## Risks
- The fallback plain-text parser must mirror GoogleTest output formatting conventions, which can drift across versions or custom runners.
- Test names containing brackets, semicolons, type/value parameters, and disabled prefixes require careful escaping; this file is full of defensive code around those cases.
- Parallel post-build discovery is handled with hashed JSON names, but shared working directories still make generated-file hygiene important.

## Test/build signals
The key success signal is a populated generated CTest file containing discovered tests and a final `set(<TEST_LIST> ...)` assignment. Secondary signals include a valid JSON file when supported and absence of fatal errors from the test enumeration subprocess. Failure modes include missing executables, timeouts, non-zero enumeration results, malformed JSON, or escaping problems in generated test names.
