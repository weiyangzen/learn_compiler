## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-private-clause.cpp`

Purpose: regression test for Clang CIR OpenACC lowering of `private(...)` on combined `parallel loop` and `serial loop` constructs, across scalars, class types, full arrays, and bounded array sections.

- Configuration: `RUN` invokes `clang_cc1` with `-fopenacc -emit-cir -fclangir` and validates stdout with `FileCheck`. This is a CIR codegen test, not a runtime test.
- Important symbols:
  - Marker types: `NoCopyConstruct`, `CopyConstruct`, `NonDefaultCtor`, `HasDtor` encode construction/destruction edge cases.
  - `acc_combined()` declares one instance and one 5-element array for each category, then applies many `#pragma acc ... private(...)` forms.
  - Expected recipes include `acc.private.recipe @privatization__...` and bounded forms like `@privatization__Bcnt1__...`.
- Dependencies visible in checks:
  - CIR ops: `cir.alloca`, `cir.call`, `cir.scope`, `cir.for`, `cir.cast array_to_ptrdecay`, `cir.ptr_stride`, `cir.inc`, `cir.dec`.
  - OpenACC/CIR ops: `acc.private`, `acc.private.recipe`, `acc.loop`, `acc.parallel`, `acc.serial`, `acc.bounds`, `acc.get_lowerbound`, `acc.get_upperbound`.
  - ABI-sensitive constructor/destructor symbol names: `_ZN14NonDefaultCtorC1Ev`, `_ZN7HasDtorD1Ev`.
- Integration role:
  - Verifies recipe synthesis for trivial/private storage, constructor-based init, destructor-based teardown, and per-element init/destroy for bounded array sections.
  - Verifies clause attachment onto combined regions, including multiple private variables in one directive.
- Risks / brittleness:
  - Checks are tightly coupled to exact CIR op ordering, recipe naming, and mangled symbol names.
  - Array-section coverage is specific to one bound count (`Bcnt1`) and fixed extent `5`; behavior outside these shapes is not covered here.
  - Semantics are validated structurally only; there is no execution check.
- Study notes:
  - Scalars and trivially handled records only require `cir.alloca`.
  - `NonDefaultCtor` adds explicit constructor calls; arrays of it generate a loop over `acc.data_bounds_ty`.
  - `HasDtor` adds a `destroy` region; arrays destroy in reverse order via decrementing loop.
  - Both `arr[1]` and `arr[1:1]` forms are exercised, showing how `acc.bounds` is materialized for implicit extent vs explicit extent.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-default-ops.cpp`

Purpose: regression test for synthesized OpenACC reduction recipes in CIR when reducing aggregate record types and arrays using default operators, including bounded array sections.

- Configuration: `RUN` emits CIR to `%t.cir` and checks it with `FileCheck`. Same `clang_cc1 -fopenacc -emit-cir -fclangir` pipeline as the private-clause test.
- Important symbols:
  - `DefaultOperators { int, unsigned, float, double, bool }` exercises arithmetic, min/max, and logical reductions on mixed fields.
  - `DefaultOperatorsNoFloats { int, unsigned, bool }` exercises bitwise reductions on types where those operators make sense.
  - `template<typename T> void acc_combined()` emits many `#pragma acc parallel loop reduction(...)` variants over `someVar`, `someVarArr`, and array sections.
  - `uses()` instantiates `acc_combined<DefaultOperators>()`.
- Dependencies visible in checks:
  - OpenACC/CIR reduction constructs: `acc.reduction.recipe`, `reduction_operator <add|mul|max|min|iand|ior|xor|land|lor>`.
  - CIR aggregate/field ops: `cir.const #cir.zero`, `#cir.const_record`, `#cir.const_array`, `cir.get_member`, `cir.load`, `cir.store`.
  - Control-flow for array combiners and bounded slices: `cir.for`, `acc.get_lowerbound`, `acc.get_upperbound`, `cir.ptr_stride`.
  - Conversion ops for bool/logical handling: `bool_to_int`, `int_to_bool`, `float_to_bool`, `bool_to_float`.
- Integration role:
  - Verifies default initializer selection per operator:
    - `+` => zero
    - `*` and `&&` => ones / `true`
    - `max` => least values
    - `min` => greatest values
    - `&` => all-ones / `true`
    - `|`, `^`, `||` => zero / `false`
  - Verifies field-wise combiner synthesis for records and element-wise loops for arrays and bounded array sections (`[2]`, later `[1:1]` compile-only coverage).
- Risks / brittleness:
  - Extremely order-sensitive `FileCheck` expectations make this test fragile against harmless CIR canonicalization changes.
  - Bool reductions rely on explicit cast patterns; any lowering change in boolean normalization will break checks.
  - Floating-point extrema are hard-coded in expected constants, so representation changes could invalidate the test.
  - The final `[1:1]` reduction directives appear to be compile-acceptance coverage only; no explicit recipe checks are attached in the visible snippet.
- Study notes:
  - Record reductions are expanded field-by-field rather than via memcpy-like aggregate ops.
  - Array reductions first decay arrays to element pointers, then stride through elements in a `cir.for`.
  - Bounded-section reductions reuse `acc.data_bounds_ty` and only initialize/combine the selected slice.
  - Logical `&&`/`||` are lowered with `cir.ternary`, preserving short-circuit-style value selection even in recipe combiner form.
