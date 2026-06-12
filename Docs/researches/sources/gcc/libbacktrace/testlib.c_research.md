# Research: sources/gcc/libbacktrace/testlib.c

## Purpose
Centralizes shared test callbacks, comparison helpers, and global state used by the libbacktrace test programs in this directory.

## Important APIs and Data Structures
- Globals `state` and `failures` are the common test process state.
- `base` strips directory prefixes from file paths.
- `check` validates one captured `struct info` entry.
- `callback_one`, `callback_two`, and `callback_three` adapt libbacktrace callbacks into test-owned buffers.
- `error_callback_one`, `error_callback_two`, `error_callback_three`, and `error_callback_create` define common failure behavior.

## Control Flow
Callbacks copy or record incoming data into structures from `testlib.h`, guarding against overflow with `max`/`index` checks. Error callbacks print diagnostics and mark the current test as failed, while `error_callback_create` aborts immediately because no test can proceed without a valid library state.

## Dependencies
Uses `filenames.h` for `IS_DIR_SEPARATOR`, the public libbacktrace callback ABI, and libc allocation/string formatting helpers.

## Integration Points
Every listed libbacktrace test except the sort/unit microtests depends on this helper file. It standardizes how tests compare file names, line numbers, and symbol information across different backtrace entry points.

## Risks
The helper duplicates strings with `strdup` but never frees them, which is acceptable for short-lived test processes. Because `check` requires both file and function names, tests using symbol-only formats need custom logic before calling it.

## Test/Build Signals
This file is infrastructure rather than a runnable test, but widespread dependence means breakage here cascades across the whole test suite. The immediate-exit constructor callback is a strong signal that setup errors should fail fast.
