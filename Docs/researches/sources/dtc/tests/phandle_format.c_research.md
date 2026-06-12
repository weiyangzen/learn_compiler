# Research: sources/dtc/tests/phandle_format.c

## Purpose
Verifies accepted phandle property formats and resulting phandle values.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_path_offset()`, `fdt_strerror()`, `fdt_get_phandle()`, `fdt_getprop()`.
- Shared harness touchpoints: `CONFIG`, `test_init`, `load_blob`, `FAIL`, `check_getprop_cell`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_path_offset()`, `fdt_strerror()`, `fdt_get_phandle()`, `fdt_getprop()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.
- Consumes DTB fixtures produced elsewhere in the listed test set, so fixture shape and this test’s expectations must move together.

## Risks
- These cases encode compiler/linker semantics rather than just raw tree access, so regressions can come from DTC fixup generation as well as libfdt runtime code.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
