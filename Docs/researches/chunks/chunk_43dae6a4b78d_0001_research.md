# Chunk Research: chunk_43dae6a4b78d_0001

Source: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/14_ellint_3/check_value.cc`
Line range: 1-5983

## Scope

This chunk is the opening and most of the generated value table section for the libstdc++ TR1 special-function runtime test `ellint_3`. It contains DejaGNU run directives, copyright/license comments, the test's includes and `VERIFY` selection, and `double` reference datasets `data001` through the visible prefix of `data186`. The file compares libstdc++'s incomplete elliptic integral of the third kind against reference values generated from GSL/Boost; this chunk supplies the bulk of those reference values but stops before the test harness and before the `data186` table is complete.

## APIs And Entry Points

- DejaGNU directives at the top request a C++11 run test and compile with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, enabling the TR1/special math declarations in `<tr1/cmath>`.
- Public library API under test, visible by intent and comments in this chunk: `std::tr1::ellint_3(k, nu, phi)`. The actual call site is after this range.
- Local test data API: `const testcase_ellint_3<double> dataNNN[10]` plus `const double tolerNNN`. `testcase_ellint_3` is supplied by `specfun_testcase.h` and has fields `f0`, `k`, `nu`, `phi`, and `f`.
- `VERIFY(A)` is conditionally defined in this chunk for `__TEST_DEBUG`; otherwise it is provided by `<testsuite_hooks.h>`. The debug macro prints the current source line and `max_abs_frac`, a variable expected to exist in the later test function's scope.
- No callable function or `main` entry point is defined in lines 1-5983; those are unresolved to later lines.

## Data Coverage

- The datasets are arranged as a parameter grid over elliptic modulus-like argument `k`, characteristic `nu`, and angle `phi`.
- Visible complete tables cover `data001` through `data185`, each with 10 records. `data186` starts at line 5966 and is only partially visible through line 5983.
- `k` values progress in groups of ten tables: `-0.9`, `-0.8`, `-0.7`, `-0.6`, `-0.5`, `-0.4`, `-0.3`, `-0.2`, `-0.1`, `0.0`, `0.1`, `0.2`, `0.3`, `0.4`, `0.5`, `0.6`, `0.7`, `0.8`, and the visible start of `0.9`.
- Within each `k` group, `nu` runs from `0.0` through `0.9` in increments of `0.1`. This chunk fully covers the `k=0.9` cases for `nu=0.0` through `0.4`, and begins `nu=0.5`.
- Each table's ten `phi` samples run from `0` to `pi/2` in 10-degree increments: `0`, `0.17453292519943295`, `0.34906585039886590`, ..., `1.5707963267948966`.
- The first field `f0` is the expected elliptic-integral value. The final field `f` is present but all visible records set it to `0.0`; later control flow uses `f0`, `k`, `nu`, and `phi`.
- Every visible tolerance constant is `2.5000000000000020e-13`. Per-table comments record generation quality statistics such as maximum absolute difference, maximum fractional difference, mean, variance, and standard deviation versus Boost.

## Control Flow

- Lines 1-2 are consumed by the GCC testsuite driver, not by C++ runtime control flow.
- Lines 24-38 establish compile-time dependencies and conditional debug behavior. If `__TEST_DEBUG` is defined, a custom `VERIFY` macro writes diagnostics to `std::cout`; otherwise the normal testsuite hook implementation is used.
- The rest of this chunk is declarative initialization of namespace-scope constants. There are no loops, branches, function calls, dynamic initialization requirements, or mutation in the visible data section.
- The intended later flow is implied by data shape: a templated test helper will iterate each array, compute `std::tr1::ellint_3(data[i].k, data[i].nu, data[i].phi)`, compare it with `data[i].f0`, and verify that the maximum relative error is below the matching `tolerNNN`.

## State And Dependencies

- Persistent state introduced in this chunk is a large set of internal-linkage-by-const namespace-scope arrays and tolerance constants. They are immutable after initialization.
- The arrays depend on `testcase_ellint_3<double>` from `specfun_testcase.h`; field order matters because all records use aggregate initialization.
- `<limits>` is included for later numeric epsilon logic, not directly used in the visible declarations.
- `<tr1/cmath>` provides the special math declarations, but the API call is after this chunk.
- `<testsuite_hooks.h>` supplies the normal `VERIFY` macro and test harness integration outside debug mode.
- In debug mode, `<iostream>` is required, and the custom `VERIFY` macro assumes a local `max_abs_frac` identifier at the call site.
- External reference provenance is documented as GNU Scientific Library generated data with Boost comparison statistics, but there is no runtime dependency on GSL or Boost in this file.

## Risks And Edge Cases

- The chunk boundary splits `data186`: line 5983 contains one row's first line, while the row's `phi`/trailing field, table close, and `toler186` occur after this range. Any per-chunk consumer must not treat `data186` as complete from this report alone.
- Aggregate initialization is order-sensitive. A change to `testcase_ellint_3` field order or record layout would silently reinterpret all numeric literals.
- The test uses a relative-error check in later code, so entries with expected value near zero require special handling. The visible datasets include `phi=0` rows with `f0=0.0`; those are expected to be skipped by the later fractional-error calculation.
- The debug `VERIFY` macro references `max_abs_frac` without taking it as an argument. It only works at call sites that define that exact local variable.
- All visible tolerance constants are uniform despite differing table-specific observed errors. This is easy to maintain but can mask which parameter regions need looser or tighter tolerances.
- Large generated numeric tables are fragile under manual editing. Small transcription, formatting, or precision changes can alter the test's numerical acceptance behavior.
- Positive and negative `k` tables have many symmetric expected values for this function because the implementation likely depends on `k^2`; however, the tables still preserve signed `k` inputs and should not be deduplicated without confirming intended API coverage.

## Unresolved Cross-Chunk References

- Completion of `data186` and definitions of `toler186` through `toler190` are after line 5983.
- The templated `test` function, its use of `std::numeric_limits`, `std::abs`, `std::tr1::ellint_3`, and `VERIFY`, and the `main()` function that invokes all `dataNNN`/`tolerNNN` pairs are outside this chunk.
- The exact runtime assertion policy for zero and near-zero expected values is only inferred from the later harness and is not fully visible in this range.
- The include search path supplying `specfun_testcase.h` and `testsuite_hooks.h` is determined by the GCC testsuite build machinery outside this source file.
