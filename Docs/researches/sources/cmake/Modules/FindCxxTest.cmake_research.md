# Research: sources/cmake/Modules/FindCxxTest.cmake

## Purpose
`FindCxxTest.cmake` finds the CxxTest framework and provides the `cxxtest_add_test()` macro that generates test runners and registers them with CTest.

## Important APIs/data structures
- Result variables: `CxxTest_FOUND`, `CXXTEST_INCLUDE_DIRS`, `CXXTEST_TESTGEN_EXECUTABLE`, `CXXTEST_TESTGEN_INTERPRETER`.
- Hint variables: `CXXTEST_TESTGEN_ARGS`, deprecated `CXXTEST_USE_PYTHON`.
- Generator executables: `CXXTEST_PYTHON_TESTGEN_EXECUTABLE`, `CXXTEST_PERL_TESTGEN_EXECUTABLE`.
- Public macro: `CXXTEST_ADD_TEST`.

## Control flow
The file defines `CXXTEST_ADD_TEST` first. That macro creates a custom command generating a test source file, marks it generated, builds an executable from the generated runner plus input headers, and registers the executable with `add_test()`. In main discovery logic, the module sets default generator args, searches for Python and Perl, finds the CxxTest headers and both test-generator scripts, chooses the Python generator when appropriate, determines whether the Python script is directly executable or needs `Python_EXECUTABLE`, and validates required pieces with `find_package_handle_standard_args()`. If neither Python nor Perl exists, it sets `CxxTest_FOUND` false and emits either status or fatal diagnostics depending on requiredness.

## Dependencies
- `find_package(Python QUIET)`
- `find_package(Perl QUIET)`
- `FindPackageHandleStandardArgs`

## Integration points
- Consumers call `find_package(CxxTest)` and then `cxxtest_add_test(...)` to create tests tied into CTest.
- The module does not create imported targets; downstream projects typically create their own interface target wrapping `CXXTEST_INCLUDE_DIRS`.

## Risks
- Runner generation depends on scripting interpreters in addition to headers and scripts.
- `add_test()` uses older positional syntax rather than modern `NAME`/`COMMAND`, so future policy changes may matter.
- Generated output path must be relative to the binary dir, and input test headers must be absolute paths.

## Test/build signals
- Successful configuration requires CxxTest headers and at least one working generator path plus interpreter strategy.
- Build-time signal: generated runner source appears and compiles into the requested test executable.
- CTest registration through `add_test()` is the integration success signal.
