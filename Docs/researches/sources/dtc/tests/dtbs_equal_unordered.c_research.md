# Research: sources/dtc/tests/dtbs_equal_unordered.c

## Purpose
Compares two DTBs while tolerating ordering differences, stressing semantic rather than bytewise equivalence.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_strerror()`, `fdt64_to_cpu()`, `fdt_num_mem_rsv()`, `fdt_off_mem_rsvmap()`, `fdt_get_mem_rsv()`, `fdt_first_property_offset()`, `fdt_next_property_offset()`, `fdt_getprop_by_offset()`, `fdt_getprop()`, `fdt_get_property()`.
- Shared harness touchpoints: `PASS`, `FAIL`, `verbose_printf`, `CONFIG`, `test_init`, `load_blob`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Traverses both trees semantically rather than relying on original ordering, which makes node/property comparison logic more involved than the ordered variant.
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
