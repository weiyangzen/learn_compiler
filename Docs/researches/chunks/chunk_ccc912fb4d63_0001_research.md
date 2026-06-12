# Chunk Research: chunk_ccc912fb4d63_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_value.cc`  
Line range: 1-4971

## Scope And Role

This chunk is the opening 4,971 lines of a libstdc++ TR1 special-functions testsuite source for `std::tr1::hyperg`, the Gauss hypergeometric function. The file is generated-style numeric conformance data: it records expected double-precision values produced from GNU Scientific Library comparisons and later feeds those tables into a common verification harness.

The visible range contains the DejaGnu test directives, includes, optional debug `VERIFY` definition, and almost all of the first 99 `testcase_hyperg<double>` data arrays. Complete fixtures in this chunk are `data001` through `data098`, each with 19 samples and a matching `tolerNNN` constant. The chunk ends inside the initializer for `data099`, so `data099`, its tolerance, the `test` template, and `main` are cross-chunk material.

## APIs

The chunk does not define ordinary callable APIs in the production-library sense. It contributes file-scope test data and configuration consumed by code later in the same source file:

- DejaGnu directives at lines 1-3:
  - `dg-do run { target c++11 }` makes this a runtime test requiring C++11.
  - `dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__ -ffp-contract=off"` enables C++ special math declarations and disables floating-point contraction for reproducibility.
  - `dg-additional-options "-ffloat-store" { target { m68*-*-* || ia32 } }` adds extra precision-control behavior on targets susceptible to excess FP precision.
- Includes at lines 25-39:
  - `<limits>` and `<tr1/cmath>` for numeric limits and `std::tr1::hyperg`.
  - `<iostream>` only under `__TEST_DEBUG`, where this chunk defines a local diagnostic `VERIFY(A)` macro.
  - `<testsuite_hooks.h>` otherwise, which supplies the normal libstdc++ testsuite `VERIFY`.
  - `<specfun_testcase.h>`, which defines `testcase_hyperg<T>` with fields `f0`, `a`, `b`, `c`, `x`, and `f`.
- Data arrays:
  - `data001` through `data098` are complete `const testcase_hyperg<double>[19]` arrays.
  - `data099` begins at line 4948 and is incomplete at line 4971.
  - Each initializer entry is ordered as `{ f0, a, b, c, x, f }`, where `f0` is the reference result, `a`, `b`, `c`, and `x` are the hypergeometric inputs, and the final `f` field is always `0.0` in this chunk.
- Tolerances:
  - `toler001` through `toler098` are all `2.5000000000000020e-13`.
  - No tolerance for `data099` is visible before the chunk boundary.

## Data Coverage

The completed fixtures cover a structured grid of parameters over 19 `x` samples from approximately `-0.9` through `0.9` in steps of `0.1`. The visible grid is ordered lexicographically by `a`, then `b`, then `c`:

- `a = 0.0`: complete combinations for `b` in `{0.0, 0.5, 1.0, 2.0, 5.0, 10.0, 20.0}` and `c` in `{2.0, 4.0, 6.0, 8.0, 10.0}` (`data001`-`data035`).
- `a = 0.5`: the same `b` and `c` grid (`data036`-`data070`).
- `a = 1.0`: complete combinations for `b` in `{0.0, 0.5, 1.0, 2.0, 5.0}` and `c` in `{2.0, 4.0, 6.0, 8.0, 10.0}` (`data071`-`data095`), plus `b = 10.0` for `c = 2.0, 4.0, 6.0` (`data096`-`data098`).
- The chunk starts `data099` for `a = 1.0`, `b = 10.0`, `c = 8.0`; only entries through `x = 0.1` are visible in this range.

Many early arrays with `a == 0.0` or `b == 0.0` have constant expected value `1.0`, reflecting the terminating/trivial hypergeometric cases. Later arrays show rising values as positive `x` approaches `0.9`, especially for larger positive parameters.

## Control Flow

There is no runtime control flow in the data bodies themselves. The only control logic visible in this chunk is compile-time conditional setup:

- `__TEST_DEBUG` selects a local `VERIFY(A)` macro that prints the source line and `max_abs_frac` to `std::cout` instead of using the normal testsuite hook.
- Without `__TEST_DEBUG`, `<testsuite_hooks.h>` supplies the assertion behavior.
- The DejaGnu directives influence how the test driver compiles and runs the file but are comments from the C++ compiler's perspective.

The actual runtime loop that calls `std::tr1::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`, compares against `data[i].f0`, tracks maximum absolute and fractional error, and applies `VERIFY(max_abs_frac < toler)` is outside this chunk.

## State

State in this range is immutable file-scope test state:

- `const testcase_hyperg<double>` arrays hold reference values and parameters.
- `const double tolerNNN` values hold the maximum allowed fractional error for completed arrays.
- The debug `VERIFY` macro, when enabled, assumes a variable named `max_abs_frac` exists in the scope where the macro is invoked; that variable is not declared in this chunk but is part of the later test helper.

There are no mutable globals, no local variables in executable code, no allocation, no I/O except the debug macro body, and no side effects from the data declarations themselves.

## Dependencies

The chunk depends on several external testsuite and library pieces:

- `std::tr1::hyperg` is declared by `<tr1/cmath>` only when special math declarations are requested through `__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- `testcase_hyperg<T>` comes from `sources/gcc/libstdc++-v3/testsuite/util/specfun_testcase.h`; its field order is essential because all fixture rows use aggregate initialization.
- Normal assertion behavior comes from libstdc++'s `<testsuite_hooks.h>`.
- The generated reference values are documented as being compared against GSL, but GSL is not a build-time or runtime dependency of this test source.
- Later same-file code must see every `dataNNN` and `tolerNNN` symbol when it issues `test(dataNNN, tolerNNN)` calls.

## Risks And Edge Cases

- The fixture rows rely on aggregate field order. Any change to `testcase_hyperg` layout would silently reinterpret constants.
- `-ffp-contract=off` and target-specific `-ffloat-store` are part of the numeric reproducibility contract. Removing them may change last-bit behavior and cause fragile tolerance failures on some targets.
- All completed tolerances in this chunk are tight (`2.5e-13`), so changes in `std::tr1::hyperg` algorithms, overload resolution, excess precision, or libm behavior can surface as test failures.
- The test harness later verifies maximum fractional error only when both expected and observed values exceed `10 * epsilon`; this makes zero or near-zero cases less directly constrained by the visible tolerance constants.
- Several arrays exercise rapidly growing values near `x = 0.9`; these are sensitive to overflow, cancellation, and algorithmic branch choices in the hypergeometric implementation.
- The final `f` field in each row is unused by the visible chunk and appears to be a placeholder inherited from the testcase struct shape. Readers should not mistake it for the observed function value.
- This chunk is not a syntactically complete C++ translation unit by itself because it ends inside `data099`.

## Unresolved Cross-Chunk References

- `data099` is opened in this chunk but completed after line 4971, along with its `toler099`.
- The later `test` template defines the runtime comparison semantics, including use of `std::numeric_limits`, `std::abs`, `std::tr1::hyperg`, and `VERIFY`.
- `main` later calls `test(data001, toler001)` and continues through all data arrays in the full file; only the first 98 data/tolerance pairs are complete in this range.
- Arrays beyond `data099`, including remaining combinations for larger `a`, `b`, and `c`, are outside this chunk and are needed for the full file's coverage story.
- The full file-level report should merge this chunk with later chunks before making claims about total number of fixtures, all tolerance values, or complete parameter coverage.
