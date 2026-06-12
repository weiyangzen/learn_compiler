# Research: sources/gcc/libbacktrace/atomic.c

## Purpose
`atomic.c` supplies compatibility implementations of a small atomic API when the compiler provides legacy `__sync_*` builtins but not newer atomic builtins. It keeps `libbacktrace`’s thread-capable state management buildable on older GCC-era toolchains.

## Important APIs/Data Structures
- Functions provided under `#if !defined(HAVE_ATOMIC_FUNCTIONS) && defined(HAVE_SYNC_FUNCTIONS)`:
  - `backtrace_atomic_load_pointer`
  - `backtrace_atomic_load_int`
  - `backtrace_atomic_store_pointer`
  - `backtrace_atomic_store_size_t`
  - `backtrace_atomic_store_int`
- These routines operate on raw pointers, `int`, and `size_t` values rather than custom structs.
- The implementation technique is repeated compare-and-swap using `__sync_bool_compare_and_swap`.

## Control Flow
- Each load function reads the current value, then loops until a compare-and-swap of the value to itself succeeds, using the CAS as both validation and barrier.
- Each store function reads the current value, then loops until CAS successfully replaces it with the desired new value.
- When the feature-test condition is false, this file compiles to no exported code and another atomic implementation is expected elsewhere.

## Dependencies
- Includes `config.h`, `backtrace.h`, `backtrace-supported.h`, and `internal.h`.
- Depends on configure-time feature macros `HAVE_ATOMIC_FUNCTIONS` and `HAVE_SYNC_FUNCTIONS`.
- Requires compiler support for the `__sync_bool_compare_and_swap` builtins in the fallback case.

## Integration Points
- `Makefile.in` includes `atomic.c` in the common library sources, so the file is always part of the build even if it compiles to nothing for modern toolchains.
- Supports thread-safe behavior advertised by `BACKTRACE_SUPPORTS_THREADS` and used when clients call `backtrace_create_state(..., threaded != 0, ...)`.
- Works with internal state-management code through function declarations likely provided by `internal.h`.

## Risks
- The fallback only covers toolchains with `__sync_*` support; environments with neither modern atomics nor legacy sync builtins need some other path.
- The code relies on busy-wait CAS loops for both loads and stores, which is simple but not necessarily optimal.
- Memory-order semantics are inherited from `__sync_*` builtins and may be stronger than necessary, with potential performance cost.
- Because this file is compiled conditionally, portability bugs may remain hidden on modern compilers that never exercise the fallback.

## Test/Build Signals
- Presence in the core source list shows atomic support is considered fundamental infrastructure, not an optional extension.
- The compile-time macros themselves are a build signal: successful configuration decides whether these compatibility definitions are emitted.
- Threaded tests mentioned in `Makefile.in` (`ttest`, `ttest_alloc`) are the most direct suite components likely to depend on correct atomic behavior, even though this file itself contains no standalone tests.
