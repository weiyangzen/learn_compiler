# Research: sources/dtc/tests/mangle-layout.c

## Purpose
Perturbs blob layout details to ensure libfdt can still process semantically valid but oddly arranged trees.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_header_size_()`, `fdt_set_magic()`, `fdt_set_version()`, `fdt_set_last_comp_version()`, `fdt_set_boot_cpuid_phys()`, `fdt_boot_cpuid_phys()`, `fdt_off_mem_rsvmap()`, `fdt_num_mem_rsv()`, `fdt_off_dt_struct()`, `fdt_size_dt_struct()`.
- Shared harness touchpoints: `CONFIG`, `test_init`, `load_blob`, `FAIL`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_header_size_()`, `fdt_set_magic()`, `fdt_set_version()`, `fdt_set_last_comp_version()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<limits.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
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
