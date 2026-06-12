# Research: sources/cmake/Tests/FindOpenMP/Test/CMakeLists.txt

## Purpose
This file locates OpenMP and wires the result into the test build; defines build targets such as test_tgt_${c}, test_var_${c}, scalprod_${c}, scaltest_${c}_${d}.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, macro, if, set, elseif, configure_file, else, endif.
- Imported targets or namespaces referenced: OpenMP::OpenMP_.
- Key CMake variables: LANG_NAME, SRC_FILE_NAME, CMAKE_CURRENT_BINARY_DIR, OpenMPTEST_SOURCE_FILE, OpenMP_TEST_${c, c, OpenMP_RUNTIME_MSVC, OpenMP_C_FLAGS, OpenMP_${c, _OpenMP_${c, OpenMP_TEST_${d, d.

## Control Flow
- Starts by declaring the `TestFindOpenMP NONE` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for OpenMP before consumers are declared.
- Creates targets in sequence: test_tgt_${c}, test_var_${c}, scalprod_${c}, scaltest_${c}_${d}.
- Registers test entry points: test_tgt_${c}, test_var_${c}, test_omp_${c}_${d}.

## Dependencies
- External package discovery depends on: OpenMP.
- Linked/imported targets include: OpenMP::OpenMP_.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt_${c}` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt_${c}` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindOpenMP NONE`.
- Test registrations present: test_tgt_${c}, test_var_${c}, test_omp_${c}_${d}.
- Build targets declared: test_tgt_${c}, test_var_${c}, scalprod_${c}, scaltest_${c}_${d}.
- Positive configuration requires `find_package` to resolve OpenMP.
