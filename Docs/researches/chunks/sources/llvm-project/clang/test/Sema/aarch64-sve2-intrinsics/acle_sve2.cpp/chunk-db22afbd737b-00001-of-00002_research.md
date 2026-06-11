## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp`

This is a Clang Sema regression test for AArch64 SVE2 ACLE intrinsics. The visible chunk verifies that many SVE2-only intrinsic declarations are rejected when compiling with only `+sve`, not `+sve2`.

**Purpose:**  
The test ensures Clang emits target-feature diagnostics for SVE2 intrinsics exposed through `<arm_sve.h>`. It checks both explicit intrinsic names, such as `svqadd_s8_z`, and overloaded forms, such as `svqadd_z`, under `SVE_OVERLOADED_FORMS`.

**Important configuration and symbols:**

- `// REQUIRES: aarch64-registered-target` restricts execution to builds with the AArch64 backend registered.
- Two `RUN:` lines invoke `%clang_cc1` with:
  - `-triple aarch64-none-linux-gnu`
  - `-target-feature +sve`
  - `-verify`
  - `-emit-llvm`
- The second run defines `SVE_OVERLOADED_FORMS` and uses `-verify=overload`.
- `SVE_ACLE_FUNC` abstracts intrinsic spelling:
  - Non-overloaded mode concatenates all name fragments.
  - Overloaded mode drops type fragments and keeps only the overloaded intrinsic name shape.
- Global scalar variables and pointer variables provide operands for scalar, lane, gather, scatter, and pointer-based intrinsic forms.
- `test(...)` contains the diagnostic matrix. It accepts `svbool_t pg` plus const pointers for signed, unsigned, and floating element types.

**Dependencies:**  
The file depends directly on Clang’s test harness, FileCheck-style `-verify` comments, the AArch64 target, and `<arm_sve.h>`. The visible code exercises SVE ACLE vector types and helpers including `svundef_*`, `svundef2_*`, predicate type `svbool_t`, and scalar typedefs like `int8_t`, `uint64_t`, and `float64_t`.

**Integration role:**  
This is a semantic frontend test, not a runtime test. It validates Clang’s builtin availability checking and diagnostic spelling for SVE2 ACLE intrinsics when the target lacks SVE2. It covers many operation families across signed and unsigned element widths, including saturating arithmetic, halving arithmetic, widening/narrowing operations, table lookup, bit-select variants, polynomial multiply, histogram/match intrinsics, while-read/write predicates, and non-temporal gather/scatter forms.

**Risks and maintenance notes:**

- The test is highly generated-looking and brittle to diagnostic wording changes, especially the exact feature strings like `sve,sve2` and `(sve,(sve2|sme))|sme`.
- Overloaded and non-overloaded expectations must stay paired; adding or renaming an intrinsic requires updating both `expected-error` and `overload-error`.
- Because the chunk compiles with `+sve` only, any intrinsic that becomes valid under plain SVE would invalidate the expected errors.
- The file is very large; localized edits should preserve the repetitive pattern and avoid manual drift between type variants.
- The provided chunk ends mid-test, so later coverage, closing braces, and any additional declarations are not visible here.

**Study notes:**  
Read each call as a feature-gating assertion: the call shape confirms the intrinsic is declared enough for semantic checking, while the adjacent `expected-error` asserts it is unavailable without SVE2 or SME. The `SVE_ACLE_FUNC` macro is central because the same source validates both explicitly typed ACLE names and overloaded ACLE names using separate verifier prefixes.
