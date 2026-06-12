# Research: sources/gcc/libbacktrace/btest.c

## Purpose
`btest.c` is the main externally visible API regression test for `libbacktrace`. It checks stack walking, inline frame reconstruction, PC-to-source resolution, symbol lookup, and file-descriptor hygiene using the public interface.

## Important APIs/Data Structures
- Public APIs under test:
  - `backtrace_create_state`
  - `backtrace_full`
  - `backtrace_simple`
  - `backtrace_pcinfo`
  - `backtrace_syminfo`
- Test-side data structures come from `testlib.h` and are populated here:
  - `struct info`
  - `struct bdata`
  - `struct sdata`
  - `struct symdata`
- Local test cases:
  - `test1`/`f2`/`f3` for non-inlined `backtrace_full`
  - `test2`/`f12`/`f13` for inlined `backtrace_full`
  - `test3`/`f22`/`f23` for non-inlined `backtrace_simple` plus `backtrace_pcinfo` and `backtrace_syminfo`
  - `test4`/`f32`/`f33` for inlined `backtrace_simple`
  - `test5` for variable symbol lookup
- File-descriptor tracking uses `fstat_status[]` plus `check_available_files` and `check_open_files`.

## Control Flow
- `main` snapshots descriptor availability, creates shared library state, conditionally runs tests under `BACKTRACE_SUPPORTED`, optionally includes data-symbol validation under `BACKTRACE_SUPPORTS_DATA`, then verifies no unexpected descriptors were left open.
- `test1` and `test2` create controlled call stacks and invoke `backtrace_full`, then verify captured frames against expected line numbers, function names, and source file names.
- `test3` uses `backtrace_simple` to gather raw PCs, then resolves those PCs with `backtrace_pcinfo` and `backtrace_syminfo` to validate both source and symbol lookup.
- `test4` repeats the raw-PC path for an inlined call chain, checking that inline metadata can still be reconstructed from `backtrace_pcinfo`.
- `test5` calls `backtrace_syminfo` on a global variable address and checks symbol name, start value, and size.
- Each test prints `PASS` or `FAIL` and increments the shared `failures` counter on mismatch.

## Dependencies
- Includes standard headers for process and file operations, plus `filenames.h`, `backtrace.h`, `backtrace-supported.h`, and `testlib.h`.
- Depends heavily on helper callbacks and validation routines declared in `testlib.h`, such as `callback_one`, `callback_two`, `callback_three`, `error_callback_*`, and `check`.
- Uses `fstat` and `close` to detect leaked descriptors.

## Integration Points
- Built by `Makefile.in` into `btest`, `btest_alloc`, and `btest_lto`, so the same test logic covers default, allocation-backed, and LTO-linked variants.
- Provides the main evidence that the API described in `backtrace.h` behaves correctly for both inline and non-inline frames.
- Indirectly validates `backtrace.c` and symbol/debug readers by checking resolved names and source lines rather than only return codes.

## Risks
- The tests are sensitive to compiler optimization behavior; attributes such as `noinline`, `noclone`, `optnone`, and `always_inline` are used to force expected frame shapes, but toolchains may still differ.
- Symbol-name checks sometimes allow prefixes because compilers may generate clones; this is pragmatic but can mask certain naming regressions.
- The test uses fixed-size arrays of 20 entries, which is sufficient for the intended short call chains but not a general stress test.
- Descriptor-leak detection only checks a small numeric range, so leaks on higher-numbered descriptors would be missed.

## Test/Build Signals
- `Makefile.in` defines explicit `btest.log`, `btest_alloc.log`, and `btest_lto.log` targets, showing this source is central to `make check`.
- Runtime output consists of individual `PASS`/`FAIL` lines for each API scenario, followed by process exit status derived from the shared `failures` count.
- Conditional guards `BACKTRACE_SUPPORTED` and `BACKTRACE_SUPPORTS_DATA` show that some assertions are feature-dependent even when the binary is built successfully.
