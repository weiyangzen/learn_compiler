# Research: sources/cmake/Tests/RunCMake/CPack/tests/SOURCE_PACKAGE/test.cmake

File profile: CMake script; 7 lines / 254 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This script is the per-scenario input fixture. It sets CPack or CTest variables, declares install/test metadata, and drives the exact behavior the enclosing package test is meant to cover.

## Important APIs/Data Structures
Key commands: `file()`, `install()`, `set()`. Representative data values: `${CMAKE_CURRENT_BINARY_DIR}/main.cpp`, `int main() {return 0;}\n`, `RPM-DEFAULT`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This file plugs into the generic CPack test harness as the scenario-specific input fragment. The harness injects generator variables and then packages the declared install tree.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `install()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
