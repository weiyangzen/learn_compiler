# Research: sources/dtc/tests/sw_tree1.c

## Purpose
Builds a canonical tree through the sequential-write API under several allocation strategies and checks the result.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_nop_node()`, `fdt_resize()`, `fdt_strerror()`, `fdt_create_with_flags()`, `fdt_add_reservemap_entry()`, `fdt_finish_reservemap()`, `fdt_begin_node()`, `fdt_property_string()`, `fdt_property_u32()`, `fdt_property_u64()`.
- Shared harness touchpoints: `xmalloc`, `FAIL`, `CONFIG`, `test_init`, `verbose_printf`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Selects an allocation mode, incrementally constructs the tree with sequential-write calls, may reallocate during creation, then validates the serialized result.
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
