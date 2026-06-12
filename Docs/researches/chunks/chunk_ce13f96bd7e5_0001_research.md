# Chunk Research: chunk_ce13f96bd7e5_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_value.cc`
Line range: 1-4971

## Scope And Purpose

This chunk is the opening portion of a libstdc++ testsuite runtime test for `__gnu_cxx::hyperg`, the Gauss hypergeometric special function. It contains DejaGnu directives, license/test metadata, includes, conditional debug support, and the first large block of generated reference data. The reference values are documented as generated against the GNU Scientific Library.

The visible data tables cover `testcase_hyperg<double>` cases over `x` values from approximately `-0.9` through `0.9` in increments of `0.1`. Each row has the shape defined by `testsuite/util/specfun_testcase.h`: expected value `f0`, parameters `a`, `b`, `c`, input `x`, and placeholder/computed field `f`.

## APIs And Declarations

- Test directives at the top request a C++11 run test, define `__STDCPP_WANT_MATH_SPEC_FUNCS__`, disable floating point contraction, add `-ffloat-store` on selected m68k/ia32 targets, and skip strict dialect modes where extensions are not available.
- Included headers in this chunk are `<limits>`, `<cmath>`, `<testsuite_hooks.h>` or `<iostream>` under `__TEST_DEBUG`, and `<specfun_testcase.h>`.
- `VERIFY(A)` is conditionally defined only when `__TEST_DEBUG` is set. In debug mode it prints the source line and `max_abs_frac`; otherwise it is expected to come from `testsuite_hooks.h`.
- The chunk defines many file-scope `const testcase_hyperg<double> dataNNN[19]` arrays and matching `const double tolerNNN` tolerance constants.
- No callable test function is defined in this chunk. The later file-level harness consumes these arrays through `test(dataNNN, tolerNNN)` calls.

## Data Coverage In This Chunk

Complete tables visible in this range:

- `data001` through `data098`, each with 19 rows and a matching `toler001` through `toler098`.
- All complete tolerances in this chunk are `2.5000000000000020e-13`.
- For all complete tables, the `x` grid is the same 19-point sweep from negative to positive values, centered at `0.0`.
- Parameter grid fully covered by complete tables:
  - `a = 0.0` with `b = 0.0, 0.5, 1.0, 2.0, 5.0, 10.0, 20.0` and `c = 2.0, 4.0, 6.0, 8.0, 10.0`.
  - `a = 0.5` with the same `b` and `c` grid.
  - `a = 1.0` with `b = 0.0, 0.5, 1.0, 2.0, 5.0` across all listed `c` values, plus `b = 10.0` for `c = 2.0, 4.0, 6.0`.

Partial table visible at the chunk boundary:

- `data099` starts at line 4948 for `a = 1.0`, `b = 10.0`, `c = 8.0`.
- Lines 4951-4971 include only the first 11 visible rows, ending mid-initializer after the expected value for the `x = 0.1...` row. The array closing brace and `toler099` are outside this chunk.

## Control Flow

There is no runtime loop or function body in this line range. The effective control flow is declarative initialization:

1. DejaGnu configures how the test is compiled and run.
2. The translation unit includes the special-function testcase POD definition and test verification support.
3. File-scope constant arrays are initialized before `main`.
4. Later chunks define the `test` template and `main`, which iterate over each array, call `__gnu_cxx::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`, compare against `data[i].f0`, track maximum absolute and fractional differences, and apply `VERIFY(max_abs_frac < toler)`.

Because this chunk has only data declarations, its behavioral role is to feed the later harness rather than to branch or mutate state itself.

## State And Data Model

- All visible state is immutable file-scope `const` data.
- Each data set is keyed by the `dataNNN` numeric suffix and paired with the same-suffix tolerance constant.
- Each `testcase_hyperg<double>` row stores:
  - `f0`: expected GSL reference value.
  - `a`, `b`, `c`: hypergeometric parameters.
  - `x`: evaluation point.
  - `f`: always initialized as `0.0` in this chunk and not visibly used here.
- For cases where `a == 0.0` or `b == 0.0`, the expected value is consistently `1.0`, matching the terminating/identity behavior of the hypergeometric series.
- For larger positive parameters and positive `x`, expected values can grow quickly, especially near `x = 0.9`; these are still represented as finite `double` constants in this chunk.

## Dependencies

- `testcase_hyperg` comes from `sources/gcc/libstdc++-v3/testsuite/util/specfun_testcase.h`.
- `VERIFY` comes from `testsuite_hooks.h` unless `__TEST_DEBUG` locally redefines it.
- The runtime function under test, `__gnu_cxx::hyperg`, is not called in this chunk but is the consumer-side dependency in the later harness.
- The generated constants depend on GNU Scientific Library reference output, according to file comments.
- The compile behavior depends on libstdc++ testsuite/DejaGnu handling of `{ dg-* }` directives and target selectors.

## Risks And Edge Cases

- The chunk ends inside `data099`; any per-file merge must join this chunk with the next one before treating the C++ initializer as complete.
- The data arrays are manually or generated-source indexed by suffix. Any insertion/deletion can desynchronize `dataNNN`, `tolerNNN`, and later `main()` calls.
- Tight uniform tolerance (`2.5e-13`) means platform floating point behavior matters. The top directives already compensate partly with `-ffp-contract=off` and target-specific `-ffloat-store`.
- Debug mode `VERIFY` references `max_abs_frac`, which is not declared in this chunk. It only makes sense inside the later `test` function body.
- These are extension tests; strict dialect modes are explicitly skipped, so moving this source into a different test category could change expectations.
- The final field in each testcase row is always `0.0`; if future harness code starts reading `data[i].f`, these tables would not provide computed results there.

## Unresolved Cross-Chunk References

- Completion of `data099` and declaration of `toler099` are outside this chunk.
- Tables `data100` through `data245` are outside this chunk.
- The `test` template and `main()` are outside this chunk; they define the actual comparison algorithm and enumerate all table/tolerance pairs.
- The chunk refers indirectly to `__gnu_cxx::hyperg`, but the include or declaration path that makes it available is not visible here beyond the special math feature macro and included headers.
