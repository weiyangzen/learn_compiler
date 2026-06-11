## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-float.cpp`
Purpose: CIR codegen regression test for OpenACC `reduction` clauses on `float`, fixed-size `float[5]`, and bounded array-section forms inside a templated `acc_compute<T>()`, instantiated as `float`. It validates that Clang lowers each reduction kind to the expected `acc.reduction.recipe` with correct init and combiner regions.

Important symbols/configuration:
- `// RUN:` uses `clang_cc1` with `-fopenacc -emit-cir -fclangir` and checks emitted CIR via `FileCheck`.
- `acc_compute<T>()` declares `T someVar;` and `T someVarArr[5];` then emits many `#pragma acc parallel reduction(...)` cases.
- Tested operators for scalar and array forms: `+`, `*`, `max`, `min`, `&&`, `||`.
- Array-section coverage includes whole-array reduction (`someVarArr`), single-bound form (`someVarArr[2]`), and parsing-only smoke coverage for slice form (`someVarArr[1:1]`), though the latter has no explicit `CHECK` bodies here.

Dependencies/integration role:
- Depends on CIR/OpenACC dialect ops such as `acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`, plus CIR ops like `cir.alloca`, `cir.const`, `cir.for`, `cir.ptr_stride`, `cir.cast`, `cir.ternary`, `cir.cmp`, and float/bool casts.
- Exercises the contract between OpenACC semantic lowering and CIR recipe generation, especially identity-value selection and elementwise array combination.
- Bounded array-section recipes show integration with `!acc.data_bounds_ty`, proving bounds are threaded into init/combiner regions rather than hardcoded.

Risks and edge cases covered:
- Identity constants must match operator semantics: `0` for add/lor, `1` for mul/land, `-FLT_MAX` for max, `FLT_MAX` for min.
- Logical reductions on `float` require explicit `float_to_bool` and `bool_to_float`; this test would catch regressions that incorrectly use numeric ops.
- Array reductions must lower to loops over the correct extent, with pointer decay and `cir.ptr_stride`; off-by-one or bound-type issues are specifically exercised in the sectioned forms.
- `max`/`min` combine via `cir.cmp lt` plus `cir.ternary`; NaN behavior is not explored here, so this is structural rather than semantic IEEE validation.

Study notes:
- Recipe symbol names encode operator/type/shape, e.g. `@reduction_add__ZTSf`, `@reduction_add__ZTSA5_f`, and bounded variants like `__Bcnt1__`.
- Whole-array init sometimes uses bulk constants (`#cir.zero`, `#cir.const_array`) while sectioned array init emits an explicit bounds-driven loop.
- The final `// CHECK-NEXT: cir.func ... @_Z11acc_compute` acts as a fence to ensure all expected recipes were emitted before the function body.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-inline-ops.cpp`
Purpose: CIR codegen regression test for OpenACC reductions on a user-defined record type with overloaded operators, both as scalars and arrays/array sections. It checks that CIR prefers operator calls and destructor handling over primitive arithmetic lowering.

Important symbols/configuration:
- `HasOperatorsInline` defines fields `int i`, `unsigned u`, `float f`, `double d`, `bool b`, plus destructor and overloaded `operator+=`, `*=`, `&=`, `|=`, `^=`, `&&`, `||`, `<`, and assignment.
- `acc_compute<T>()` is instantiated as `HasOperatorsInline` and covers scalar reductions for `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`, plus array and bounded array-section variants.
- `CHECK` lines verify mangled calls such as `_ZN18HasOperatorsInlinepLERS_` (`+=`), `_ZN18HasOperatorsInlineltERS_` (`<`), `_ZN18HasOperatorsInlineaSERS_` (`operator=`), and destructor `_ZN18HasOperatorsInlineD1Ev`.

Dependencies/integration role:
- Depends on the same OpenACC/CIR recipe machinery as the float test, but adds record layout and method-call lowering via `cir.get_member` and `cir.call`.
- Integrates OpenACC reduction identities with per-field initialization of aggregates: scalar recipes initialize each field directly, and array recipes initialize each element’s fields either by loop or repeated pointer-stride stores.
- Validates that recipe `destroy` regions are emitted for non-trivial types, including reverse-order destruction for arrays and bounds-aware reverse destruction for array sections.

Risks and edge cases covered:
- Correct reduction for records is operator-driven, not fieldwise combine logic; regressions would show up as missing method calls or invalid primitive ops.
- `max`/`min` for records rely on `operator<` plus assignment into `lhs`; this test checks that the chosen operand is assigned back rather than merely yielded.
- Logical reductions are unusual: `operator&&`/`operator||` return a record pointer/result, then the result is copied back with `operator=`. This catches lowering bugs where short-circuit-like record operators are mishandled.
- Bitwise `&` identities for floating members use all-ones FP bit patterns (`#cir.fp<0xFF...>`), which is ABI-sensitive and easy to regress if constant materialization changes.
- Array-section destroy regions count backward from `upperbound - 1` to `lowerbound`; this is important for C++ object lifetime correctness.

Study notes:
- Recipe names distinguish scalar, whole-array, and bounded-array forms exactly as in the float test, but with the record type spelling `ZTS18HasOperatorsInline`.
- Whole-array init for records alternates between loop-based initialization and explicit unrolled element setup, depending on operator case; this test is therefore also documenting current CIR canonicalization choices.
- The trailing unchecked `someVarArr[1:1]` pragmas are parser/lowering smoke coverage only in this file; the explicit FileCheck focus is on emitted recipe structure for scalar, full-array, and bounded single-count section forms.
