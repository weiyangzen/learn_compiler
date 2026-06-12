# Research: sources/cmake/Source/CTest/cmCTestStartCommand.cxx

## Purpose
This file implements `ctest_start`, the dashboard-script command that initializes a dashboard run. It validates model/source/binary arguments, optionally performs an initial checkout, loads `CTestConfig.cmake`, initializes CTest configuration state, and creates or reuses the testing tag.

## Important APIs/Data Structures
- Main entry point: `cmCTestStartCommand::InitialPass`.
- Helper: `InitialCheckout`, which delegates checkout creation to the generic `cmCTestVC`.
- Inputs include model, source/binary directories, `GROUP`/`TRACK`, `APPEND`, and `QUIET`.

## Control Flow
- `InitialPass` parses positional and keyword arguments, with strict validation around missing model, source directory, and binary directory.
- It clears existing CTest configuration, canonicalizes source/binary paths, logs the chosen dashboard model/group, and opens `Testing/Temporary/LastStart.log`.
- `InitialCheckout` optionally runs `CTEST_CHECKOUT_COMMAND` or legacy `CTEST_CVS_CHECKOUT` to create the source tree.
- The command then chooses `CTestConfig.cmake` from the build tree or source tree, reads it through the current makefile, imports Nightly/Site/BuildName variables, calls `CTest->Initialize(binaryDir)`, reads custom configuration files from the build tree, and either reuses an existing tag (`APPEND`) or creates a new one.

## Dependencies
- Depends on `cmCTest`, `cmCTestVC`, `cmGeneratedFileStream`, `cmMakefile`, and path/system helpers.
- Configuration flows through `cmCTest` via `SetCTestConfigurationFromCMakeVariable` and `SetCTestConfiguration`.

## Integration Points
- This command is usually the first stage in a dashboard script; later commands assume source/build directories, current tag, test model, and XML-production mode have already been set here.
- Checkout bootstrap is deliberately generic so VC-specific logic can live behind `cmCTestVC`.

## Risks
- Misconfiguration at this stage cascades into every later dashboard phase.
- `APPEND` semantics depend on existing tag files being consistent; reuse on a mismatched workspace could produce confusing submissions.
- The command reads config from either build or source tree, which is flexible but can hide drift if both exist with different content.

## Test/Build Signals
- Observable branches include missing-argument errors, initial checkout execution, source/build config-file precedence, nightly-start-time validation, and append versus new-tag behavior.
- `LastStart.log` is a stable artifact for integration tests.
