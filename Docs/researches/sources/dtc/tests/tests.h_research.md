# Research: sources/dtc/tests/tests.h

## Purpose
Defines the shared C test harness contract for the listed libfdt tests. It standardizes return codes, PASS/FAIL/CONFIG behavior, verbose logging, shared assertion helpers, and blob-loading utility declarations.

## Important APIs/Data Structures
- Return-code constants `RC_PASS`, `RC_CONFIG`, `RC_FAIL`, and `RC_BUG` define the contract expected by shell harnesses.
- Macros `PASS()`, `PASS_INCONCLUSIVE()`, `IRRELEVANT()`, `FAIL()`, `CONFIG()`, and `TEST_BUG()` are the dominant control API for all C tests.
- Helper declarations such as `check_mem_rsv()`, `check_property()`, `check_getprop()`, `check_get_prop_offset()`, `check_getprop_addrrange()`, `load_blob()`, `load_blob_arg()`, `save_blob()`, and `open_blob_rw()` define the reusable testing surface.
- Macro helpers like `check_property_cell`, `check_getprop_cell`, `check_getprop_64`, and `check_getprop_string` encode common endian/length transformations around libfdt calls.

## Control Flow
- As a header, it contributes compile-time structure rather than runtime flow.
- Runtime control is largely macro-based: tests call `test_init()` then terminate through one of the macros here, which in turn call `cleanup()` before exiting.

## Dependencies
- Includes `util.h` and assumes standard C library facilities such as `strcmp()`, `strlen()`, `printf()`, and `exit()` are available to translation units that include it.
- Couples directly to `testutils.c`, which implements almost all declared helpers.

## Integration Points
- Every listed C test that includes `tests.h` inherits its exit-code conventions and helper vocabulary.
- `run_tests.sh` and `testutils.sh` implicitly depend on the exit/print format created by these macros when they judge success or failure.

## Risks
- Macro-based exits make control flow abrupt; any test that forgets to put cleanup into `cleanup()` rather than after `PASS()`/`FAIL()` will leak resources.
- Output wording is part of the public test contract because the shell harnesses parse PASS/FAIL and sometimes diagnostics.

## Test/Build Signals
- listed in `tests/Makefile.tests`; shared helper consumed by many listed tests.
