# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/CMP0138-OLD.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: cmake_policy, include.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckIPOSupported/CMP0138-Common.cmake. Included helper scripts and package fragments provide most shared behavior. Sibling variants with the same stem: CMP0138-OLD-stderr.txt, CMP0138-OLD-stdout.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as cmake_policy, include. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckIPOSupported/CMP0138-Common.cmake. File snapshot: cmake_policy(SET CMP0138 OLD) include(CMP0138-Common.cmake)
