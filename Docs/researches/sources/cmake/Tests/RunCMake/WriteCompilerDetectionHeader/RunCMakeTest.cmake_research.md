# Research: sources/cmake/Tests/RunCMake/WriteCompilerDetectionHeader/RunCMakeTest.cmake

## Purpose
Family driver for deprecated `WriteCompilerDetectionHeader` module tests. It runs policy-mode cases plus a set of argument-validation and feature-validation negative scenarios.

## Important APIs/Data Structures
Uses `include(RunCMake)`, `run_cmake`, and `NO_CACHE` for the `MultiBadOutDir` case. The main data structure is the ordered list of scenario names.

## Control Flow
Invokes the CMP0120 policy cases first, then the direct argument/feature validation cases, and finally `MultiBadOutDir` with cache reuse disabled.

## Dependencies
Depends on the legacy `WriteCompilerDetectionHeader` module, policy CMP0120 semantics, and the expected stderr/result fixtures.

## Integration Points
This file is the top-level router for every `.cmake`, `-stderr.txt`, and `-result.txt` fixture in the directory.

## Risks
Because the underlying module is deprecated/removed behind policy CMP0120, this family is especially sensitive to policy wording and transitional behavior.

## Test/Build Signals
Most scenarios are negative tests. Passing means the configure step emitted the expected policy warning/error text or rejected invalid API usage as intended.
