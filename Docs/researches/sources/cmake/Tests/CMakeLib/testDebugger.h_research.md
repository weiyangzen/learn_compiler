# Research: sources/cmake/Tests/CMakeLib/testDebugger.h

## Purpose
Shared debugger-test support header providing assertion macros for DAP objects and helper classes for session wiring, listfile parsing, and thread lifetime.

## Important APIs/Data Structures
- Assertion macros `ASSERT_VARIABLE`, `ASSERT_VARIABLE_REFERENCE`, `ASSERT_VARIABLE_REFERENCE_NOT_ZERO`, `ASSERT_BREAKPOINT`.
- `DebuggerTestHelper` with paired `dap::Session` objects and a `bind()` helper.
- `DebuggerTestHelper::CreateListFileFunctions(...)` for generating `cmListFileFunction` vectors from inline script text.
- `ScopedThread` RAII wrapper.

## Control Flow
- Macros validate DAP variable/breakpoint payloads with detailed field expectations.
- `DebuggerTestHelper::bind()` cross-connects two sessions through in-memory pipes.
- `CreateListFileFunctions()` parses CMake script text into listfile functions for breakpoint/thread tests.
- `ScopedThread` joins its thread on destruction to keep test cleanup deterministic.

## Dependencies
- Includes debugger adapter/protocol headers, `cmListFileCache.h`, cppdap IO/session/types, and `testCommon.h`.

## Integration Points
- Shared infrastructure for multiple debugger-specific tests in this directory.
- Bridges parser-level `cmListFileFunction` data with debugger protocol assertions, making it a key integration layer between CMake internals and DAP-facing behavior.

## Risks
- Macro-heavy validation can obscure failures if DAP structures evolve.
- `ScopedThread` assumes threads are joinable and intended for synchronous teardown; misuse could deadlock tests.

## Test/Build Signals
- Header-only support component used when `CMake_ENABLE_DEBUGGER` is enabled.
- Presence of protocol assertion macros indicates debugger tests care about exact DAP payload structure, not just control flow.
