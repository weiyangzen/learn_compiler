## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-default-ops.cpp`

Purpose: CIR/FileCheck regression test for OpenACC `reduction` lowering on aggregate types and arrays. It exercises default reduction operators over a templated record type (`DefaultOperators`), a reduced record without floating fields (`DefaultOperatorsNoFloats`), whole arrays of those records, and bounded array sections such as `someVarArr[2]` / `someVarArr[1:1]`.

Important symbols/configuration:
- `// RUN:` drives `clang_cc1` with `-fopenacc -emit-cir -fclangir`, then validates emitted CIR with `FileCheck`.
- `DefaultOperators` mixes `int`, `unsigned`, `float`, `double`, `bool`; `DefaultOperatorsNoFloats` keeps only integer/boolean members for bitwise reductions.
- `template<typename T> void acc_compute()` is the main generator of test cases; `uses()` instantiates it with `DefaultOperators`, so only that specialization is required to appear in CIR.
- Expected recipes are named by operator and mangled type, e.g. `@reduction_add__ZTS16DefaultOperators`, array variants `@...__ZTSA5_16DefaultOperators`, and bounded-section variants `@...__Bcnt1__ZTSA5_...`.
- For whole-object reductions the checks verify both `init` and `combiner` regions:
  - `+`, `*` use zero/one identities.
  - `max`, `min` use per-field extreme constants.
  - `&`, `|`, `^` use all-ones or zero identities on integer/bool-only records.
  - `&&`, `||` use logical identities and explicit short-circuit-like `cir.ternary` lowering.
- Array reductions are expected to lower as `cir.for` loops over 5 elements, using `array_to_ptrdecay` plus `cir.ptr_stride`.
- Section reductions (`[2]`, later `[1:1]`) additionally pass `!acc.data_bounds_ty`, extract bounds via `acc.get_lowerbound` / `acc.get_upperbound`, cast bounds through `builtin.unrealized_conversion_cast`, and loop only over the selected region.

Dependencies and integration role:
- Depends on CIR/OpenACC dialect ops being emitted with stable names and shapes: `acc.reduction.recipe`, `acc.yield`, `acc.get_lowerbound`, `cir.alloca`, `cir.get_member`, `cir.add/mul/and/or/xor`, `cir.cmp`, `cir.ternary`, `cir.cast`, `cir.for`.
- Integrates compiler front-end semantics with CIR lowering: this is not runtime behavior, but a structural contract for codegen of reduction recipes over composite types and subarray bounds.

Risks:
- Highly brittle by design: changes to mangling, recipe naming, loop canonicalization, cast strategy, `cir.ternary` form, or constant formatting will break checks even if semantics stay correct.
- Bool handling is especially sensitive: arithmetic/bitwise reductions convert through `bool_to_int` / `int_to_bool`, while logical reductions use truthiness casts; any normalization change could invalidate many lines.
- Record-layout assumptions are embedded in repeated member indices `[0]..[4]`; field reordering or CIR member-access formatting changes would cascade.
- The `[1:1]` pragmas are present without nearby `CHECK` lines in the visible snippet, so they appear to ensure recipe emission continues through later cases rather than pinning detailed structure here.

Study notes:
- This file is useful as a matrix of “identity + combiner” expectations by operator category on aggregates.
- The bounded-section recipes show the extra ABI-ish argument shape for OpenACC data bounds.
- Compare whole-array vs bounded-array checks to see where CIR switches from fixed trip count (`5`) to runtime-derived lower/upper bounds.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-float.c`

Purpose: Narrower CIR/FileCheck regression test for OpenACC reductions on scalar `float` and `float[5]`. It validates the primitive-type lowering path separately from aggregate-member expansion.

Important symbols/configuration:
- `// RUN:` uses the same `clang_cc1` CIR/OpenACC pipeline as the C++ test.
- `void acc_compute()` declares `float someVar; float someVarArr[5];` and applies `reduction` clauses for `+`, `*`, `max`, `min`, `&&`, `||`, plus array and bounded-array-section forms.
- Scalar recipe names use `ZTSf`; array names use `ZTSA5_f`; bounded-section variants add `Bcnt1`.
- Scalar `init` regions verify the correct float identities:
  - `+` -> `0.0`
  - `*` and `&&` -> `1.0`
  - `max` -> large negative float
  - `min` -> large positive float
  - `||` -> `0.0`
- Scalar combiners validate:
  - arithmetic via direct `cir.add` / `cir.mul`
  - `max` / `min` via `cir.cmp lt` plus `cir.ternary`
  - logical reductions via `float_to_bool`, `cir.ternary`, then boolean back-conversion through `bool_to_int` and `int_to_float`
- Whole-array reductions lower as counted `cir.for` loops over 5 elements using decay + stride.
- Bounded array-section reductions accept `!acc.data_bounds_ty` and initialize/combine only within runtime bounds from `acc.get_lowerbound` / `acc.get_upperbound`.

Dependencies and integration role:
- Depends on the same CIR/OpenACC ops as the C++ test, but without record-member logic.
- Serves as a baseline for primitive floating-point lowering, likely complementary to the aggregate test: if this fails, the issue is probably in scalar/array recipe generation rather than record expansion.

Risks:
- Float extreme constants are printed textually (`3.4...E+38`), so formatting or precision policy changes can cause noisy failures.
- Logical reductions encode float truthiness through integer intermediates, which is semantically important and easy to regress if cast lowering is simplified.
- Array and bounded-array checks assume a canonical loop shape and bound-cast sequence; any optimizer/canonicalizer change in CIR emission may require broad test updates.
- As in the C++ file, `[1:1]` cases are present with no detailed visible `CHECK`s, suggesting coverage for later emitted output ordering more than exact local structure.

Study notes:
- This file is the simplest reference for how each OpenACC default reduction operator maps to CIR for floating types.
- The scalar vs array pairs make it easy to isolate what extra machinery array reductions add: decay, stride, loop induction, and optional runtime bounds.
- Logical reductions here are a good reference for truthiness lowering on non-boolean numeric types.
