## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld2.c`
- Purpose: codegen regression test for SVE ACLE `svld2` and `svld2_vnum` tuple loads, verifying Clang lowers 2-register structure loads to `@llvm.aarch64.sve.ld2.sret.*` intrinsics.
- Important symbols/configuration: `SVE_ACLE_FUNC` switches between overloaded and fully spelled ACLE names; `MODE_ATTR` becomes `__arm_streaming` under SME; `RUN` lines exercise C/C++, overloaded/non-overloaded forms, and compile-only ABI checks with `-fclang-abi-compat=latest`.
- Type coverage: signed/unsigned integer, `float16/32/64`, `mfloat8`, and `bfloat16`; each function checks the exact tuple return shape such as `svint32x2_t -> { <vscale x 4 x i32>, <vscale x 4 x i32> }`.
- Lowering details: byte-width variants use the predicate directly; wider element widths first narrow `svbool_t` with `@llvm.aarch64.sve.convert.from.svbool.*`; `vnum` variants must materialize address stepping with `getelementptr` on the scalable vector element type before the load intrinsic.
- Integration role: this file pins the ACLE-to-LLVM IR contract for tuple load builtins and SME streaming compatibility, so backend/frontend changes that alter intrinsic names, predicate widths, or address scaling should trip here.
- Risks/study notes: the test is intentionally repetitive and brittle to IR spelling changes; the main correctness points are predicate-width conversion, exact tuple arity, and `vnum` address computation by element type rather than raw byte arithmetic.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld3.c`
- Purpose: same pattern as `ld2`, but for 3-register structure loads via `svld3` and `svld3_vnum`, checking lowering to `@llvm.aarch64.sve.ld3.sret.*`.
- Important symbols/configuration: identical macro/test harness pattern as `ld2.c`, including `MODE_ATTR` for SME streaming mode and overloaded-form coverage via `SVE_ACLE_FUNC`.
- Type coverage: integer, floating, `mfloat8`, and `bfloat16` tuple returns of arity 3 such as `svfloat32x3_t` and `svbfloat16x3_t`.
- Lowering details: non-`i8` element types require `convert.from.svbool`; `vnum` variants require a typed `getelementptr` before the `ld3.sret` call; checks assert exact IR tuple size and element type.
- Integration role: protects Clang’s frontend selection of the correct `ld3` intrinsic family and ensures C/C++ ACLE spellings remain ABI-stable across SVE and SME-enabled builds.
- Risks/study notes: this is mostly a matrix test; likely failure modes are wrong predicate narrowing, wrong tuple arity in the intrinsic/result type, or incorrect `vnum` scaling after refactors in builtin lowering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld4.c`
- Purpose: verifies 4-register structure load builtins `svld4` and `svld4_vnum` lower to `@llvm.aarch64.sve.ld4.sret.*`.
- Important symbols/configuration: same `SVE_ACLE_FUNC` dual spelling support and SME-sensitive `MODE_ATTR`; `RUN` lines again cover C/C++, overloaded forms, and ABI compile checks.
- Type coverage: integer, FP, `mfloat8`, and `bfloat16` tuple types with arity 4 such as `svuint64x4_t` and `svfloat16x4_t`.
- Lowering details: exact checks enforce predicate narrowing for wider lanes, typed `getelementptr` for `vnum`, and the 4-value aggregate return from `ld4.sret`.
- Integration role: extends the tuple-load coverage across structure arities 2/3/4, so the repository has parallel tests for the family of SVE multi-vector loads rather than only a single representative case.
- Risks/study notes: very high duplication means updates can drift between arities; the interesting semantic points are still predicate conversion and typed scalable-vector addressing, not the wrapper C functions themselves.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1.c`
- Purpose: large codegen test for first-fault loads `svldff1*`, including plain contiguous loads, `vnum` addressing, and a broad set of gather forms lowered to `@llvm.aarch64.sve.ldff1.*`.
- Important symbols/configuration: `SVE_ACLE_FUNC` again toggles overloaded ACLE names; `RUN` lines cover C/C++ and overloaded forms, but unlike the `ld2/3/4` files there is no SME `MODE_ATTR` path here.
- Coverage breadth: scalar contiguous loads for integer/FP/`mfloat8`/`bfloat16`; `vnum` variants using typed `getelementptr`; gather variants for scalar-base vectors (`_u32base`, `_u64base`), signed/unsigned offsets, signed/unsigned indices, scalar byte offsets, and scalar element indices.
- Lowering details: lane-width-specific predicate narrowing is checked throughout; gather lowering distinguishes `scalar.offset`, `sxtw`, `uxtw`, and plain `index` intrinsics; scalar index forms explicitly check Clang inserts `shl` by element size (`2` for 32-bit, `3` for 64-bit) before calling the scalar-offset intrinsic.
- Integration role: this is a high-value frontend contract test because `ldff1` has many overload families and addressing modes; it ensures ACLE name resolution, type-driven intrinsic selection, and scaling semantics match the AArch64 SVE LLVM intrinsic surface.
- Risks/study notes: this file is the most failure-prone in the set because small lowering bugs can select the wrong gather intrinsic or omit scaling; when studying, group functions by addressing mode rather than reading linearly.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1sb.c`
- Purpose: verifies sign-extending first-fault byte loads `svldff1sb*`, both contiguous and gather forms, lower as byte loads followed by explicit IR sign extension.
- Important symbols/configuration: standard overloaded/non-overloaded `SVE_ACLE_FUNC` harness; no SME attribute logic here.
- Lowering pattern: every function checks `ldff1` of `i8` lanes first, then `sext` to the wider result type (`i16/i32/i64`); `vnum` variants use typed `getelementptr`; gather variants use `scalar.offset`, `sxtw`, `uxtw`, or `index` forms returning `i8`, then sign-extend.
- Type surface: destination vectors are signed or unsigned wider integer types, but the IR still uses `sext`; that reflects ACLE’s “signed byte source, widened element result” semantics rather than final signedness of the container type.
- Integration role: complements `ldff1.c` by testing the implicit widening semantics that Clang must synthesize around raw load intrinsics, especially for gather addressing modes where both address selection and element extension matter.
- Risks/study notes: easy bug class is choosing zero-extension or a wider load intrinsic instead of `i8` + `sext`; another is mixing up `_offset_*` and `_index_*` naming families because the ACLE spellings are dense.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1sh.c`
- Purpose: same role as `ldff1sb.c`, but for sign-extending halfword first-fault loads `svldff1sh*`.
- Important symbols/configuration: same macro-based overloaded-form support; autogenerated `FileCheck` assertions validate stable IR after `mem2reg`/`tailcallelim`.
- Lowering pattern: contiguous and gather loads first produce `i16` vectors from `@llvm.aarch64.sve.ldff1.*`, then `sext` widens to `i32` or `i64`; `vnum` variants use typed `getelementptr`; scalar index-from-base forms check `shl i64` by `1`, matching 16-bit element scaling.
- Addressing coverage: scalar-base gathers, signed/unsigned offset gathers, signed/unsigned index gathers, scalar byte-offset-from-base, and scalar element-index-from-base all appear for both 32-bit and 64-bit widened destinations.
- Integration role: locks down the frontend’s widening semantics for 16-bit signed sources, which is distinct from plain `ldff1` and from byte-extension tests because both load width and scaling factors differ.
- Risks/study notes: the key invariants are `i16` source loads, `sext` widening, and correct scaling-by-2 in base+index forms; this file is a good comparison point against `ldff1sb.c` to see how only source width changes while the gather family structure stays the same.
