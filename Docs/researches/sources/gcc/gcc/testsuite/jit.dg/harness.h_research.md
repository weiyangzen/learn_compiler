# Research: sources/gcc/gcc/testsuite/jit.dg/harness.h

## Purpose
This header is the core libgccjit test harness used across `jit.dg`. It supplies assertions, default context options, logging/reproducer support, the compile-or-compile-to-file driver, and the default `main` loop for testcase hooks.

## Important APIs/Data Structures
- Hook contract: tests provide `create_code` and, unless `TEST_COMPILING_TO_FILE`, `verify_code`.
- Assertion macros: `CHECK_NON_NULL`, `CHECK_VALUE`, `CHECK_VECTOR_VALUE`, `CHECK_DOUBLE_VALUE`, `CHECK_STRING_VALUE`, `CHECK_STRING_STARTS_WITH`, `CHECK_STRING_CONTAINS`, `CHECK`, and `CHECK_NO_ERRORS`.
- Default option setup in `set_options`, including program name, optimization level, debuginfo, GC self-checking, and no-color diagnostics.
- Support helpers: `concat_strings`, `set_up_logging`, `dump_reproducer`, `extract_progname`, and the central `test_jit` function.
- Conditional compile-time controls via macros such as `COMBINED_TEST`, `TEST_COMPILING_TO_FILE`, `TEST_ESCHEWS_SET_OPTIONS`, `TEST_ESCHEWS_TEST_JIT`, and `TEST_PROVIDES_MAIN`.

## Control Flow
- Default `main` runs five iterations, formatting a per-iteration test name and calling `test_jit`.
- `test_jit` acquires a context, sets logging/options, calls `create_code`, dumps a reproducer, and either compiles to file or compiles to an in-memory result.
- Non-file tests then call `verify_code`; file-emitting tests check for first error only.
- Resources are released in the reverse order: context, result, and logfile.

## Dependencies
- Includes C runtime headers and `jit-dejagnu.h` for test reporting.
- Depends on the libgccjit public C API.
- Used pervasively by the individual `jit.dg` testcase sources.

## Integration Points
- It is the normalization layer that makes many small testcase files possible.
- Threaded tests can redefine `pass`/`fail`/`note` through the provided macros to work around non-thread-safe dejagnu helpers.
- Reproducer and log-file conventions align with `jit.exp` expectations.

## Risks
- Because nearly every testcase includes this header, small changes have large blast radius.
- Option defaults can hide or reveal backend bugs; tests that need special behavior must opt out carefully.
- The harness assumes global mutable state like `test[]` and dejagnu totals, so it is not inherently isolated or thread-safe without special macros.

## Test/Build Signals
- Successful harness behavior means contexts compile repeatedly, logging/reproducer files are created when expected, and assertions abort immediately on mismatches.
- The five-iteration loop is a built-in stability signal, catching state leakage across repeated runs.
