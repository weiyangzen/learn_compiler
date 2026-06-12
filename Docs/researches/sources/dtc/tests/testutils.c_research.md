# Research: sources/dtc/tests/testutils.c

## Purpose
Implements the shared C-side utility layer for the listed libfdt tests. It owns process-level test initialization, signal cleanup, canonical property/memory-reservation assertions, blob loading/saving, valgrind preparation, and helpers for opening writable copies of DTBs.

## Important APIs/Data Structures
- Global harness state is minimal but important: `verbose_test` gates tracing and `test_name` identifies the currently running testcase.
- Major exported functions are `test_init()`, `check_mem_rsv()`, `check_property()`, `check_getprop()`, `check_get_prop_offset()`, `check_getprop_addrrange()`, `nodename_eq()`, `vg_prepare_blob()`, `load_blob()`, `load_blob_arg()`, `save_blob()`, and `open_blob_rw()`.
- `sigint_handler()` is a local integration point between POSIX signals and test cleanup.
- Valgrind hooks (`VALGRIND_MAKE_MEM_UNDEFINED`, `VALGRIND_MAKE_MEM_DEFINED`) are either real memcheck calls or no-op shims depending on `NO_VALGRIND`.

## Control Flow
- `test_init()` records the test name, installs a SIGINT handler, reads `QUIET_TEST`, and emits a startup trace when verbosity is enabled.
- Assertion helpers read data back through libfdt APIs, decode endianness/metadata, and fail immediately on any mismatch.
- `vg_prepare_blob()` marks only valid DT header/reservation/strings/structure regions as defined, which prevents memcheck noise while still surfacing genuine uninitialized-byte bugs.
- Blob lifecycle helpers load data from disk, optionally resize/move it, and write it back through utilfdt wrappers.

## Dependencies
- Depends on POSIX/userland facilities including signals, file descriptors, `getpid()`, and optional Valgrind headers.
- Includes `libfdt.h`, `libfdt_internal.h`, `tests.h`, and `testdata.h`, so it bridges low-level blob semantics with high-level test expectations.

## Integration Points
- Nearly every listed C test calls into this file through `tests.h`.
- `run_tests.sh` depends on the output/exit conventions set up by these helpers, especially `FAIL()`/`CONFIG()` paths and verbose traces.
- `utilfdt_read_err()` and `utilfdt_write_err()` are external utility dependencies used to move blobs between disk and memory.

## Risks
- `vg_prepare_blob()` embeds detailed knowledge of valid memory regions for both normal and sequential-write trees; format changes can invalidate those assumptions.
- Because helpers abort immediately on mismatch, subtle helper bugs can fan out across many tests and look like wide regressions.
- Signal handling is centralized here, so cleanup semantics for all tests depend on `cleanup()` implementations being correct.

## Test/Build Signals
- listed in `tests/Makefile.tests`; shared helper consumed by many listed tests.
