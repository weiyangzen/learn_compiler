## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-int.c`

Purpose: regression test for Clang CIR OpenACC codegen of `reduction` clauses on plain `int`, fixed-size `int[5]`, and bounded array sections. It compiles with `-fopenacc -emit-cir -fclangir` and uses `FileCheck` to lock down emitted `acc.reduction.recipe` IR.

Important symbols/configuration:
- `acc_compute()` is only a carrier for pragma coverage.
- `// RUN:` lines define the test contract: frontend-only CIR emission on `x86_64-linux-pc`, then textual IR matching.
- Scalar recipes checked: `add`, `mul`, `max`, `min`, `iand`, `ior`, `xor`, `land`, `lor`.
- Array recipes checked for whole arrays (`someVarArr`) and bounded sections (`someVarArr[2]`), including generated symbol names like `@reduction_add__ZTSA5_i` and bounded variants like `@reduction_add__Bcnt1__ZTSA5_i`.
- Expected CIR ops include `cir.alloca`, `cir.const`, `cir.load/store`, `cir.add/mul/and/or/xor`, `cir.cmp`, `cir.ternary`, `cir.cast`, `cir.for`, `cir.ptr_stride`, `acc.get_lowerbound`, `acc.get_upperbound`, and `acc.yield`.

Dependencies:
- OpenACC pragma parsing and lowering.
- CIR dialect ops plus ACC dialect support for reduction recipes and bounds metadata.
- LLVM `FileCheck` pattern matching.

Integration role:
- Verifies identity-element initialization for each reduction kind:
  `0`, `1`, `INT_MIN`, `INT_MAX`, `-1`, boolean-like `0/1`.
- Verifies scalar logical reductions lower through `int_to_bool` / `bool_to_int` plus short-circuit-like `cir.ternary`.
- Verifies whole-array reductions lower as explicit elementwise loops over extent `5`.
- Verifies bounded array-section reductions use runtime bounds via `!acc.data_bounds_ty`, with init and combiner loops scoped to lower/upper bounds.

Risks:
- Extremely brittle by design: changes to recipe naming, location printing, temporary names, loop structure, or canonicalization can break it even if semantics stay correct.
- `someVarArr[1:1]` pragmas are present without per-pragma checks; they only contribute to end-to-end recipe-generation coverage indirectly.
- Test covers only signed 32-bit integer behavior and fixed extent `5`; no coverage for other integer widths, signedness, dynamic extents, or target-specific lowering differences.

Study notes:
- This file is useful for learning the intended CIR shape of OpenACC reductions before backend lowering.
- The bounded-section cases show the ABI-relevant interface for section reductions: extra `!acc.data_bounds_ty` operands and index-to-`!u64i` conversion.
- Scalar and array cases mirror each other closely; arrays just expand combiner/init logic into explicit `cir.for` loops.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-int.cpp`

Purpose: C++ companion regression test for the same OpenACC CIR reduction lowering, exercised through `template<typename T> void acc_compute()` instantiated by `uses()` with `T = int`. It checks that templated C++ source still produces the same CIR reduction recipes.

Important symbols/configuration:
- `acc_compute<T>()` declares `T someVar; T someVarArr[5];`; `uses()` forces instantiation with `int`.
- Final `FileCheck` anchors on mangled function name `@_Z11acc_compute`.
- Scalar recipe checks are effectively identical to the C file once `T=int`.
- Array init checks are more explicit in this file: whole-array identities are often matched as `#cir.zero` or `#cir.const_array<[...]>`, rather than the looser `cir.const` patterns used in the C test.
- Bounded array-section cases again validate `!acc.data_bounds_ty` plumbing and elementwise loops.

Dependencies:
- Same CIR/OpenACC/FileCheck stack as the C test.
- C++ template instantiation and name mangling are part of what is being exercised.

Integration role:
- Confirms C++ template instantiation does not perturb OpenACC reduction recipe generation for instantiated `int`.
- Adds stronger expectations for array constant materialization:
  zero arrays, all-ones arrays, all-`INT_MIN`, all-`INT_MAX`.
- Validates the same logical reduction lowering (`land`/`lor`) in templated C++ context.

Risks:
- More coupled than the C version to exact constant-emission form; a legitimate change from `#cir.const_array` to another constant representation would require updates.
- Coverage is still only for `T=int`; this is a template test structurally, but not a multi-type test.
- Some checks include location-bearing IR text like `loc(#loc12)`, which can be especially fragile if location printing changes.

Study notes:
- Compare this file against the C test to see what behavior is language-agnostic versus template-specific.
- `uses()` is the key trigger for emission; without instantiation, the checks would not have a concrete CIR target.
- The stronger array-constant checks make this file the better reference if you want to understand the exact CIR constant forms chosen for reduction identities in C++ mode.
