# Research: sources/cmake/Tests/FindOpenSSL/rand/CMakeLists.txt

## Purpose
This file locates OpenSSL and wires the result into the test build; defines build targets such as tstopensslrand_tgt, tstopensslrand_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: OpenSSL::SSL.
- Key CMake variables: OPENSSL_LIBRARIES, OPENSSL_INCLUDE_DIR.
- Source/config inputs mentioned directly: main.cc.

## Control Flow
- Starts by declaring the `FindOpenSSL_rand CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for OpenSSL before consumers are declared.
- Creates targets in sequence: tstopensslrand_tgt, tstopensslrand_var.
- Registers test entry points: tstopensslrand_tgt, tstopensslrand_var.

## Dependencies
- External package discovery depends on: OpenSSL.
- Linked/imported targets include: OpenSSL::SSL.
- Local file dependencies referenced from this script: main.cc.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- CTest consumes the registered tests (`tstopensslrand_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `tstopensslrand_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `FindOpenSSL_rand CXX`.
- Test registrations present: tstopensslrand_tgt, tstopensslrand_var.
- Build targets declared: tstopensslrand_tgt, tstopensslrand_var.
- Positive configuration requires `find_package` to resolve OpenSSL.
