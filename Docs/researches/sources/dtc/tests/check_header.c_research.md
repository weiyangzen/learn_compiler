# Research: sources/dtc/tests/check_header.c

## Purpose
Mutates header fields and ensures `fdt_check_header()` reports the correct validation errors.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_totalsize()`, `fdt_move()`, `fdt_check_header()`, `fdt_strerror()`, `fdt_set_magic()`, `fdt_magic()`, `fdt_set_version()`, `fdt_set_last_comp_version()`, `fdt_set_totalsize()`, `fdt_off_dt_struct()`.
- Shared harness touchpoints: `xmalloc`, `verbose_printf`, `FAIL`, `test_init`, `load_blob`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The `CHECK_MANGLE` macro clones a template blob, applies one header mutation per case, and immediately checks `fdt_check_header()` against the expected error code.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdio.h>`, `<libfdt.h>`, `"tests.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.
- Consumes DTB fixtures produced elsewhere in the listed test set, so fixture shape and this test’s expectations must move together.

## Risks
- Negative tests must assert the precise error code; broadening acceptable failures would reduce diagnostic value.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
