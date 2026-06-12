# Research: sources/dtc/tests/notfound.c

## Purpose
Confirms that missing-node/property conditions return the documented libfdt error codes.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_strerror()`, `fdt_get_property()`, `fdt_getprop()`, `fdt_subnode_offset()`, `fdt_path_offset()`.
- Shared harness touchpoints: `FAIL`, `test_init`, `load_blob_arg`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_strerror()`, `fdt_get_property()`, `fdt_getprop()`, `fdt_subnode_offset()``.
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
- Negative tests must assert the precise error code; broadening acceptable failures would reduce diagnostic value.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
