# Research: sources/cmake/Tests/FindHDF5/Test/CMakeLists.txt

## Purpose
This file locates HDF5, MPI and wires the result into the test build; defines build targets such as test_C_tgt, test_C_var, test_CXX_tgt, test_CXX_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, message, if, set, endif, find_package, list, foreach.
- Imported targets or namespaces referenced: HDF5::HDF5, hdf5::hdf5, hdf5::hdf5_hl, hdf5::hdf5_cpp, hdf5::hdf5_hl_cpp, hdf5::hdf5_fortran, hdf5::hdf5_hl_fortran, MPI::MPI_C, MPI::MPI_Fortran.
- Key CMake variables: TEST_LANGS, lang, var, ${var, target, HDF5_IS_PARALLEL, MPI_C_INCLUDE_PATH, MPI_C_LINK_FLAGS, MPI_C_LIBRARIES, MPI_Fortran_INCLUDE_PATH, MPI_Fortran_LIBRARIES, mpi_C_tgt.
- Source/config inputs mentioned directly: test_C.c, test_CXX.cxx.

## Control Flow
- Starts by declaring the `TestFindHDF5 LANGUAGES ${TEST_LANGS}` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for HDF5, MPI before consumers are declared.
- Creates targets in sequence: test_C_tgt, test_C_var, test_CXX_tgt, test_CXX_var, test_Fortran_tgt, test_Fortran_var.
- Registers test entry points: test_C_tgt, test_C_var, test_CXX_tgt, test_CXX_var, test_Fortran_tgt, test_Fortran_var.

## Dependencies
- External package discovery depends on: HDF5, MPI.
- Linked/imported targets include: HDF5::HDF5, hdf5::hdf5, hdf5::hdf5_hl, hdf5::hdf5_cpp, hdf5::hdf5_hl_cpp, hdf5::hdf5_fortran, hdf5::hdf5_hl_fortran, MPI::MPI_C.
- Local file dependencies referenced from this script: test_C.c, test_CXX.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_C_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_C_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindHDF5 LANGUAGES ${TEST_LANGS}`.
- Test registrations present: test_C_tgt, test_C_var, test_CXX_tgt, test_CXX_var, test_Fortran_tgt, test_Fortran_var.
- Build targets declared: test_C_tgt, test_C_var, test_CXX_tgt, test_CXX_var, test_Fortran_tgt, test_Fortran_var.
- Positive configuration requires `find_package` to resolve HDF5, MPI.
