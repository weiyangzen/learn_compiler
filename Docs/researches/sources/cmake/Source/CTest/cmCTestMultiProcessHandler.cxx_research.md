# Research: sources/cmake/Source/CTest/cmCTestMultiProcessHandler.cxx

## Purpose
This implementation is CTest's parallel scheduler. It owns the event loop for test execution, orders runnable tests, enforces dependency and resource constraints, coordinates jobserver tokens, resumes from checkpoints, and emits show-only output in text or JSON form.

## Important APIs/Data Structures
- `cmCTestMultiProcessHandler::TestMap`, `PropertiesMap`, and `OrderedTests` hold pending tests, per-test metadata, and the cost-ordered runnable queue.
- `SetTests`, `RunTests`, `StartNextTests`, `FinishTestProcess`, and `Create*TestCostList` define the scheduler lifecycle.
- Resource-specific state includes `ResourceSpec`, `ResourceAllocator`, `AllocatedResources`, `ResourceAvailabilityErrors`, and project-level `ProjectResourcesLocked`.
- Loop integration uses `cmUVJobServerClient`, idle/timer handles, and `uv_run`.
- Show-only serialization helpers build JSON structures for test metadata, backtraces, resource groups, and custom properties.

## Control Flow
- `SetTests` stores incoming tests, reads persisted cost data, rejects dependency cycles or invalid generated resource-spec setups, then builds the ordered test list.
- `RunTests` restores checkpoint state, initializes the libuv loop and optional GNU make jobserver client, schedules an idle callback, then runs until all work completes or stop conditions trigger.
- `StartNextTests` scans `OrderedTests` and starts only tests whose dependencies are cleared, whose processor count fits the current parallel/load budget, whose project locks are free, and whose resource-group requests can be allocated.
- `FinishTestProcess` finalizes a runner, supports repeat modes via `cmCTestRunTest::StartAgain`, records pass/fail names, removes completed dependencies from pending tests, writes checkpoints, unlocks/deallocates resources, releases jobserver tokens, and schedules another idle pass.
- At the end, `UpdateCostData` rewrites the timing database and failed-test list used to bias the next run.

## Dependencies
- Heavy coupling to `cmCTest`, `cmCTestTestHandler`, and `cmCTestRunTest`.
- Uses `cmCTestResourceAllocator`, `cmCTestResourceSpec`, and `cmAllocateCTestResourcesRoundRobin` for resource-group scheduling.
- Uses `cmAffinity`, `cmsys::SystemInformation`, and environment overrides such as `__CTEST_FAKE_PROCESSOR_COUNT_FOR_TESTING` and `__CTEST_FAKE_LOAD_AVERAGE_FOR_TESTING`.
- Uses JSON writer/value APIs for `--show-only=json-v1`.

## Integration Points
- Consumes test properties produced by `cmCTestTestHandler`, especially dependencies, `RUN_SERIAL`, fixtures, processor affinity, resource groups, and generated resource-spec properties.
- Produces checkpoint files under `Testing/Temporary/CTestCheckpoint.txt` and cost data via `CTest->GetCostDataFile()`.
- Hands off actual process execution and result interpretation to `cmCTestRunTest`.
- Show-only paths feed CLI features like listing tests, labels, or JSON metadata without executing tests.

## Risks
- Scheduling behavior depends on many interacting properties; resource groups, `RUN_SERIAL`, processor affinity, and jobserver tokens can combine into hard-to-debug starvation or underutilization cases.
- Generated resource spec handling is strict: only one producer test is allowed, it must have exactly one setup fixture, and all resource-consuming tests must require that fixture.
- The cost file and checkpoint file are simple text files; corruption or stale content changes ordering/resume behavior until rewritten.
- Load-average gating is approximate and may still admit transient overloads when jobserver tokens arrive later.

## Test/Build Signals
- Explicit test hooks exist through fake processor/load environment variables.
- Logging covers dependency-cycle detection, wait reasons, resource insufficiency, jobserver connection, and stop-time behavior.
- Successful completion asserts that all resources were returned, making resource leaks observable in debug builds.
- JSON listing support is a clear contract surface for tests validating metadata output and backtrace serialization.
