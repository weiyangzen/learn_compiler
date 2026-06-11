## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp`

**Purpose:** This chunk implements Clang CodeGen lowering for ARM, AArch64, NEON, SVE, SME, MVE, CDE, MSVC-compatible intrinsics, special-register access, cache/prefetch, exclusive load/store, CRC, MTE, and related target builtins. It converts Clang builtin IDs and AST `CallExpr`s into LLVM IR operations, LLVM target intrinsics, runtime calls, inline asm, loads/stores, shuffles, casts, and atomics.

**Important symbols/configuration:**
- `translateAarch64ToMsvcIntrin` / `translateArmToMsvcIntrin`: map ARM/AArch64 builtin IDs for MSVC-style bit scan and interlocked intrinsics to `CodeGenFunction::MSVCIntrin`.
- `GetNeonType`, `GetFloatNeonType`: derive LLVM fixed-vector types from `NeonTypeFlags`, including `Float16`, `BFloat16`, `MFloat8`, polynomial types, quad width, ABI bfloat handling, and fast-half availability.
- `EmitNeonCall`, `EmitNeonSplat`, `EmitNeonShiftVector`, `EmitNeonRShiftImm`: core helpers for NEON intrinsic calls, lane splats, immediate shift conversion, and IR-safe full-width right shifts.
- `ARMSIMDIntrinsicMap`, `NEONEquivalentIntrinsicMap`, `AArch64SVEIntrinsicMap`, `AArch64SMEIntrinsicMap`: builtin-to-LLVM-intrinsic dispatch tables. SVE/SME tables are generated through included `.inc`/`.def` files.
- `findARMVectorIntrinsicInMap`: binary-search lookup over sorted intrinsic maps, with debug-only sortedness assertion.
- `EmitCommonNeonBuiltinExpr`: large shared NEON lowering path for ARM and AArch64 overloaded vector builtins.
- `EmitARMBuiltinExpr`, `EmitAArch64BuiltinExpr`: main dispatchers for ARM and AArch64 target builtins.
- `EmitARMMVEBuiltinExpr`, `EmitARMCDEBuiltinExpr`: MVE/CDE lowering, mostly tablegen-generated with handwritten cases for MVE `vld[24]q`/`vst[24]q`.
- SVE helpers: `getEltType`, `getSVEType`, `getSVEPredType`, `EmitSVEPredicateCast`, gather/scatter load/store, struct load/store, tuple create/get/set, reinterpret, duplicate, PMULL, masked load/store.
- SME helpers: `EmitSMELd1St1`, `EmitSMEReadWrite`, `EmitSMEZero`, `EmitSMELdrStr`, `swapCommutativeSMEOperands`.
- Register/system helpers: `EmitSpecialRegisterBuiltin`, `GetValueForARMHint`, `readX18AsPtr`, status register read/write lowering.

**Dependencies:** The code depends heavily on Clang CodeGen internals (`CodeGenFunction`, `CodeGenModule`, `CGBuilderTy`, `Address`, ABI hooks), Clang builtin namespaces (`ARM`, `AArch64`, `NEON`, `SVE`, `SME`), `NeonTypeFlags`/`SVETypeFlags`, LLVM IR types/builders/intrinsics, target parser utilities, and generated builtin codegen files such as `arm_neon.inc`, `arm_sve_builtin_cg.inc`, `arm_sme_builtin_cg.inc`, `arm_mve_builtin_cg.inc`, and `arm_cde_builtin_cg.inc`.

**Integration role:** This file is a target-specific lowering bridge between Clang semantic builtin IDs and LLVM IR. It normalizes overloaded ACLE builtin encodings, folds required immediate operands, chooses target-specific LLVM intrinsic IDs, repairs operand order differences between ACLE and LLVM intrinsics, handles ABI-sensitive pointer/alignment details, and emits fallback IR when no direct intrinsic is appropriate. It also coordinates AArch32/AArch64 differences, including exclusive access width handling, NEON table operations, scalar SISD cases, and platform-specific MSVC builtin behavior.

**Risks:**
- Many cases depend on exact builtin IDs, generated table order, type modifier bits, and operand positions; adding or renaming builtins can silently mis-lower if maps and Sema overload checks drift.
- Immediate shifts need special handling for full-width shifts to avoid LLVM IR undefined behavior; similar logic appears in both NEON and MVE paths.
- Predicate casting for SVE/SME is subtle because ACLE `svbool_t` does not always match the predicate type required by LLVM intrinsics.
- BFloat16, Float16, MFloat8, and Poly128 paths are ABI/type-sensitive; some paths intentionally use integer/vector representations instead of source-level element types.
- Several operations manually rearrange operands or synthesize vectors/structs; off-by-one lane indices or wrong vector widths would produce valid-looking but incorrect IR.
- Visible code includes FIXME/TODO notes around saturating conversions, Poly128 representation, big-endian SVE reinterpretation, and AArch32/AArch64 operand-order inconsistencies.

**Study notes:**
- Read this file as dispatch layers: direct scalar builtins first, then MSVC/MVE/CDE/SVE/SME, then NEON map lookup, then handwritten special cases.
- The “extra NEON argument” is a hidden type discriminator used by overloaded builtins; `HasExtraNeonArgument` must stay aligned with Sema checking.
- `EmitNeonCall` is a key abstraction: it bitcasts operands to intrinsic parameter types and handles constrained FP intrinsic calls.
- SVE lowering is driven by `SVETypeFlags`; most behavior is encoded in flags such as load/store, gather/scatter, merge mode, splat operand, tuple operation, predicate pattern insertion, and FPMR setup.
- For memory builtins, pointer alignment and TBAA metadata are intentionally preserved where visible, especially masked SVE load/store and NEON load/store forms.
- The chunk ends mid-`EmitAArch64BuiltinExpr`, so later AArch64 NEON cases and any file-level trailing definitions are not visible here.
