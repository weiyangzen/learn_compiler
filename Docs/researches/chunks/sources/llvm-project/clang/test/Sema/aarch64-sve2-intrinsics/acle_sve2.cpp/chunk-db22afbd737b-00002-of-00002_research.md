## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp`

This chunk is a Clang Sema test body for AArch64 SVE2 ACLE intrinsic availability diagnostics. It repeatedly calls SVE/SVE2 intrinsic wrappers through `SVE_ACLE_FUNC(...)` and pairs each call with `expected-error` plus `overload-error` comments, verifying that Clang rejects these intrinsics when the required target features are unavailable.

Important visible symbols and patterns:

- `SVE_ACLE_FUNC(name, type_suffix, pred_suffix, extra_suffix)` builds intrinsic names for both explicitly typed and overloaded ACLE forms.
- Test operands are synthetic values such as `pg`, `u32`, `u64`, `i64`, `svundef_u32()`, `svundef_u64()`, `svundef_f32()`, pointer aliases like `const_u16_ptr`, `u64_ptr`, `f64_ptr`.
- Diagnostics mostly require `(sve,(sve2|sme))|sme`; some gather/scatter and histogram forms require exactly `sve,sve2`.
- The visible coverage spans unsigned integer `u32`/`u64`, floating `f16`/`f32`/`f64`, predicate forms `_z`, `_m`, `_x`, scalar `_n_` variants, widening/narrowing operations, pairwise operations, table lookup, gather loads, scatter stores, and conversion intrinsics.

Dependencies and integration role:

- Depends on Clang’s test harness support for `expected-error` and the custom `overload-error` check prefix from the unseen file header.
- Depends on ACLE intrinsic declarations/macros and SVE vector helper values defined earlier in the file or included headers.
- Integrates with LLVM/Clang regression testing for semantic feature gating, especially overloaded intrinsic resolution and diagnostic wording for AArch64 SVE2/SME-related builtins.

Risks and maintenance notes:

- Diagnostic strings are exact and regex-like; changes to feature spelling, intrinsic naming, or overload diagnostics can break this test even if compiler behavior remains correct.
- The file is highly repetitive, so copy/paste mistakes are plausible. One visible example is comments for `svcvtnt_f16,_f32,_x` and `svcvtnt_f32,_f64,_x` expecting the `_m` diagnostic name, which may be intentional overload behavior but is worth checking against generated intrinsic signatures.
- Gather/scatter overload names vary subtly across `_base`, `_offset`, `_index`, signed/unsigned offset vectors, and element suffixes; these are high-risk areas for mismatched expected names.
- Because this is only the latter chunk, setup details such as RUN lines, macro definitions, typedefs, and enclosing target attributes are not visible and should not be assumed from this excerpt alone.

Study notes:

- Read each block as a matrix over element type and intrinsic family, not as hand-written application logic.
- The central behavior under test is “intrinsic is declared/known, but unavailable without required target features.”
- `_z`, `_m`, and `_x` forms exercise predication variants; `_n_` forms exercise scalar immediate/vector-scalar overloads.
- Non-temporal gather/load and scatter/store intrinsics are separated from arithmetic/logical intrinsics by stricter `sve,sve2` expectations in this chunk.
