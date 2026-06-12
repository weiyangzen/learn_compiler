# Research: sources/cmake/Tests/RunCMake/CPack/tests/EXTERNAL/test.cmake

File profile: CMake script; 87 lines / 2590 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This script is the per-scenario input fixture. It sets CPack or CTest variables, declares install/test metadata, and drives the exact behavior the enclosing package test is meant to cover.

## Important APIs/Data Structures
Key commands: `file()`, `include()`, `install()`, `set()`. Included modules: `CPackComponent`. Representative data values: `none`, `good`, `1.0`, `good_multi`, `1.0;2.0`, `bad_major`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `CPackComponent`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This file plugs into the generic CPack test harness as the scenario-specific input fragment. The harness injects generator variables and then packages the declared install tree.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `include()`, `install()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
