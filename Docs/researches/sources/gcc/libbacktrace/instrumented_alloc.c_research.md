# Research: sources/gcc/libbacktrace/instrumented_alloc.c

## Purpose
`instrumented_alloc.c` is a test-only allocation shim that compiles `alloc.c` under redefined `malloc` and `realloc` symbols. It lets tests force the Nth allocation to fail, which is useful for verifying libbacktrace cleanup and error propagation under memory pressure.

## Important APIs/Data Structures
- `instrumented_malloc(size_t)` and `instrumented_realloc(void *, size_t)`: wrappers that optionally fail before delegating to the real allocator and increment the allocation counter on success.
- `at_fail_alloc_p()`: returns true when the next allocation should fail.
- `get_nr_allocs()`: exposes the total number of successful allocations seen so far.
- `set_fail_at_alloc(uint64_t)`: configures which allocation index should fail.
- `nr_allocs` and `fail_at_alloc`: static global counters controlling the instrumentation state.
- `#define malloc instrumented_malloc` and `#define realloc instrumented_realloc` around `#include "alloc.c"`: the key mechanism that recompiles the allocator implementation under fault-injecting hooks.

## Control Flow
The file first includes the same headers as `alloc.c` so the later macro redefinitions only affect the included implementation body rather than unrelated declarations. It then renames `malloc` and `realloc`, includes `alloc.c`, and undefines the macros again. That means every allocator call made from inside `alloc.c` routes through `instrumented_malloc(...)` or `instrumented_realloc(...)`.

At runtime, both wrappers check `at_fail_alloc_p()`. If the configured failure point matches the next allocation, the function returns `NULL` immediately. Otherwise it calls the real C library allocator and increments `nr_allocs` on success. `realloc` intentionally skips failure injection when `size == 0`, mirroring the special semantics of zero-sized reallocation paths.

## Dependencies
- `alloc.c`, which is textually included and therefore compiled as part of this translation unit.
- `config.h`, `backtrace.h`, and `internal.h` for the same allocator-facing types as the normal implementation.
- Standard `malloc`/`realloc` plus `uint64_t`.

## Integration Points
- Used by tests that need deterministic allocation-failure injection without modifying production allocator code.
- Shares the exact `alloc.c` logic with the production build, which keeps test coverage focused on real error-handling branches rather than a separate mock allocator implementation.
- The exported helpers (`get_nr_allocs`, `set_fail_at_alloc`) provide a small control surface for test harnesses in the same subtree.

## Risks
- The instrumentation uses global mutable counters, so tests must reset state carefully and are not naturally thread-safe.
- Counting successful `realloc` calls as new allocations is pragmatic for fault injection but not a perfect model of heap operations.
- Because the mechanism relies on textual inclusion plus macro substitution, it is easy to break if `alloc.c` grows new allocation entrypoints that are not covered by the macros.

## Test/Build Signals
- The file is explicitly for testing purposes; the opening comment states the failure-injection intent.
- Successful compilation proves `alloc.c` can be recompiled in this alternate mode without header-order issues.
- The exposed counters make it straightforward to write deterministic tests that sweep `fail_at_alloc` across every allocation site in `alloc.c`.
