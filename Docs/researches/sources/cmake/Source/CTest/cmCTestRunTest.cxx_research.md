# Research: sources/cmake/Source/CTest/cmCTestRunTest.cxx

## Purpose
This file implements execution and result interpretation for one concrete CTest test. It expands the command line, prepares the environment, launches the process, streams output, enforces timeouts, interprets status/regex rules, handles repeat modes, and returns structured results to the multiprocess scheduler.

## Important APIs/Data Structures
- `cmCTestRunTest` keeps pointers to `cmCTest`, `cmCTestTestHandler`, and the selected `cmCTestTestProperties`.
- Key entry points are static `StartTest`, `StartAgain`, `StartFailure` and instance methods `StartTest`, `EndTest`, `FinalizeTest`, `ComputeArguments`, `ForkProcess`, and `CheckOutput`.
- `TestResult` is populated incrementally with status, output, command line, environment diff, timing, measurements, coverage, and instrumentation data.
- Resource-aware execution uses `AllocatedResources` and `SetupResourcesEnvironment` to export `CTEST_RESOURCE_GROUP_*` variables.

## Control Flow
- `StartTest` initializes result metadata, rejects invalid/disabled tests, checks failed fixture dependencies, computes the actual command, verifies required files, and launches the process through `ForkProcess`.
- `ForkProcess` computes effective timeout from per-test `TIMEOUT`, global timeout, remaining dashboard time, and stop-time; it then builds a modified environment, optionally injects LLVM coverage variables, optionally publishes resource-group assignments, and calls `cmProcess::StartProcess`.
- `CheckOutput` streams lines into `ProcessOutput` while intercepting embedded CTest XML tags for custom labels/completion text and applying `TIMEOUT_AFTER_MATCH`.
- `EndTest` interprets exit state, skip/pass/fail regexes, generated resource-spec files, exceptions, timeout causes, memcheck post-processing, output truncation/compression, measurements extraction, and weighted cost updates.
- `NeedsToRepeat` and `StartAgain` implement `UNTIL_FAIL`, `UNTIL_PASS`, and `AFTER_TIMEOUT` rerun modes.
- `FinalizeTest` merges LLVM `.profraw` data when requested, records instrumentation output, and returns control to `cmCTestMultiProcessHandler`.

## Dependencies
- Depends on `cmProcess`, `cmEnvironment`, `cmCTestMemCheckHandler`, instrumentation hooks, filesystem utilities, globbing, and LLVM coverage tool invocation.
- Closely coupled to `cmCTestMultiProcessHandler` internals for resource-spec regeneration and final callback handoff.

## Integration Points
- Consumes `cmCTestTestHandler::cmCTestTestProperties`, including regex lists, timeout properties, resource groups, fixture metadata, environment edits, and passthrough args.
- Feeds `cmCTestTestHandler::TestResults`, cost persistence, console/log output, memcheck parsing, and instrumentation archives.
- Generated resource specs from tests can reinitialize the scheduler's allocator mid-run and immediately affect later resource feasibility checks.

## Risks
- This is a high-complexity integration point: command expansion, environment mutation, timeout layering, regex semantics, coverage, instrumentation, and rerun behavior all meet here.
- Generated resource-spec files allow one test's output to alter scheduling for later tests; malformed generated specs convert into test failures and may leave later resource-dependent tests unrunnable.
- Timeout and repeat semantics are subtle, especially with progress output and stop-time interaction.
- Memcheck mode rewrites command/executable handling, so drift between normal and memcheck paths is a likely regression source.

## Test/Build Signals
- Many branches are externally visible: disabled tests, missing configuration, missing files, missing executable, skip return codes, pass/fail regexes, timeout-after-match, and rerun modes.
- Resource-group environment variables and LLVM coverage file management are strong integration-test targets.
- Verbose logging prints full command lines, working directory, and environment changes, which helps fixture-based test assertions.
