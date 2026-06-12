# Research: sources/gcc/libbacktrace/mtest.c

## Purpose
Validates libbacktrace behavior against binaries that ship only minidebuginfo in `.gnu_debugdata`. The expected capability is symbol-name recovery without full file/line recovery.

## Important APIs and Data Structures
- `callback_mtest` wraps `callback_one` and additionally captures PCs for later `backtrace_syminfo` checks.
- `test1` exercises `backtrace_full` on non-inlined functions.
- `test3` exercises `backtrace_simple` plus explicit symbol lookup.
- `test5` checks symbol resolution for a global variable when data symbol support is enabled.
- Uses shared test structures `info`, `bdata`, `sdata`, and `symdata` from `testlib.h`.

## Control Flow
`main` creates a global backtrace state and conditionally runs tests based on `BACKTRACE_SUPPORTED` and `BACKTRACE_SUPPORTS_DATA`. `test1` collects frames, notices that minidebuginfo may omit function names in the full trace, and backfills them via `backtrace_syminfo`. `test3` takes the simple-PC path and resolves the first few PCs into names. `test5` probes a data address slightly inside `global` to verify size and starting address handling.

## Dependencies
Depends on the libbacktrace public API, feature macros from `backtrace-supported.h`, and shared test callbacks from `testlib.c`.

## Integration Points
This is a consumer-level regression test for the decompression and symbol-table pipeline that feeds `.gnu_debugdata` handling elsewhere in libbacktrace. It also validates that `backtrace_full`, `backtrace_simple`, and `backtrace_syminfo` agree on frame ordering.

## Risks
The test is intentionally sensitive to inlining, cloning, and tailcall optimization, so it uses attributes like `noinline`, `noclone`, and `optnone`. Toolchain differences that rename clones or alter data symbol exposure can make failures noisy even when the library is mostly correct.

## Test/Build Signals
Emits `PASS`/`FAIL` lines per scenario and returns process failure if any subtest increments the shared `failures` counter. Its build is meaningful only when libbacktrace is compiled with minidebuginfo support in the surrounding GCC tree.
