# Research: sources/dtc/tests/fs_tree1.c

## Purpose
Exercises filesystem-to-DT conversion, creating a temporary directory tree and checking the produced blob.

## Important APIs/Data Structures
- Shared harness touchpoints: `FAIL`, `test_init`, `CONFIG`, `PASS`.

## Control Flow
- Starts in `main()`, calls `test_init()`, validates arguments when needed, then loads or opens a DT blob before running assertions.
- Creates filesystem content on disk, invokes the filesystem import path, then inspects the resulting blob and removes temporary state in cleanup paths.
- Ends via `PASS()` on success; any mismatch aborts immediately through `FAIL()` or `CONFIG()`.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<limits.h>`, `<stdint.h>`, `<sys/stat.h>`, `<errno.h>`, `<unistd.h>`, `<fcntl.h>`, `<libfdt.h>`, `"tests.h"`, `"testdata.h"`.
- Relies on `libfdt` for DT parsing/mutation and on the shared test harness in `tests.h`/`testutils.c` for loading blobs and reporting failures.
- Consumes constants from `testdata.h`, so expected values are centralized rather than repeated locally.

## Integration Points
- Registration/consumption: listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Typically runs inside the shared test convention established by `tests.h` and `testutils.c`, which standardize loading, cleanup, and PASS/FAIL reporting.

## Risks
- Uses filesystem state and temporary paths, so environment permissions and cleanup behavior matter.

## Test/Build Signals
- listed in `tests/Makefile.tests`; listed in `tests/meson.build`.
- Uses the C test harness macros from `tests.h`; success is normally reported through `PASS()` and failures through `FAIL()` or `CONFIG()`.
