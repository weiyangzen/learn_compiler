# Research: sources/cmake/Tests/CMakeLib/testUVRAII.cxx

## Purpose
This file stress-tests RAII and move semantics for libuv wrapper pointer types, especially asynchronous handles and loop cleanup.

## Important APIs/Data Structures
- `cm::uv_async_ptr`, `cm::uv_pipe_ptr`, `cm::uv_stream_ptr`, `cm::uv_handle_ptr`, and `cm::uv_loop_ptr`.
- Raw libuv loop and timer APIs: `uv_loop_init`, `uv_run`, `uv_loop_close`, `uv_timer_init`, and `uv_close`.
- Helpers `signal_reset_fn` and `signal_fn`.

## Control Flow
- `testAsyncShutdown` creates an async handle whose callback resets the owning smart pointer; a detached thread sends the signal after a delay, and the loop must then exit cleanly.
- `testAsyncDtor` verifies an async wrapper can destruct safely without leaving the loop in an unclean state.
- `testAsyncMove` checks that moving an async wrapper preserves safe destruction semantics.
- `testCrossAssignment` validates move conversion across compatible uv pointer wrapper types.
- `testAllMoves` is a compile-time/runtime smoke test that all move constructors exist.
- `testLoopReset` and `testLoopDestructor` ensure resetting or destroying `uv_loop_ptr` drains pending close callbacks.

## Dependencies
- `cmUVHandlePtr.h`.
- Bundled libuv headers.
- Standard threading and chrono headers.

## Integration Points
- Covers the safety guarantees relied on by higher-level asynchronous CMake components using wrapper-owned libuv resources.
- Tests both direct wrapper operations and interactions with raw libuv close semantics.

## Risks
- `testAsyncShutdown` depends on a real background thread and a two-second delay, so it is sensitive to scheduler behavior.
- The file mostly checks clean shutdown and pointer invalidation, not every possible callback ordering edge case.

## Test/Build Signals
- Returns `-1` on the first hard failure in `testAsyncShutdown`, then aggregates remaining boolean tests.
- Diagnostics report unclean loop exit, missed cleanup, or failed pointer invalidation.
- Clean `uv_run` completion is a key success signal throughout.
