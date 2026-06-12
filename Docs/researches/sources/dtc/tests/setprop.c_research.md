# Research: sources/dtc/tests/setprop.c

## Purpose
Tests replacing and creating properties in a writable tree.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_setprop()`, `fdt_open_into()`, `fdt_strerror()`, `fdt_setprop_string()`, `fdt_setprop_empty()`, `fdt_setprop_u32()`, `fdt_setprop_cell()`, `fdt_setprop_u64()`.
- Shared harness touchpoints: `test_init`, `load_blob_arg`, `xmalloc`, `FAIL`, `check_getprop_cell`, `verbose_printf`, `check_getprop_string`, `check_getprop`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_setprop()`, `fdt_open_into()`, `fdt_strerror()`, `fdt_setprop_string()``.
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
