# Research: sources/dtc/tests/del_property.c

## Purpose
Tests property deletion, re-reading surviving properties and total-size effects after compaction.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_delprop()`, `fdt_totalsize()`, `fdt_strerror()`, `fdt_getprop()`, `fdt_pack()`.
- Shared harness touchpoints: `test_init`, `load_blob_arg`, `open_blob_rw`, `check_getprop_cell`, `verbose_printf`, `FAIL`, `check_getprop`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_delprop()`, `fdt_totalsize()`, `fdt_strerror()`, `fdt_getprop()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<ctype.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.
- Consumes DTB fixtures produced elsewhere in the listed test set, so fixture shape and this test’s expectations must move together.

## Risks
- Writable-blob tests are sensitive to spare-buffer sizing; a fixture size change can flip a success case into `FDT_ERR_NOSPACE`.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
