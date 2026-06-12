# Research: sources/gcc/libbacktrace/edtest.c

## Purpose
`edtest.c` is a focused `libbacktrace` test program that stress-tests the library’s internal storage allocator while resolving a full stack trace. It forces allocation behavior away from free-list reuse and toward fresh mappings, then validates that `backtrace_full` still returns a coherent call chain with expected file and function metadata.

## Important APIs/Data Structures
- Public/backtrace-facing APIs used here are `backtrace_create_state` and `backtrace_full`.
- The test relies on shared test harness symbols from `testlib.h`, including `state`, `failures`, `struct info`, `struct bdata`, `callback_one`, `error_callback_one`, `error_callback_create`, and `check`.
- `test1` is marked `noinline`, `noclone`, `optnone`, and `unused` to keep call-stack shape predictable.
- The test reaches into `struct backtrace_state` internals by casting the public `state` pointer and setting `state_internal->lock_alloc = 1`.

## Control Flow
- `main` creates the global backtrace state using the executable path and `BACKTRACE_SUPPORTS_THREADS`.
- Immediately after state creation, it deliberately acquires the allocator lock by setting `lock_alloc = 1` on the internal state structure. The in-file comment explains the intent: force `backtrace_alloc` to use `mmap()` for new memory rather than reusing the library’s internal free list, simulating allocator contention patterns seen in multithreaded programs.
- `main` then calls `test1`.
- `test1` calls external function `f2(__LINE__) + 1`; returning a value is intentional to prevent tail-call optimization from collapsing stack frames.
- `f2` is implemented in the companion test file and calls back into `f3`.
- `f3` allocates a local buffer of 20 `struct info` records, initializes a `struct bdata` accumulator, records the expected source line for the `backtrace_full` call, and invokes `backtrace_full(state, 0, callback_one, error_callback_one, &data)`.
- After the call, `f3` checks for unexpected return codes, verifies that at least three frames were captured, and uses `check` to assert the expected top three frames: `f3` in `edtest.c`, `f2` in `edtest2_build.c`, and `test1` in `edtest.c`.
- It prints either `PASS: backtrace_full alloc stress` or `FAIL: backtrace_full alloc stress`, increments the global failure count on error, and returns the aggregated failure count.
- `main` exits with `EXIT_FAILURE` if any failures were recorded, otherwise `EXIT_SUCCESS`.

## Dependencies
- Includes generated `config.h`, public `backtrace.h`, generated `backtrace-supported.h`, internal `internal.h`, and shared test harness `testlib.h`.
- Depends on an external `state` global and related helpers from the test library.
- Depends on `f2` from the companion file and `f3` as the callback target that closes the call chain.

## Integration Points
- This is a white-box test, not a pure API consumer: it intentionally depends on the internal layout of `struct backtrace_state` to manipulate allocator behavior.
- The file integrates with the larger `libbacktrace` testsuite through `testlib.h`, shared globals, and the separate compilation unit that supplies `f2`.
- The expected frame names and file names mean the build system must preserve debug info and compile the companion source into the expected generated filename `edtest2_build.c`.

## Risks
- The test is tightly coupled to internal implementation details, especially `lock_alloc`; any refactor of allocator synchronization or `struct backtrace_state` layout can break the test without changing public behavior.
- It assumes a stable stack shape and source-file naming convention. Optimization changes, LTO, or differing generated filenames can invalidate the expected frames.
- The explicit cast from opaque state to internal state is unsafe outside the library’s own test environment.

## Test/Build Signals
- The file is itself a test/build signal: success indicates that `backtrace_full` still works when allocator reuse is intentionally disabled.
- `BACKTRACE_SUPPORTS_THREADS` influences state creation, so this test is sensitive to the configuration result produced by `configure.ac`.
- The `PASS`/`FAIL` output string and exit status provide simple harness-friendly signals.
- The use of noinline/no-tailcall preservation attributes signals that the build must respect debug-friendly compilation for the stack validation to remain meaningful.
