# Research: sources/cmake/Tests/RunCMake/CPack/tests/USER_FILELIST/test.cmake

File profile: CMake script; 13 lines / 567 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This script is the per-scenario input fixture. It sets CPack or CTest variables, declares install/test metadata, and drives the exact behavior the enclosing package test is meant to cover.

## Important APIs/Data Structures
Key commands: `install()`, `set()`. Representative data values: `%doc /usr/one/foo.txt`, `%doc %attr(640,root,root) /usr/one/two/bar.txt`, `%attr(600, -, root) %doc /usr/three/baz.txt`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This file plugs into the generic CPack test harness as the scenario-specific input fragment. The harness injects generator variables and then packages the declared install tree.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `install()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
