# Research: sources/dtc/tests/dtb_reverse.c

## Purpose
Builds a reversed-order DT representation to check that low-level walking and reserialization still produce a valid tree.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_strerror()`, `fdt_num_mem_rsv()`, `fdt_get_mem_rsv()`, `fdt_add_reservemap_entry()`, `fdt_getprop_by_offset()`, `fdt_next_property_offset()`, `fdt_property()`, `fdt_get_path()`, `fdt_next_node()`, `fdt_get_name()`.
- Shared harness touchpoints: `FAIL`, `verbose_printf`, `test_init`, `CONFIG`, `load_blob`, `xmalloc`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Uses recursive helpers to reverse reserve-map and structural ordering, building a new blob before equality checks.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<stdint.h>`, `<limits.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.
- Consumes DTB fixtures produced elsewhere in the listed test set, so fixture shape and this test’s expectations must move together.

## Risks
- The test is intentionally layout-sensitive or traversal-sensitive, so equivalent-tree assumptions can hide ordering bugs if the comparison logic is weakened.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
