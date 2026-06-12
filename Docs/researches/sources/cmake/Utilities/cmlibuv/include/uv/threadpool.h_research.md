# Research: sources/cmake/Utilities/cmlibuv/include/uv/threadpool.h

## Purpose
`uv/threadpool.h` defines the internal work-item structure shared by libuv's background threadpool subsystems.

## Important APIs/Data Structures
- Declares `struct uv__work` with:
  - `void (*work)(struct uv__work *w)`
  - `void (*done)(struct uv__work *w, int status)`
  - `struct uv_loop_s* loop`
  - `struct uv__queue wq`

## Control Flow
- The structure models a two-phase lifecycle: background execution through `work`, then loop-thread completion through `done`.
- The embedded queue node lets work items move through internal pending/active/completed queues managed by threadpool code.

## Dependencies
- Depends on forward declarations of `uv_loop_s` and `uv__queue` from surrounding headers.

## Integration Points
- `uv/unix.h` embeds `uv__work` inside higher-level request types such as `uv_getaddrinfo_t`, `uv_getnameinfo_t`, `uv_fs_t`, and `uv_work_t`.
- Backend threadpool code uses this struct as the common substrate regardless of public request type.

## Risks
- It is marked private, so external code should not rely on it; ABI changes are easier here than in public structs.
- The callbacks are untyped beyond `uv__work*`, so container-of assumptions in callers must stay consistent.

## Test/Build Signals
- Threadpool, DNS, filesystem async, and generic `uv_queue_work()` tests all implicitly validate this struct layout and callback contract.
