# Research: sources/dtc/tests/get_next_tag_invalid_prop_len.c

## Purpose
Stresses tag walking when a property length is malformed, ensuring the parser reports the right failure.

## Important APIs/Data Structures
- Key libfdt APIs: `fdt_next_tag()`, `fdt_strerror()`, `fdt_next_tag_test()`, `fdt_create()`, `fdt_finish_reservemap()`, `fdt_begin_node()`, `fdt_property_u32()`, `fdt_end_node()`, `fdt_finish()`, `fdt_first_property_offset()`.
- Shared harness touchpoints: `FAIL`, `test_init`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- The main assertion phase is driven by ``fdt_next_tag()`, `fdt_strerror()`, `fdt_next_tag_test()`, `fdt_create()``.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<stdint.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.

## Risks
- Negative tests must assert the precise error code; broadening acceptable failures would reduce diagnostic value.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
