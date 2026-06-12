# Research: sources/cmake/Source/CTest/cmProcess.h

## Purpose
Declares the libuv-based child-process wrapper used by CTest test execution.

## Important APIs/Data Structures
- Configuration setters cover command, arguments, environment, working directory, stop timeout, and regular timeout.
- Public query APIs expose process id, state, exit value, timing, timeout reason, exception classification, and ownership transfer of the associated `cmCTestRunTest` runner.
- The nested `Buffer` helper and enums `State`, `TimeoutReason`, `Exception`, and `Termination` define the core process-state vocabulary.

## Control Flow
- A caller configures the process object, calls `StartProcess` on an existing libuv loop, and then observes state through callbacks and query methods until cleanup is complete.
- Private callbacks bridge libuv C hooks back into instance methods that implement output, timeout, and exit handling.

## Dependencies
- Depends on libuv wrapper types, `cmProcessOutput`, `cmDuration`, `cmCTestRunTest`, and standard container/time support.

## Integration Points
- Used by the CTest test runner layer as the canonical execution primitive for child test processes.

## Risks
- The class owns low-level handles and move-only runner state, so lifecycle discipline is essential.
- Header-level state choices here constrain how the implementation can represent complex shutdown and timeout scenarios.

## Test/Build Signals
- Signal comes from correct process-state observation during test runs: start success, timeout calculation, exit mapping, and buffered output delivery.
