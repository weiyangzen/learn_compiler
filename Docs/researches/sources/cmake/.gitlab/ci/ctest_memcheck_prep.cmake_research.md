# Research: sources/cmake/.gitlab/ci/ctest_memcheck_prep.cmake

## Purpose
CTestscript fragment that drives the `memcheck_prep` phase of the GitLab pipeline and submits results to CDash.

## Important APIs/Data Structures
- Key cache/config variables: CTEST_MEMORYCHECK_TYPE, CTEST_MEMORYCHECK_SANITIZER_OPTIONS, lsan_suppressions, ENV{LSAN_OPTIONS}, CTEST_MEMORYCHECK_COMMAND, valgrind_suppressions, common_valgrind_suppressions, CTEST_MEMORYCHECK_SUPPRESSIONS_FILE
- Primary CMake commands: find_program

## Control Flow
- Main branching/iteration points: if (EXISTS "${lsan_suppressions}") | if (CTEST_MEMORYCHECK_TYPE STREQUAL "Valgrind") | if (EXISTS "${valgrind_suppressions}") | elseif (EXISTS "${common_valgrind_suppressions}")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, CTest, Qt, Valgrind

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/ctest_memcheck.cmake, sources/cmake/.gitlab/ci/ctest_standalone.cmake

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

