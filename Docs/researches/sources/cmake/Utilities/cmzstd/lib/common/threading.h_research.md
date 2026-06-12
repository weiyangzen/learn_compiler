# Research: sources/cmake/Utilities/cmzstd/lib/common/threading.h

## Purpose
`threading.h` abstracts threading primitives behind `ZSTD_pthread_*` names so the rest of `cmzstd` can use a pthread-like API on Windows, POSIX, and no-thread builds with a single include.

## Important APIs/data structures
- Windows multithread wrappers:
  - Mutex aliases/macros over `CRITICAL_SECTION`.
  - Condition-variable aliases/macros over `CONDITION_VARIABLE`.
  - `typedef HANDLE ZSTD_pthread_t;`.
  - Function declarations for `ZSTD_pthread_create()` and `ZSTD_pthread_join()`.
- POSIX release-mode wrappers:
  - Macro aliases directly mapping `ZSTD_pthread_mutex_*`, `ZSTD_pthread_cond_*`, `ZSTD_pthread_create()`, and `ZSTD_pthread_join()` to the corresponding `pthread_*` APIs.
- POSIX debug-mode wrappers:
  - Pointer-based `ZSTD_pthread_mutex_t` and `ZSTD_pthread_cond_t`.
  - Function declarations for custom init/destroy helpers implemented in `threading.c`.
- No-thread fallback:
  - Dummy integer typedefs and no-op macros for mutex/condition operations when `ZSTD_MULTITHREAD` is absent.

## Control flow
- The header chooses one of three implementations at preprocess time:
  - Windows wrapper if `ZSTD_MULTITHREAD` and `_WIN32` are defined.
  - POSIX wrapper if `ZSTD_MULTITHREAD` is defined on a non-Windows target.
  - No-op stub layer otherwise.
- Inside the POSIX path, `DEBUGLEVEL < 1` uses direct value-type pthread objects, while `DEBUGLEVEL >= 1` switches to pointer-based wrappers that require explicit allocation and destruction.
- The Windows branch also normalizes `WINVER`, `_WIN32_WINNT`, and `WIN32_LEAN_AND_MEAN` before including `<windows.h>`, and it remaps the `ERROR` macro to avoid collision with zstd’s error machinery.

## Dependencies
- `debug.h` supplies `DEBUGLEVEL` and error-macro context.
- `<windows.h>` is used for the Windows abstraction branch.
- `<pthread.h>` is used for the POSIX abstraction branch.

## Integration points
- `pool.c` is the primary in-scope consumer, using `ZSTD_pthread_*` names exclusively.
- `threading.c` provides the non-macro portions of the contract for the Windows branch and the debug POSIX branch.
- The stub no-thread branch enables the same higher-level code to compile even when multithreading support is excluded at build time.

## Risks
- The interface intentionally changes representation by platform and debug level; code that assumes concrete storage layout instead of using only the wrapper macros/functions will break.
- The no-thread branch defines no `ZSTD_pthread_t`, which prevents misuse but also means code must keep thread-type usage inside multithread-only blocks.
- The Windows branch manipulates global feature macros like `WINVER`; inclusion order issues could appear if another part of the build expects different values.

## Test/build signals
- The header is driven entirely by build flags, so configuration coverage is the main signal: Windows threaded, POSIX threaded release, POSIX threaded debug, and no-thread builds.
- The pointer-based debug POSIX mode is a deliberate misuse detector and should be included in sanitizer/debug CI when available.
- The `ERROR` macro remapping around `<windows.h>` is a concrete compatibility safeguard worth preserving in build tests.
