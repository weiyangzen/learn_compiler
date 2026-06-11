## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-float.cpp`

Purpose: CIR codegen test for OpenACC `parallel loop reduction(...)` on `float`, `float[5]`, and bounded array-section forms. It verifies that Clang lowers combined reductions into `acc.reduction.recipe` regions with the right identity initialization, combiner logic, and bound-aware loops.

Important symbols/configuration:
- `// RUN:` drives `clang_cc1` with `-fopenacc -emit-cir -fclangir`, then checks emitted CIR with `FileCheck`.
- `template<typename T> void acc_combined()` is instantiated via `uses()` as `acc_combined<float>()`.
- Coverage includes scalar `someVar`, whole-array `someVarArr`, element-count form `someVarArr[2]`, and compile-only smoke cases for slice syntax `someVarArr[1:1]`.
- Checked recipe names encode type/shape, e.g. `@reduction_add__ZTSf`, `@reduction_add__ZTSA5_f`, and bounded variants with `__Bcnt1__`.

Dependencies:
- OpenACC frontend semantics for `reduction`.
- CIR/ACC dialect ops such as `acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `cir.for`, `cir.ptr_stride`, `cir.ternary`, and scalar/array constants.
- `FileCheck` string matching; this file is tightly coupled to exact CIR spelling.

Integration role:
- Acts as a regression test for lowering built-in floating-point reductions in CIR.
- Demonstrates three lowering modes:
  - Scalar reductions: direct load/op/store.
  - Full-array reductions: generated elementwise loops over fixed extent `5`.
  - Bounded array-section reductions: loops parameterized by `!acc.data_bounds_ty`.

Risks:
- Highly brittle to CIR formatting/naming changes, especially exact recipe names, member op ordering, and constants like `3.4E+38`.
- Logical reductions on `float` depend on explicit `float_to_bool` and `bool_to_float` casts; any semantic change there will break expectations.
- `max`/`min` use hardcoded extreme constants rather than named abstractions, so target/type formatting differences could churn this test.
- The trailing `[1:1]` cases are not semantically checked; they only confirm the compiler still emits the function.

Study notes:
- Identity elements are operator-specific: `0` for `+`/`||`, `1` for `*`/`&&`, `-FLT_MAX` for `max`, `FLT_MAX` for `min`.
- Whole-array initialization uses either `#cir.zero` or explicit `#cir.const_array` identities, while scalar reductions use single-value stores.
- `max`/`min` combiners are modeled as `cir.cmp lt` plus `cir.ternary`, not dedicated max/min ops.
- Bounded recipes introduce an extra `!acc.data_bounds_ty` argument and wrap init/combiner work in `cir.scope`, which is the key lowering difference from whole-array recipes.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-inline-ops.cpp`

Purpose: CIR codegen test for OpenACC combined reductions on a user-defined record type with overloaded operators. It checks that CIR uses operator calls, memberwise identity initialization, and destructor cleanup for both scalars and arrays.

Important symbols/configuration:
- `HasOperatorsInline` declares fields `i`, `u`, `f`, `d`, `b`, plus destructor, assignment, comparison, arithmetic/bitwise/logical compound operators, and logical operator overloads.
- `acc_combined<T>()` is instantiated as `acc_combined<HasOperatorsInline>()` by `uses()`.
- Scalar checks cover `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`.
- Array checks cover whole arrays and bounded array sections `someVarArr[2]`; trailing `[1:1]` cases are compile-only smoke coverage.
- Expected calls are matched by mangled names such as destructor `@_ZN18HasOperatorsInlineD1Ev`, `operator+=`, `operator<`, and `operator=`.

Dependencies:
- Same OpenACC/CIR/FileCheck infrastructure as the float test.
- Correct C++ operator resolution/mangling in CIR emission.
- Record layout knowledge in checks: identities are stored by `cir.get_member` into specific fields.

Integration role:
- Validates CIR lowering for non-primitive reductions where the combiner is not a built-in arithmetic op.
- Ensures reduction recipes can model:
  - scalar record init + combiner + destroy,
  - elementwise array-record reduction,
  - bounded array-section init/combiner/destroy with explicit bound loops.

Risks:
- Very brittle to ABI/layout changes: checks depend on exact mangled names and `cir.get_member` indices.
- Destructor coverage is important; missing destroy regions would leak semantic cleanup, but this file only checks emitted calls, not runtime behavior.
- Array init style varies: some recipes use loops with temporary iterators, others appear fully unrolled by element. Optimizer/codegen changes could force large test churn.
- `&&`/`||` on the record rely on overloaded operators followed by assignment back into the lhs object; that sequence is easy to regress.
- `[1:1]` section cases again have no detailed `CHECK`, so they only guard compilation.

Study notes:
- Identity values are derived memberwise from field types, not from a default constructor:
  - `+`/`|`/`^`: zeros,
  - `*`/`&&`: ones/`true`,
  - `&`: all-ones patterns,
  - `max`/`min`: per-field extrema.
- `max`/`min` combiner logic is `operator<` + `cir.ternary` + `operator=`, which mirrors source-level “pick one object, then assign”.
- Scalar recipes include explicit `destroy` regions; array recipes destroy each element, and bounded array-section destroy regions iterate from upper bound down to lower bound.
- This file is a good reference for how CIR reduction recipes encode C++ object lifecycle in OpenACC lowering, not just arithmetic combination.
