# Research: sources/binutils-gdb/libbacktrace/edtest.c

Source group: `group-000509-61a3819f1b97`
Grouped report: `Docs/researches/groups/group-000509-61a3819f1b97_research.md`

## `sources/binutils-gdb/libbacktrace/edtest.c`

- Purpose: Stress/regression test for libbacktrace allocation behavior during `backtrace_full`, while still validating frame/file/line resolution.
- Important symbols:
  - `test1` is marked `noinline`/`noclone` to preserve stack shape.
  - `f3` captures a backtrace, checks minimum frame count, and validates the top three frames using `check(...)`.
  - `main` creates the backtrace state and then forcibly sets `state_internal->lock_alloc = 1`.
- Dependencies:
  - Public and generated headers: `backtrace.h`, `backtrace-supported.h`.
  - Internal/private ABI: `internal.h` for direct access to `struct backtrace_state`.
  - Test harness helpers from `testlib.h`: visible use of `state`, `callback_one`, `error_callback_one`, `check`, `failures`, `struct info`, and `struct bdata`.
  - External cross-TU call chain through `f2` and `f3`.
- Integration role: this is not library code; it is a targeted test that forces allocator behavior away from free-list reuse and toward fresh mappings, then confirms unwinding and source attribution still work under that stress path.
- Risks:
  - It intentionally depends on internal state layout (`lock_alloc`), so it is tightly coupled to allocator internals.
  - Assertions are build-sensitive: exact filenames and line numbers must match expected compilation behavior.
  - Fixed storage for 20 frames means the test only checks a shallow prefix.
- Study notes: the test avoids tail-call optimization by adding constants to return values, because tail calls would collapse frames and make the expected backtrace invalid.
