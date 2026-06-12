# Research: sources/dtc/tests/overlay.c

## Purpose
Applies a DT overlay and verifies resulting property, node, and phandle fixup semantics.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_strerror()`, `fdt_getprop_u32_by_poffset()`, `fdt_path_offset()`, `fdt_getprop()`, `fdt32_to_cpu()`, `fdt_overlay_change_int_property()`, `fdt_overlay_change_str_property()`, `fdt_overlay_add_str_property()`, `fdt_overlay_add_node()`, `fdt_overlay_add_subnode_property()`.
- Shared harness touchpoints: `FAIL`, `check_getprop_string`, `check_getprop_cell`, `check_property`, `load_blob`, `xmalloc`, `test_init`, `CONFIG`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Helper functions check post-overlay properties by path; `main()` opens base and overlay trees, applies `fdt_overlay_apply()`, then conditionally runs extra phandle checks when `/__symbols__` exists.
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
