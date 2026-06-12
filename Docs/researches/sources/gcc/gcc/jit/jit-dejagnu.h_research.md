# Research: sources/gcc/gcc/jit/jit-dejagnu.h

## Purpose
`jit-dejagnu.h` is a lightweight DejaGnu-style test harness header adapted for libgccjit unit tests. It provides C and C++ helpers for recording pass/fail-style outcomes, printing deterministic totals, and emitting a fixed completion marker that external harnesses can scrape.

## Important APIs/Data Structures
- Global counters: `passed`, `failed`, `untest`, `unresolve`, `xfailed`, and in C++ `xpassed`.
- `buffer[512]` stores formatted messages for the C helper functions.
- C-style inline functions: `pass`, `xpass`, `fail`, `xfail`, `untested`, `unresolved`, `note`, `totals`.
- Optional `_DEJAGNU_WAIT_` support inserts a tiny `select()` delay via `dg_wait()` to reduce dropped output in some environments.
- C++ additions:
  - `enum teststate`
  - `const char *outstate_list[]`
  - `class TestState`, which tracks the last state/message, prints totals in its destructor, and overloads `operator<<`.

## Control Flow
In the C path, each helper increments the corresponding global counter, formats a message into `buffer`, prints a tagged line, and optionally waits briefly. `totals()` prints aggregate counters and always ends with `jit-dg-harness-complete`, giving callers a stable end-of-run marker.

In the C++ path, constructing `TestState` zeroes all counters. Methods like `pass(std::string)` and `fail(std::string)` update both the global counters and the object’s `laststate`/`lastmsg` fields, then print through `std::cout`. Destroying the object calls `totals()`, so stack lifetime determines when the summary is emitted.

## Dependencies
- Standard C headers `stdio.h`, `stdarg.h`, `string.h`.
- Optional POSIX wait headers under `_DEJAGNU_WAIT_`.
- Standard C++ headers `iostream`, `iomanip`, `fstream`, `string` for the C++ helper class.

## Integration Points
- JIT tests can include this header directly without depending on the full DejaGnu runtime.
- The final `jit-dg-harness-complete` line is an integration contract for wrappers that need deterministic output termination.
- Both C and C++ test sources can share the same summary format because the C++ class mirrors the flat helper semantics.

## Risks
- The C path uses shared global counters and a shared fixed-size `buffer`, so it is not thread-safe and is unsuitable for parallel test execution in one process.
- `xpass` in the C path increments `passed` rather than `xpassed`, while the C++ path tracks unexpected passes separately; consumers need to understand that mismatch.
- `buffer` truncation is possible for long formatted messages.
- Destruction-based totals in `TestState` can produce summaries at surprising times if objects have non-obvious scope.

## Test/Build Signals
- Build-time signal: the header is standalone and intended for direct inclusion by tests in either C or C++ mode.
- Harness signal: successful runs should end with `jit-dg-harness-complete`, which external scripts can use as a completion check.
- Behavioral signal: pass/fail counts are printed directly to stdout, so test infrastructure depends on stable output wording and counter semantics.
