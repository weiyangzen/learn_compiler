# Research: sources/dtc/tests/overlay_bad_fixup.c

## Purpose
Confirms that malformed overlay fixups are rejected with the expected error path.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_strerror()`, `fdt_open_into()`, `fdt_overlay_apply()`.
- Shared harness touchpoints: `FAIL`, `load_blob`, `xmalloc`, `test_init`, `CONFIG`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_strerror()`, `fdt_open_into()`, `fdt_overlay_apply()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdio.h>`, `<libfdt.h>`, `"tests.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.
- Consumes DTB fixtures produced elsewhere in the listed test set, so fixture shape and this test’s expectations must move together.

## Risks
- Writable-blob tests are sensitive to spare-buffer sizing; a fixture size change can flip a success case into `FDT_ERR_NOSPACE`.
- These cases encode compiler/linker semantics rather than just raw tree access, so regressions can come from DTC fixup generation as well as libfdt runtime code.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
