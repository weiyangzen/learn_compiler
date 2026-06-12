# Research: sources/gcc/gcc/selftest-rtl.h

## Purpose
This header declares RTL-specific helpers for GCC's `CHECKING_P` selftest framework. It gives tests a compact way to compare RTL objects, validate printed RTL dumps, and inspect synthesized RTL CFGs without pulling test-only utilities into production builds.

## Important APIs/data structures
- `assert_rtl_dump_eq(const location &, const char *, rtx, rtx_reuse_manager *)`: compares an RTL object's compact dump against expected text.
- `ASSERT_RTL_DUMP_EQ` and `ASSERT_RTL_DUMP_EQ_WITH_REUSE`: convenience macros that capture source location through `SELFTEST_LOCATION`.
- `assert_rtx_eq_at` and `ASSERT_RTX_EQ`: semantic RTL equality assertions.
- `assert_rtx_ptr_eq_at` and `ASSERT_RTX_PTR_EQ`: pointer-identity assertions for `rtx`.
- `rtl_dump_test`: RAII helper for tests that dump RTL functions to a file path.
- `get_insn_by_uid(int)` and `verify_three_block_rtl_cfg(function *)`: utility hooks for locating instructions and validating a small CFG shape.

## Control flow
- Most entry points are macros that package the current file/line/function and forward to assertion helpers.
- A test typically builds or parses RTL, calls one of the `ASSERT_*` macros, and aborts through the common selftest failure path if expectations are violated.
- `rtl_dump_test` is designed for scoped setup/teardown around dump-based tests.

## Dependencies
- Depends on `selftest.h` conventions such as `location`, `SELFTEST_LOCATION`, and statement-wrapper macros.
- Uses GCC RTL types such as `rtx`, `rtx_insn`, `function`, and `rtx_reuse_manager`.
- Entire interface is gated by `#if CHECKING_P`.

## Integration points
- Included by RTL selftests and dump-verification tests elsewhere in GCC.
- Bridges generic selftest infrastructure with RTL pretty-printing and CFG validation code.
- Reuse-manager support suggests integration with dump canonicalization paths that need stable naming across shared nodes.

## Risks
- Pointer-equality and structural-equality assertions serve different purposes; using the wrong macro can hide aliasing bugs or create brittle tests.
- Dump-based assertions are sensitive to formatting changes in RTL printers.
- Because the declarations disappear when `CHECKING_P` is false, production code must not depend on them.

## Test/build signals
- Built only in checking-enabled configurations.
- Intended to support `-fself-test` execution through RTL-oriented test units such as `rtl_tests_cc_tests` and related helpers declared in the broader selftest system.
