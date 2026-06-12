# Research: sources/cmake/Tests/CMakeLib/PseudoMemcheck/CMakeLists.txt

## Purpose
Builds fake memory-checker executables used by tests that need deterministic memcheck tool behavior without relying on real external tools.

## Important APIs/Data Structures
- `configure_file(memtester.cxx.in ret${_retval}.cxx @ONLY)` to generate exit-code-specific sources.
- Executables named to mimic tools: `valgrind`, `purify`, `BC`, `cuda-memcheck`.
- `memcheck_fail` helper returning failure.

## Control Flow
- Generates two source variants for return codes `0` and `1`.
- Builds several pseudo checkers from the success-return source and renames them to well-known memcheck tool names.
- Builds `memcheck_fail` from the failure-return source for pre/post command failure scenarios.
- Adds the `NoLog` subdirectory for variants that deliberately omit expected log output.

## Dependencies
- Includes source and binary `Source` directories from the parent project.
- Links all pseudo tools against `CMakeLib`.

## Integration Points
- Supplies test fixtures for CTest memcheck handling elsewhere in the suite.
- The tool names mirror external memcheck executables so higher-level logic can exercise lookup and invocation paths unchanged.

## Risks
- Naming outputs after real tools can confuse ad hoc local runs if path ordering is unexpected.
- The fixture value depends on the generated source template semantics in `memtester.cxx.in`, which is not listed here.

## Test/Build Signals
- No direct tests registered here; this subdirectory provides infrastructure binaries for other tests.
