# Chunk Research: chunk_c3cc2e581966_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/special_functions/13_ellint_3/check_value.cc`
Line range: 1-5983

## Scope

This chunk is the opening and bulk of a generated libstdc++ special-functions conformance test for `std::ellint_3`, the incomplete elliptic integral of the third kind. It contains DejaGnu directives, includes, optional debug `VERIFY` behavior, and almost all static test vectors for the file. The executable test harness and `main` are outside this line range.

## APIs and Data Defined

- DejaGnu metadata at lines 1-2 declares this as a C++11 run test and enables special math functions with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- Includes:
  - `<limits>` and `<cmath>` provide numeric epsilon, `std::abs`, and eventually `std::ellint_3`.
  - `<testsuite_hooks.h>` supplies the normal libstdc++ `VERIFY` macro when `__TEST_DEBUG` is not defined.
  - `<iostream>` and a local debug `VERIFY(A)` macro are used only under `__TEST_DEBUG`.
  - `<specfun_testcase.h>` supplies `testcase_ellint_3<T>`, whose visible layout elsewhere in the testsuite is `{ f0, k, nu, phi, f }`.
- Static data:
  - `data001` through `data185` are complete `const testcase_ellint_3<double>[10]` arrays.
  - `toler001` through `toler185` are complete `const double` tolerances, all set to `2.5000000000000020e-13`.
  - `data186` starts at line 5966 for `k=0.90000000000000013, nu=0.5`, but the chunk ends on line 5983 in the middle of its eighth initializer. Its closing entries, closing brace, and `toler186` are in the next chunk.

Each testcase entry stores the expected result `f0`, the modulus `k`, the characteristic `nu`, the amplitude `phi`, and an unused final field currently initialized to `0.0`. The ten amplitudes per complete dataset are the regular grid from `0` through `pi/2` in 10-degree steps: `0`, `0.17453292519943295`, ..., `1.5707963267948966`.

## Control Flow

There is no executable loop or function body in this chunk except preprocessor selection for debug versus normal verification. Runtime control flow is implied by the data contract: later code will call a templated `test` helper over each `dataNNN` array and compare `std::ellint_3(k, nu, phi)` against `f0`.

The chunk-level control shape is therefore:

1. Compile under the libstdc++ testsuite with C++11 and the special-functions opt-in macro.
2. Select either the normal testsuite `VERIFY` or the debug-printing `VERIFY`.
3. Define ordered oracle tables grouped by `(k, nu)`.
4. Defer all iteration, comparison, and failure reporting to later lines.

## State and Dataset Coverage

The data grid visible in this chunk covers:

- Complete `k` groups for `k=-0.9, -0.8, -0.7, -0.6, -0.5, -0.4, -0.3, -0.2, -0.1, 0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8`, each with `nu=0.0` through `0.9`.
- Partial `k=0.9` coverage:
  - Complete `nu=0.0` through `0.4` as `data181` through `data185`.
  - Partial `nu=0.5` as `data186`, cut by the chunk boundary.

The comments before each dataset record generation statistics against Boost/GSL-derived reference values: maximum absolute error, maximum relative error, mean difference, variance, and standard deviation. The complete datasets in this range report very small reference differences, usually around double precision roundoff, while the common acceptance tolerance is much looser at `2.5e-13`.

No mutable global state is defined. All test vectors and tolerances are internal-linkage-by-const global data in this translation unit.

## Dependencies

- Depends on the libstdc++ testsuite harness for `VERIFY` and DejaGnu execution.
- Depends on `specfun_testcase.h` for the `testcase_ellint_3<double>` record type and field ordering.
- Depends on the C++ standard library implementation under test for `std::ellint_3`.
- The comments state that values are compared against GNU Scientific Library generated values and include Boost comparison statistics, but this file does not call GSL or Boost at runtime.

## Risks and Edge Cases

- The chunk boundary splits `data186`; any chunk merger must join this with the next chunk before treating the file as syntactically complete.
- The `VERIFY` macro used under `__TEST_DEBUG` refers to `max_abs_frac`, so it is only valid inside the later test helper's scope. Using it elsewhere would fail to compile in debug mode.
- The final field in each testcase is always `0.0` in this chunk. It is part of the shared testcase struct but appears unused by the later comparison pattern, so automated transformations should preserve it rather than infer it is dead.
- The tolerance is intentionally many orders of magnitude larger than the recorded reference error. This makes the test robust to implementation variation but can hide smaller numerical regressions.
- The table includes singularity-adjacent behavior at `phi=pi/2`, high `nu`, and large `|k|`; those rows tend to have the largest expected values and should be preserved exactly.

## Unresolved Cross-Chunk References

- The completion of `data186`, its `toler186`, additional datasets `data187` onward, the templated `test` function, and `main` are outside this chunk.
- The exact invocation order of `test(dataNNN, tolerNNN)` is not visible here, though the naming strongly implies one call per dataset in numeric order.
- Whether the unused final testcase field is read anywhere cannot be fully proven from this chunk alone; visible later context is needed for the helper body and all call sites.
