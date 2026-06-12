# Research: sources/cmake/Tests/FindMPI/Test/CMakeLists.txt

## Purpose
This file locates MPI and wires the result into the test build; defines build targets such as test_tgt_${c}, test_var_${c}.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, macro, if, set, elseif, configure_file, endif, endmacro.
- Imported targets or namespaces referenced: MPI::MPI_.
- Key CMake variables: LANG_NAME, MPI_TEST_${c, c, MPITEST_SOURCE_FILE, MPI_${c, copied_MPI_${c.

## Control Flow
- Starts by declaring the `TestFindMPI NONE` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for MPI before consumers are declared.
- Creates targets in sequence: test_tgt_${c}, test_var_${c}.
- Registers test entry points: test_tgt_${c}, test_var_${c}.

## Dependencies
- External package discovery depends on: MPI.
- Linked/imported targets include: MPI::MPI_.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt_${c}` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt_${c}` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindMPI NONE`.
- Test registrations present: test_tgt_${c}, test_var_${c}.
- Build targets declared: test_tgt_${c}, test_var_${c}.
- Positive configuration requires `find_package` to resolve MPI.
