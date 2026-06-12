# Research: sources/cmake/Source/CTest/cmProcess.cxx

## Purpose
Implements the libuv-backed process wrapper used by CTest test execution. It starts child processes, streams output incrementally, tracks timing, enforces timeouts, and converts low-level termination details into CTest process state.

## Important APIs/Data Structures
- `StartProcess`, `ChangeTimeout`, `GetComputedTimeout`, `GetProcessStatus`, `OnRead`, `OnTimeout`, `OnExit`, and `Finish` form the main lifecycle surface.
- `Buffer::GetLine` and `Buffer::GetLast` implement partial-line buffering so output can be consumed incrementally without losing trailing fragments.
- State is carried through enums such as `State`, `TimeoutReason`, `Exception`, and `Termination`, plus stored exit value, signal, duration, and `cmCTestRunTest` ownership.

## Control Flow
- Startup assembles argv/environment arrays, configures pipes, spawns the child on a supplied libuv loop, and arms an optional timeout timer.
- Read callbacks feed process output through `cmProcessOutput`, accumulate raw bytes, and emit complete lines to the owning test runner as they become available.
- Timeout callbacks transition the process into expiration/termination handling, while exit callbacks capture exit code or signal information and trigger final cleanup in `Finish`.

## Dependencies
- Depends on libuv, `cmCTestRunTest`, `cmProcessOutput`, `cmGetPipes`, `cmCTestTestHandler`, and generic CMake timing/string utilities.

## Integration Points
- This is the low-level execution engine behind actual test process launches in CTest.
- Its output buffering, timeout behavior, and status mapping directly affect how higher layers classify test pass/fail/timeout/exception results.

## Risks
- Process-handle lifetime, pipe closure ordering, and timeout races are the critical correctness risks.
- Because test output is streamed and decoded incrementally, encoding or partial-line edge cases can change what higher layers see.
- Any mismatch between real exit conditions and mapped `State`/`Exception` values changes user-facing test diagnostics.

## Test/Build Signals
- Strong signals include process-state transitions, exit values, timeout reasons, captured execution time, and the streamed output handed back to the test runner.
