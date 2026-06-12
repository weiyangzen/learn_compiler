# Research: sources/dtc/tests/add_subnode_with_nops.c

## Purpose
Exercises adding a subnode into a tree that already contains NOP markers, verifying that structural edits remain valid after prior logical deletions.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_nop_node()`, `fdt_strerror()`, `fdt_create()`, `fdt_finish_reservemap()`, `fdt_begin_node()`, `fdt_property_cell()`, `fdt_end_node()`, `fdt_finish()`, `fdt_totalsize()`, `fdt_open_into()`.
- Shared harness touchpoints: `FAIL`, `test_init`, `xmalloc`, `verbose_printf`, `check_getprop_cell`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_nop_node()`, `fdt_strerror()`, `fdt_create()`, `fdt_finish_reservemap()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<ctype.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.

## Risks
- Writable-blob tests are sensitive to spare-buffer sizing; a fixture size change can flip a success case into `FDT_ERR_NOSPACE`.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
