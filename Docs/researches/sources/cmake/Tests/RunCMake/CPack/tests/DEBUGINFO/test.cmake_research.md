# Research: sources/cmake/Tests/RunCMake/CPack/tests/DEBUGINFO/test.cmake

File profile: CMake script; 55 lines / 2202 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This script is the per-scenario input fixture. It sets CPack or CTest variables, declares install/test metadata, and drives the exact behavior the enclosing package test is meant to cover.

## Important APIs/Data Structures
Key commands: `file()`, `install()`, `set()`, `string()`, `target_link_libraries()`. Representative data values: `^(LCC|IntelLLVM|PGI|NVHPC)$`, `-Wl,--build-id`, `${CMAKE_CURRENT_BINARY_DIR}/test_lib.hpp`, `int test_lib();\n`, `${CMAKE_CURRENT_BINARY_DIR}/test_lib.cpp`, `#include \`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This file plugs into the generic CPack test harness as the scenario-specific input fragment. The harness injects generator variables and then packages the declared install tree.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `install()`, `set()`, `string()`, `target_link_libraries()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
