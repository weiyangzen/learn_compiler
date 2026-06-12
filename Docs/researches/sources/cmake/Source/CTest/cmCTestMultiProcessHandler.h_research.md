# Research: sources/cmake/Source/CTest/cmCTestMultiProcessHandler.h

## Purpose
This header defines the central scheduler for parallel CTest execution. It exposes the public knobs used by `cmCTestTestHandler` and `cmCTestRunTest` to configure concurrency, repeat mode, resource-spec usage, output formatting, and result collection.

## Important APIs/Data Structures
- Public container aliases `TestSet`, `TestInfo`, `TestMap`, `TestList`, and `PropertiesMap` model the dependency graph and per-test property table.
- `ResourceAllocation` is the lightweight record that names an allocated resource instance and slot count for one process in a test.
- Public entry points are `SetTests`, `SetParallelLevel`, `SetTestLoad`, `RunTests`, `PrintOutputAsJson`, `PrintTestList`, `PrintLabels`, `SetRepeatMode`, `SetResourceSpecFile`, `SetQuiet`, and `CheckResourceAvailability`.
- Protected helpers cover scheduling (`StartNextTests`, `StartTest`, `FinishTestProcess`), dependency ordering, resume/cycle checks, stop checks, project/resource locking, and resource allocator initialization.

## Control Flow
- Callers populate the object with `SetTests`, attach output/result vectors through `SetPassFailVectors` and `SetTestResults`, then invoke `RunTests`.
- During execution, protected methods advance tests through readiness checks, start processes, and consume results from `cmCTestRunTest`.
- Show-only callers bypass execution and use the print methods instead.

## Dependencies
- Includes `cmCTest`, `cmCTestTestHandler`, `cmCTestRunTest` friendship, resource allocator/spec types, and libuv/jobserver wrappers.
- Stores raw pointers back to `cmCTest` and `cmCTestTestHandler`, so its lifetime is subordinate to those owners.

## Integration Points
- Friend access lets `cmCTestRunTest` and the local `TestComparator` reach scheduler internals directly.
- The header defines the shared state that command handlers and the runner rely on for pass/fail accumulation, resource allocation, and repeated execution.
- Resource-spec configuration is injected through `SetResourceSpecFile`, typically from `ctest_test`.

## Risks
- The class owns large mutable state with many partially-coupled maps and sets keyed by integer test index; consistency depends on coordinated updates across several methods.
- Raw pointer ownership is implicit, so misuse outside the expected CTest lifecycle would be unsafe.
- The protected/private split shows that most invariants are internal only; external code should not attempt partial orchestration.

## Test/Build Signals
- The interface exposes dedicated seams for tests: repeat mode, parallel level, load limit, resource spec file, quiet mode, and pass/fail sinks.
- `PrintOutputAsJson` and `PrintTestList` indicate stable observable outputs for CLI/show-only regression tests.
- `CheckResourceAvailability` is a direct hook for validating resource-spec parsing and feasibility before executing tests.
