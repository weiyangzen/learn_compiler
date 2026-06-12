# Research: sources/dtc/tests/subnode_iterate.c

## Purpose
Verifies `fdt_next_subnode()` traversal against an expected child count property.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_next_subnode()`, `fdt_getprop()`, `fdt_get_name()`, `fdt32_to_cpu()`, `fdt_for_each_subnode()`.
- Shared harness touchpoints: `FAIL`, `test_init`, `CONFIG`, `load_blob`, `PASS`.
- Local helper routines/macros shape the scenario: `fdt_for_each_subnode`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Reads an expected child count from each node’s `subnodes` property, iterates children with `fdt_for_each_subnode`/`fdt_next_subnode`, and compares counts.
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
- The assertions are tightly coupled to canonical test-tree fixtures, so changing fixture contents can require coordinated expectation updates.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
