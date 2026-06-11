## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shllb.c`
- Purpose: CodeGen test for SVE2 `svshllb*_n_*` ACLE intrinsics, checking shift-left-long on the lower half maps to `llvm.aarch64.sve.{s,u}shllb.*`.
- Important symbols/config: `SVE_ACLE_FUNC` switches between full and overloaded ACLE spellings; `RUN` lines cover C/C++, normal and `SVE_OVERLOADED_FORMS`, with `+sve +sve2`; `REQUIRES: aarch64-registered-target`.
- Dependencies: `arm_sve.h`, Clang builtin lowering, LLVM IR names such as `sshllb.nxv8i16` / `ushllb.nxv2i64`, and `FileCheck`.
- Integration role: Verifies frontend name resolution and backend intrinsic selection across signed/unsigned widening paths `8->16`, `16->32`, `32->64`.
- Risks: Only immediate edge values are covered (`0/7`, `0/15`, `0/31`); test is structural only and does not validate runtime semantics or illegal immediates.
- Study notes: Compare with `shllt.c`; this file establishes the “bottom/low lanes” lowering pattern and confirms C++ mangled names separately.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shllt.c`
- Purpose: Mirrors `shllb` coverage for `svshllt*_n_*`, checking shift-left-long on the upper/top half lowers to `llvm.aarch64.sve.{s,u}shllt.*`.
- Important symbols/config: Same macro and `RUN` structure as `shllb.c`; signed and unsigned variants each test two immediates per element width.
- Dependencies: `arm_sve.h`, SVE2 target features, LLVM intrinsics `sshllt` / `ushllt`, `FileCheck`.
- Integration role: Paired with `shllb.c` to ensure both half-selecting ACLE spellings dispatch to distinct IR intrinsics.
- Risks: Coverage is narrow and shape-based; if semantics changed but intrinsic names remained stable, this file would not catch it.
- Study notes: The only meaningful delta from `shllb.c` is the intrinsic family name; useful as a template for half-lane operation tests.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shrnb.c`
- Purpose: Tests `svshrnb*_n_*`, i.e. shift-right-narrow using the bottom half, lowering to `llvm.aarch64.sve.shrnb.*`.
- Important symbols/config: Signed and unsigned ACLE entry points both map to the same `shrnb` IR family; immediates cover minimum and width-sized values (`1/8`, `1/16`, `1/32`).
- Dependencies: `arm_sve.h`, SVE2-enabled Clang, LLVM `shrnb` intrinsics, `FileCheck`.
- Integration role: Confirms ACLE signedness affects typing only here, not the emitted intrinsic name, while lane narrowing shape changes (`i16->i8`, `i32->i16`, `i64->i32`) are preserved.
- Risks: No negative tests for immediate range enforcement; no behavioral distinction between signed/unsigned paths is checked beyond type signatures.
- Study notes: Useful contrast with `shrnt.c`, which adds a destination merge operand and targets the top half.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shrnt.c`
- Purpose: Verifies `svshrnt*_n_*` lowering, where a narrowed shifted result is inserted into the top half of an existing destination vector.
- Important symbols/config: Each test takes `op` plus wide `op1`; FileCheck expects three-operand IR `llvm.aarch64.sve.shrnt.*(dest, src, imm)`.
- Dependencies: `arm_sve.h`, Clang SVE2 lowering, LLVM `shrnt` intrinsics, `FileCheck`.
- Integration role: Ensures frontend preserves the extra accumulator/destination operand that distinguishes `shrnt` from `shrnb`.
- Risks: Structural checks only; does not verify which lanes are preserved/overwritten beyond selecting the `shrnt` intrinsic.
- Study notes: The signature shape is the key thing to remember: narrow destination type first, then wide source, then immediate.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sli.c`
- Purpose: Tests SVE2 `svsli*_n_*` bitwise shift-left-insert intrinsics for all integer widths and signed/unsigned type aliases.
- Important symbols/config: `RUN` lines add `-fclang-abi-compat=latest`; immediates cover `0` and max bit index per width (`7/15/31/63`); all variants lower to `llvm.aarch64.sve.sli.*`.
- Dependencies: `arm_sve.h`, ABI-compat mode, SVE2 target features, LLVM `sli` intrinsics.
- Integration role: Validates type-specific ACLE overloads all map to the same per-lane-width IR family, independent of signedness.
- Risks: No predicate handling here, so only unpredicated lowering is covered; ABI flag matters if surrounding calling/lowering rules change.
- Study notes: This file is a good reference for “signed/unsigned share identical IR opcodes” cases.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sm4e.c`
- Purpose: Minimal CodeGen check for the SVE SM4 round intrinsic `svsm4e_u32`.
- Important symbols/config: Uses `+sve +sve-sm4` instead of `+sve2`; `-fclang-abi-compat=latest`; only one function is needed because the intrinsic is fixed to `svuint32_t`.
- Dependencies: `arm_sve.h`, SM4 target feature, LLVM intrinsic `llvm.aarch64.sve.sm4e`.
- Integration role: Confirms ACLE exposure for the SM4 crypto extension is wired independently of generic SVE2 arithmetic coverage.
- Risks: Single-path smoke test only; no overloaded-type diversity or predicate behavior.
- Study notes: Distinguish this file from generic SVE2 tests by feature gating on `+sve-sm4`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sm4ekey.c`
- Purpose: Companion test for SM4 key schedule intrinsic `svsm4ekey_u32`.
- Important symbols/config: Same harness pattern as `sm4e.c`; checks lowering to `llvm.aarch64.sve.sm4ekey`.
- Dependencies: `arm_sve.h`, `+sve-sm4`, LLVM SM4 intrinsic support, `FileCheck`.
- Integration role: Separately proves the frontend exposes both SM4 execution and key-expansion builtins.
- Risks: Coverage is intentionally tiny; it will not catch issues in combined crypto workflows or operand validation.
- Study notes: Good example of a focused builtin-to-intrinsic smoke test with no polymorphism.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sqadd.c`
- Purpose: Extensive lowering test for predicated saturating unsigned-plus-signed add `svsqadd`, including vector and scalar (`_n_`) forms and `_m/_z/_x` predicate policies.
- Important symbols/config: `_m` lowers directly with predicate; `_z` injects `select ... zeroinitializer`; `_n_` forms materialize scalar splats via `insertelement` + `shufflevector`; narrower element sizes require `llvm.aarch64.sve.convert.from.svbool.*`.
- Dependencies: `arm_sve.h`, `+sve +sve2`, LLVM `usqadd` intrinsics, svbool conversion helpers, ABI-compat mode.
- Integration role: This is a representative frontend-lowering matrix for predicated SVE ACLE APIs, proving policy suffixes affect IR pre-processing around the same core intrinsic.
- Risks: The file is large and autogenerated; easy to miss semantic regressions if IR reshapes but remains equivalent. Stray `CHECKA-LABEL` comments suggest minor test noise.
- Study notes: This is the best file here for studying how Clang encodes predicate semantics: `_m` passthrough, `_z` zero inactive lanes, `_x` leave merge operand unchanged except for active lanes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sra.c`
- Purpose: Tests shift-right-accumulate intrinsics `svsra*_n_*` for signed (`ssra`) and unsigned (`usra`) element types.
- Important symbols/config: Uses `-fclang-abi-compat=latest`; immediates cover low and full-width values (`1` and `8/16/32/64`); signedness changes intrinsic family name (`ssra` vs `usra`).
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `ssra`/`usra` intrinsics, `FileCheck`.
- Integration role: Confirms per-type ACLE spellings select the correct signedness-specific IR op while preserving element width.
- Risks: Boundary immediates are checked, but invalid-immediate rejection is not; no predicate forms in this file.
- Study notes: Compare with `sri.c`; both are shift-insert/accumulate style ops, but `sra` uses signed/unsigned arithmetic right-shift accumulate families.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sri.c`
- Purpose: Covers `svsri*_n_*`, shift-right-insert intrinsics for all integer widths and signed/unsigned aliases.
- Important symbols/config: Same ABI and macro pattern as `sli.c`; both signed and unsigned forms lower to the same `llvm.aarch64.sve.sri.*` family.
- Dependencies: `arm_sve.h`, `+sve2`, LLVM `sri` intrinsics, `FileCheck`.
- Integration role: Completes the left/right insert pair with `sli.c`, ensuring ACLE frontend names map correctly for right-shift insertion.
- Risks: Structural only; since signed and unsigned paths share IR names, type-only mistakes outside emitted IR could escape.
- Study notes: Immediate coverage again hits the full-lane-width values, showing the test suite likes explicit range endpoints.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1.c`
- Purpose: Large store-lowering matrix for non-temporal scatter stores `svstnt1_*` across scalar-base vectors, pointer-base plus offset/index vectors, scalar offset/index variants, and data types `s/u/f`.
- Important symbols/config: Many forms require `svbool` narrowing via `convert.from.svbool`; pointer-based forms lower to `llvm.aarch64.sve.stnt1.scatter.*.p0`; scalar-base forms use `scatter.scalar.offset`; scalar index forms synthesize byte offsets with `shl` by element size (`2` for 32-bit, `3` for 64-bit).
- Dependencies: `arm_sve.h`, `+sve2`, LLVM scatter-store intrinsics, typed pointers/offset vectors, `FileCheck`.
- Integration role: Exercises ACLE name mangling across the richest addressing-mode surface in this subset and verifies Clang chooses the correct addressing intrinsic family.
- Risks: Very pattern-heavy and brittle to benign IR reshaping; only CodeGen shape is checked, not aliasing, alignment, or cache behavior implied by “non-temporal”.
- Study notes: Key distinction is among `_base`, `_offset`, `_index`, and scalar `offset/index` suffixes; the emitted IR shows when Clang scales an index vs passes an offset directly.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1b.c`
- Purpose: Scatter non-temporal byte-store coverage, where wider input vectors are truncated before emission.
- Important symbols/config: Every function first emits `trunc` to `<... x i8>` and then selects the appropriate `stnt1.scatter` intrinsic family; scalar-base, vector-offset, and scalar-offset forms are all covered.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `stnt1` byte-scatter intrinsics, svbool conversion helpers.
- Integration role: Verifies Clang inserts narrowing-to-byte IR before calling the store intrinsic rather than requiring already-byte-typed source vectors.
- Risks: Only integer payloads are covered here; high bits are silently truncated by design, and the test does not assert user diagnostics around that API contract.
- Study notes: This file is best read alongside `stnt1h.c` and `stnt1w.c` to see how element-width truncation and index scaling vary by store width.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1h.c`
- Purpose: Halfword non-temporal scatter-store tests, analogous to `stnt1b.c` but truncating to `i16`.
- Important symbols/config: Emits `trunc` to halfword vectors; `_index` scalar forms scale by `1` byte shift (`shl i64 index, 1`); both signed and unsigned payload/vector-pointer combinations are checked.
- Dependencies: `arm_sve.h`, `+sve2`, LLVM `stnt1` halfword scatter intrinsics, `convert.from.svbool`.
- Integration role: Confirms the frontend performs width narrowing and addressing-mode selection correctly for 16-bit non-temporal stores.
- Risks: Like the other scatter-store tests, it is highly coupled to current IR spelling; equivalent lowering refactors could force bulk regeneration.
- Study notes: The `shl` factor in `_index` cases is the clearest cue that ACLE “index” means element index, not byte offset.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1w.c`
- Purpose: Word-sized non-temporal scatter-store tests, focused on 64-bit source vectors truncated to 32-bit stored elements.
- Important symbols/config: Only 64-bit address-vector families appear here; payloads are truncated to `<... x i32>`; scalar index forms scale by `shl ... , 2`.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM word-scatter `stnt1` intrinsics, predicate conversion helpers.
- Integration role: Completes the byte/halfword/word store-width coverage and checks the frontend’s size-based offset scaling.
- Risks: No 32-bit base-vector forms are present in this visible subset; coverage is limited to the API variants shown.
- Study notes: The truncation plus `shl 2` pattern is the essential difference from `stnt1h.c` and `stnt1b.c`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subhnb.c`
- Purpose: Tests `svsubhnb` widening-subtract-and-narrow-bottom intrinsics, including vector-vector and vector-scalar (`_n_`) forms.
- Important symbols/config: Signed and unsigned aliases share the same `subhnb` IR family; scalar forms are splatted with `insertelement` + `shufflevector`.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `subhnb` intrinsics, `FileCheck`.
- Integration role: Confirms the ACLE frontend lowers “subtract high narrow bottom” operations to the correct narrowing IR across widths `16->8`, `32->16`, `64->32`.
- Risks: No top-half merge operand here, so it only covers the simpler half-producing form; range/overflow behavior is not runtime-tested.
- Study notes: Compare with `subhnt.c`; the `b`/`t` suffix split follows the same bottom/top pattern used elsewhere in SVE2.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subhnt.c`
- Purpose: Companion to `subhnb.c`, testing top-half merge form `svsubhnt` with both vector and scalar third operands.
- Important symbols/config: IR takes an existing narrow destination vector plus two wide operands; `_n_` forms scalar-splat the third operand before calling `llvm.aarch64.sve.subhnt.*`.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `subhnt` intrinsics, `FileCheck`.
- Integration role: Ensures Clang preserves the extra merge operand needed to fill the top half of the destination vector.
- Risks: Structural checks only; they prove operand ordering and intrinsic name, not the exact lane placement semantics.
- Study notes: The signature shape matches `shrnt.c`: destination narrow vector first, then wide sources.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublb.c`
- Purpose: Tests signed and unsigned subtract-long-bottom intrinsics `svsublb*`, plus scalar RHS variants.
- Important symbols/config: Signed forms lower to `ssublb`, unsigned to `usublb`; scalar RHS paths use splat materialization before the call.
- Dependencies: `arm_sve.h`, `+sve2`, LLVM `ssublb`/`usublb` intrinsics, `FileCheck`.
- Integration role: Verifies Clang widens lane types and selects signedness-specific subtract-long intrinsics for lower-half operations.
- Risks: Only bottom-half forms are shown; top-half `sublt`-style counterparts would need separate coverage.
- Study notes: This file is a clean example of when signedness changes the intrinsic family name, unlike `subhnb` where signed/unsigned share the same IR opcode family.
