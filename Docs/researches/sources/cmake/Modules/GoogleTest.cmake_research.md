# Research: sources/cmake/Modules/GoogleTest.cmake

## Purpose
This module integrates GoogleTest-based executables with CTest. It supports two complementary workflows: source scanning at configure time with `gtest_add_tests()`, and runtime discovery of tests from the built executable with `gtest_discover_tests()`.

## Important APIs/data structures
- Public functions: `gtest_add_tests(...)` and `gtest_discover_tests(target ...)`.
- Policy-sensitive behavior: `CMP0158` and `CMP0178`.
- Generated artifacts for discovery: `<hash>_discovery.cmake`, `<hash>_include.cmake`, `<hash>_tests.cmake`.
- Directory property integration: appends generated include files to `TEST_INCLUDE_FILES`.

## Control flow
The file saves project policy scope and sets its own policy version. `gtest_add_tests()` either parses keyword arguments or translates the older positional form, reads source files, regex-parses `TEST`, `TEST_F`, `TEST_P`, and `TYPED_TEST` definitions, and emits one `add_test()` call per discovered test with source-line metadata and skip handling for disabled/skipped tests.

`gtest_discover_tests()` takes the newer dynamic route. It resolves working directory, timeout, discovery mode, launchers/emulators, and policy-driven empty-argument handling. It then creates a hashed set of generated CMake files, writes a discovery script that includes `GoogleTestAddTests.cmake`, and either hooks it as a `POST_BUILD` custom command or defers it to `PRE_TEST`. Finally it adds the generated include file to the directory’s CTest include list.

## Dependencies
- Companion module: [`sources/cmake/Modules/GoogleTestAddTests.cmake`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/GoogleTestAddTests.cmake:1).
- CTest integration: `add_test`, `set_tests_properties`, `TEST_INCLUDE_FILES`.
- Target properties: `TEST_LAUNCHER`, `CROSSCOMPILING_EMULATOR`.
- GoogleTest conventions: `--gtest_filter`, `--gtest_list_tests`, disabled/skipped naming and output patterns.

## Integration points
Projects using GoogleTest include this module, link their test executables normally, and then call one of the two functions. `gtest_add_tests()` integrates tightly with source files and configure-time reconfiguration; `gtest_discover_tests()` integrates with built executables and is better for parameterized or generated tests.

## Risks
- Source parsing in `gtest_add_tests()` is regex-based and can miss macro-heavy or unconventional test declarations.
- Runtime discovery depends on executing the built test binary, which can be awkward under cross-compilation or custom launcher setups.
- The module carries compatibility behavior for policy transitions, which increases complexity around empty arguments and launcher handling.

## Test/build signals
For `gtest_add_tests()`, signals are discovered test names, generated `add_test()` calls, and directory reconfigure dependencies on source files. For `gtest_discover_tests()`, the signals are generated discovery/include/tests scripts, successful execution of the test binary with `--gtest_list_tests`, and the presence of discovered tests in CTest. Errors surface as fatal parsing, missing targets, unknown discovery modes, or failed runtime enumeration.
