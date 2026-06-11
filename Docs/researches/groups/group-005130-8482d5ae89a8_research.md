## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sb.c`
- Purpose: CodeGen test for SVE ACLE `svld1sb*` intrinsics, checking that signed byte loads lower to the expected LLVM IR for scalar-base, `vnum`, and gather forms.
- Important configuration: `RUN:` lines exercise C and C++, with and without `SVE_OVERLOADED_FORMS`, under `+sve`; plain assembly emission is also checked under `+sve` and `+sme`. `MODE_ATTR` becomes `__arm_streaming` only when `__ARM_FEATURE_SME` is defined.
- Important symbols: `SVE_ACLE_FUNC` abstracts overloaded vs non-overloaded ACLE names. Test functions cover `svld1sb_{s16,s32,s64,u16,u32,u64}`, `*_vnum_*`, and many `gather` variants using base vectors, scalar offsets, and vector offsets.
- Dependencies and lowering patterns: Includes `<arm_sve.h>` and checks IR against `llvm.aarch64.sve.convert.from.svbool.*`, `llvm.masked.load.*`, `llvm.vscale.i64`, and SVE gather intrinsics such as `llvm.aarch64.sve.ld1.gather.scalar.offset.*`, `...gather.sxtw.*`, and `...gather.uxtw.*`.
- Integration role: Validates Clang’s ACLE builtin selection and LLVM IR emission for signed-byte widening loads on AArch64 SVE, including mangled C++ spellings and macro-selected overloaded entry points.
- Risks: Unsigned destination forms (`u16/u32/u64`) still use `sext`, which is correct for “load signed byte and widen” but easy to misread as a bug. `vnum` addressing is byte-based via `vscale`-derived offsets, so element-count assumptions can be wrong if reading casually. Gather coverage is excluded under `__ARM_FEATURE_SME`, so SME-specific gather lowering is not exercised here.
- Study notes: This file is a good reference for how sign-extending byte loads differ only in predicate width and final widened type, and for how 32-bit offset gathers use explicit sign/zero extension intrinsics while 64-bit offset forms use the generic 64-bit gather entry points.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sh.c`
- Purpose: Verifies lowering of `svld1sh*` intrinsics, i.e. signed halfword loads widened to 32-bit or 64-bit lanes, across direct, `vnum`, gather-offset, gather-index, and base-vector forms.
- Important configuration: Same test matrix as the other files: C/C++, overloaded/non-overloaded ACLE naming, `+sve` for IR checks, plus assembly-only acceptance under `+sve` and `+sme`.
- Important symbols: `test_svld1sh_{s32,s64,u32,u64}`, `*_vnum_*`, gather-by-base, gather-by-offset, gather-by-index, and gather-by-base-plus-scalar-index/offset. `SVE_ACLE_FUNC` again hides overloaded spelling differences.
- Dependencies and lowering patterns: Checks `llvm.masked.load.nxv*i16`, then `sext` to `i32`/`i64`. Gather lowering uses `...gather.sxtw...`, `...gather.uxtw...`, generic 64-bit gather intrinsics, and index forms like `llvm.aarch64.sve.ld1.gather.*.index.*`. Scalar index forms multiply by element size via `shl i64 ..., 1`.
- Integration role: Exercises a broader ACLE surface than `ld1sb`, especially index-based addressing, making it a representative coverage file for Clang’s selection among related SVE addressing modes.
- Risks: Unsigned result variants still sign-extend because the source element is signed halfword; that semantic is subtle. Index vs offset is easy to confuse: scalar/vector `index` forms are element-scaled, while `offset` forms are byte offsets. Gather checks are entirely skipped when `__ARM_FEATURE_SME` is defined.
- Study notes: This file is useful for learning the distinction between offset and index lowering in SVE. The `shl` by 1 in scalar-index tests shows the element-size scaling that does not appear in raw offset forms.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sw.c`
- Purpose: Tests `svld1sw*` lowering, i.e. signed 32-bit loads widened to 64-bit lanes, including scalar-base, `vnum`, gather-offset, gather-index, and base-vector variants.
- Important configuration: Same Clang/FileCheck harness pattern; overloaded and non-overloaded ACLE names are both verified, with C++ mangling checks included.
- Important symbols: `test_svld1sw_{s64,u64}`, `*_vnum_*`, and gather helpers for `_u64base`, `s64/u64 offset`, `s64/u64 index`, and base-plus-scalar index/offset forms.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv2i32` followed by `sext` to `nxv2i64`. Gather lowering uses only 64-bit base/index/offset forms (`nxv2i64` address vectors), plus scalar-index scaling via `shl i64 ..., 2` for 4-byte elements.
- Integration role: Covers the smallest family here, but it is the clearest example of 32-to-64 signed widening and of the address-scaling rules for word-sized indexed accesses.
- Risks: Unsigned destinations still sign-extend because the operation is “load signed word,” not “produce unsigned arithmetic.” Only 64-bit destination forms exist in the visible file, so anyone expecting 32-bit destinations would need other tests. SME mode again excludes the gather block.
- Study notes: Compare this file with `ld1uw`: the structure is nearly identical except for `sext` vs `zext`. The scalar-index `shl` by 2 is the key clue that index addressing scales by source element width.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1ub.c`
- Purpose: CodeGen coverage for `svld1ub*`, i.e. unsigned byte loads widened to 16/32/64-bit lanes, across direct, `vnum`, and gather addressing modes.
- Important configuration: Same `RUN:` matrix as sibling files; `MODE_ATTR` and `SVE_ACLE_FUNC` serve the same SME/overload roles.
- Important symbols: `test_svld1ub_{s16,s32,s64,u16,u32,u64}`, `*_vnum_*`, and gather tests for base vectors, vector signed/unsigned offsets, and base-plus-scalar offsets.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv*i8` and then `zext`. Gather lowering mirrors `ld1sb` structurally but swaps the final extension kind; 32-bit offsets use `...gather.sxtw...` or `...gather.uxtw...` depending on offset signedness.
- Integration role: Complements `ld1sb.c` by proving Clang distinguishes signed vs unsigned byte widening while keeping the same addressing-mode surface.
- Risks: Signed destination types (`svint*`) still zero-extend because the source element is unsigned byte; that is correct but non-obvious. There are no index-form gathers in the visible file, unlike some halfword/word cases, so coverage is narrower than a casual scan might suggest.
- Study notes: This is the cleanest place to compare `sext` vs `zext` semantics with otherwise identical byte-load test shapes. `vnum` scaling again comes from lane count in bytes rather than destination element size.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1uh.c`
- Purpose: Tests `svld1uh*` lowering for unsigned halfword loads widened to 32-bit and 64-bit lanes, including direct loads, `vnum`, gather offsets, gather indices, and base-vector addressing.
- Important configuration: Same harness as adjacent files, including overloaded-form selection and C++ mangling verification.
- Important symbols: `test_svld1uh_{s32,s64,u32,u64}`, `*_vnum_*`, gather-by-base, gather-by-offset, gather-by-index, and base-plus-scalar index/offset wrappers.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv*i16` plus `zext`. Gather variants use `...gather.sxtw...`, `...gather.uxtw...`, generic 64-bit gather intrinsics, and scalar index scaling via `shl ..., 1`.
- Integration role: Serves as the unsigned counterpart to `ld1sh.c`, validating the same addressing-mode richness but with zero-extension semantics.
- Risks: Signed result forms (`svint32_t`, `svint64_t`) still use `zext`, which is semantically correct for unsigned-halfword loads but easy to misinterpret. As with other files, gather coverage is absent when SME is enabled.
- Study notes: Best read beside `ld1sh.c`; the control flow and address lowering are nearly identical, and the material difference is the widening op (`zext` vs `sext`).

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1uw.c`
- Purpose: Verifies `svld1uw*` lowering, i.e. unsigned 32-bit loads widened to 64-bit lanes, for direct, `vnum`, gather-offset, gather-index, and base-vector forms.
- Important configuration: Same Clang/FileCheck setup as the rest of the group, covering C, C++, overloaded forms, and assembly acceptance under SVE/SME.
- Important symbols: `test_svld1uw_{s64,u64}`, `*_vnum_*`, and gather helpers for `_u64base`, signed/unsigned 64-bit offsets, signed/unsigned 64-bit indices, and base-plus-scalar index/offset.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv2i32` then `zext` to `nxv2i64`. Scalar-index gather forms multiply index by 4 via `shl i64 ..., 2`, reflecting 32-bit source elements.
- Integration role: Unsigned complement to `ld1sw.c`; together they check that Clang keeps the same addressing-mode lowering while switching only the widening semantics.
- Risks: Signed destination variants still zero-extend because the load source is unsigned word. Only 64-bit lane results are covered in the visible file. SME gather paths remain untested due to the preprocessor guard.
- Study notes: This file is structurally almost a diff against `ld1sw.c`: same address calculations and intrinsic families, different final extension. It is a compact reference for how signedness affects widening without changing gather selection.
