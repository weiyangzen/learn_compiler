# Research: sources/cmake/Tests/RunCMake/target_sources/RunCMakeTest.cmake

## Purpose
Suite driver for `target_sources(...)` semantics, especially policy handling, relative-path origin tracking, custom targets, and file set export/install behavior.

## Important APIs/Data Structures
Built around `run_cmake(...)`, `run_cmake_command(...)`, `run_export_import(...)`, and shared `RunCMake_TEST_*` variables to preserve build trees across configure, build, install, and import phases.

## Control Flow
The harness registers configure-only failures, runs build-backed scenarios when needed, toggles policy defaults, and wraps export/import round trips in `run_export_import(...)` so one definition file can be validated across build and installed package consumers.

## Dependencies
Depends on the shared RunCMake driver, sibling test scripts, generated build trees, and fixture source/header files referenced by those scripts.

## Integration Points
Connects file-set and source-list regression scripts to real builds and import/install validation inside the broader CMake RunCMake infrastructure.

## Risks
Because many cases reuse a persistent binary tree, a mis-set `RunCMake_TEST_NO_CLEAN` or binary-dir variable can contaminate later checks.

## Test/Build Signals
High-value test harness: it mixes configure diagnostics with actual build/install/import steps, so failures often reflect behavior visible to end users.
