# Research: sources/dtc/tests/sw_states.c

## Purpose
Exercises sequential-write state transitions and confirms that invalid call ordering returns `FDT_ERR_BADSTATE`.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_strerror()`, `fdt_create()`, `fdt_begin_node()`, `fdt_property_string()`, `fdt_end_node()`, `fdt_finish()`, `fdt_add_reservemap_entry()`, `fdt_finish_reservemap()`, `fdt_property_u32()`, `fdt_property_u64()`.
- Shared harness touchpoints: `verbose_printf`, `FAIL`, `test_init`, `xmalloc`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Alternates known-good sequential-write calls with intentionally illegal ones, expecting `FDT_ERR_BADSTATE` after state violations.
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
