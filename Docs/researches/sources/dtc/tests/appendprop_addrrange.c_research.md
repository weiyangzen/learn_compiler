# Research: sources/dtc/tests/appendprop_addrrange.c

## Purpose
Validates `fdt_appendprop_addrrange()` encoding for address/size tuples across variable cell widths.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_appendprop_addrrange()`, `fdt_open_into()`, `fdt_strerror()`, `fdt_setprop_cell()`, `fdt_path_offset()`.
- Shared harness touchpoints: `CONFIG`, `test_init`, `load_blob`, `xmalloc`, `FAIL`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Parses address/size cell counts from argv, appends multiple encoded ranges, then re-reads the property through the shared helper to verify exact bytes.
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
- Writable-blob tests are sensitive to spare-buffer sizing; a fixture size change can flip a success case into `FDT_ERR_NOSPACE`.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
