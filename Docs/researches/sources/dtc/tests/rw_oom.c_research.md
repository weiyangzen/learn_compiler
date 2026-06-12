# Research: sources/dtc/tests/rw_oom.c

## Purpose
Exercises writable-tree operations under a deliberately tight space budget to ensure `NOSPACE` handling stays correct.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_nop_node()`, `fdt_strerror()`, `fdt_create_empty_tree()`, `fdt_add_mem_rsv()`, `fdt_setprop_string()`, `fdt_setprop_u32()`, `fdt_setprop_u64()`, `fdt_add_subnode()`, `fdt_size_dt_strings()`, `fdt_pack()`.
- Shared harness touchpoints: `FAIL`, `test_init`, `xmalloc`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_nop_node()`, `fdt_strerror()`, `fdt_create_empty_tree()`, `fdt_add_mem_rsv()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<ctype.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.

## Risks
- The assertions are tightly coupled to canonical test-tree fixtures, so changing fixture contents can require coordinated expectation updates.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
