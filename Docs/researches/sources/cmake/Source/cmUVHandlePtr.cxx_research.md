# Research: sources/cmake/Source/cmUVHandlePtr.cxx

## Purpose
Implements RAII wrappers around libuv loops and handles so CMake code can use libuv resources safely with C++ ownership semantics.

## Important APIs/Data Structures
Defines `uv_loop_ptr`, templated `uv_handle_ptr_base_` and `uv_handle_ptr_` behaviors, specialized deleters for `uv_async_t` and `uv_signal_t`, concrete init/start/stop helpers for async, signal, pipe, process, timer, tty, and idle handles, and a wrapper `uv_write(...)` that transfers write-request ownership to the event loop.

## Control Flow
`uv_loop_ptr::init` allocates and initializes a loop, while the loop deleter runs the loop to completion and then closes it. Handle allocation uses `calloc` plus shared-pointer deleters that call `uv_close` and free memory asynchronously. Specialized deleters add thread-safety (`uv_async_t`) or stop semantics (`uv_signal_t`). The custom `uv_write` allocates a request object, passes ownership to libuv on success, and reacquires ownership in the completion callback.

## Dependencies
Depends on libuv, standard synchronization utilities, and `cm/memory` for unique-pointer helpers. Assertions are used extensively to enforce expected libuv lifecycle states.

## Integration Points
These wrappers underpin higher-level components such as `cmUVProcessChain`, `cmUVStreambuf`, and any asynchronous or process-management code that needs safe libuv cleanup in CMake.

## Risks
The design assumes the event loop will be allowed to drain so delayed `uv_close` callbacks can free memory; abandoning a loop early can leak or leave callbacks pending. The async-handle specialization uses a mutex to close a thread-safety gap around `uv_async_send`, so regressions there could reintroduce use-after-free races.

## Test/Build Signals
Key behavior signals include loop shutdown running pending close callbacks, safe async send during concurrent teardown, and cancellation-safe `uv_write` cleanup. Build behavior differs under `CMAKE_BOOTSTRAP`, which excludes async and tty wrappers.
