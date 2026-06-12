# Research: sources/dtc/tests/nopulate.c

## Purpose
Exercises tree population behavior around NOP entries and subsequent normalization.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_next_tag()`, `fdt_off_dt_struct()`, `fdt_version()`, `fdt_size_dt_struct()`, `fdt_totalsize()`, `fdt_set_totalsize()`, `fdt_set_size_dt_struct()`, `fdt_off_mem_rsvmap()`, `fdt_set_off_mem_rsvmap()`, `fdt_off_dt_strings()`.
- Shared harness touchpoints: `test_init`, `CONFIG`, `load_blob`, `FAIL`, `xmalloc`, `verbose_printf`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_next_tag()`, `fdt_off_dt_struct()`, `fdt_version()`, `fdt_size_dt_struct()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<limits.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.
- Consumes DTB fixtures produced elsewhere in the listed test set, so fixture shape and this test’s expectations must move together.

## Risks
- The assertions are tightly coupled to canonical test-tree fixtures, so changing fixture contents can require coordinated expectation updates.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
