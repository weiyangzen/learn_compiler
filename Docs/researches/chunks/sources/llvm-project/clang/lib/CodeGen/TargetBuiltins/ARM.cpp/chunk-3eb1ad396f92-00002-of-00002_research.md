## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp`

Partial chunk of Clang CodeGen target builtin lowering for ARM/AArch64, plus BPF builtin emission helpers and a few utility routines.

**Purpose:**  
This code maps many Clang target builtin IDs to LLVM IR operations or LLVM intrinsics. The visible ARM/AArch64 portion is largely NEON lowering: arithmetic, rounding, conversion, loads/stores, lane operations, table lookup, FP8/FPM operations, and feature-probing helpers.

**Important symbols and behavior:**

- `EmitNeonCall(...)` is the central helper used to emit calls to LLVM intrinsics selected from `Intrinsic::...`.
- `BuiltinID` drives a large `switch` over `NEON::BI__builtin_neon_*` constants.
- `Ty`, `VTy`, `HalfTy`, `FloatTy`, `DoubleTy`, `Int*Ty`, `BFloatTy`, `Int8Ty`, and `DefaultPtrTy` are used to construct precise LLVM scalar/vector intrinsic signatures.
- Signedness-sensitive lowering uses `usgn`, for example:
  - `uminp` vs `sminp`
  - `umaxp` vs `smaxp`
  - unsigned vs signed saturating/narrowing/conversion intrinsics.
- Floating-point constrained mode is respected for rounding/sqrt builtins via `Builder.getIsFPConstrained()`, selecting `experimental_constrained_*` intrinsics instead of normal LLVM math intrinsics.
- Memory builtins lower to aligned loads/stores using `PtrOp0.getAlignment()`, including special acquire/release atomic lane forms:
  - `vldap1*_lane_s64` uses acquire load.
  - `vstl1*_lane_s64` uses release store.
- Multi-vector loads/stores use AArch64 NEON intrinsics:
  - `ld2`, `ld3`, `ld4`
  - replicated forms `ld2r`, `ld3r`, `ld4r`
  - lane forms `ld2lane`, `ld3lane`, `ld4lane`
  - stores `st2`, `st3`, `st4` and lane variants.
- Shuffle-producing builtins `vtrn`, `vuzp`, and `vzip` are implemented directly with `CreateShuffleVector` and stores to result aggregate slots.
- FP8/FPM-related builtins lower through helpers such as:
  - `EmitFP8NeonCall`
  - `EmitFP8NeonCvtCall`
  - `EmitFP8NeonFDOTCall`
  - `EmitFP8NeonFMLACall`

**BPF section:**  
`CodeGenFunction::EmitBPFBuiltinExpr` handles these BPF builtins:

- `__builtin_preserve_field_info`
- `__builtin_btf_type_id`
- `__builtin_preserve_type_info`
- `__builtin_preserve_enum_value`

It requires debug info for most operations and emits diagnostics when used without `-g`. It attaches `LLVMContext::MD_preserve_access_index` metadata for type/enum preservation and uses a static `BuiltinSeqNum` to prevent CSE where calls differ only by debug metadata.

**Utility and feature helpers:**

- `BuildVector(ArrayRef<llvm::Value *>)`
  - Requires power-of-two vector length.
  - Produces `ConstantVector` when all operands are constants.
  - Otherwise builds a `FixedVectorType` through repeated `insertelement` starting from poison.
- `EmitAArch64CpuInit()`
  - Emits a call to runtime function `__init_cpu_features_resolver`.
  - Marks callee DSO-local and default DLL storage.
- `EmitAArch64CpuSupports(const CallExpr *)`
  - Parses a string literal of `+`-separated features.
  - Validates features with `llvm::AArch64::parseFMVExtension`.
  - Ignores `"default"`.
- `EmitAArch64CpuSupports(ArrayRef<StringRef>)`
  - Computes a feature mask with `llvm::AArch64::getCpuSupportsMask`.
  - Reads runtime global `__aarch64_cpu_features`.
  - Tests whether all requested feature bits are present.

**Dependencies and integration role:**

- Depends heavily on LLVM IR construction APIs through `Builder`, `CGM`, `Intrinsic`, `Function`, `Value`, `FixedVectorType`, `ConstantInt`, and metadata APIs.
- Integrates Clang builtin semantic IDs with LLVM target intrinsics, making this a key ABI/codegen boundary for ARM/AArch64 builtin behavior.
- Depends on AArch64 runtime support globals/functions for CPU feature detection.
- BPF handling integrates Clang AST/debug info with LLVM BPF preservation intrinsics and metadata.

**Risks and edge cases:**

- Intrinsic signature construction is fragile: wrong `Ty`/`VTy`/lane type selection would produce verifier failures or wrong code.
- Many cases mutate `Ops` in-place with bitcasts, rotations, truncations, or lane extraction; case ordering and operand indexing are easy bug sources.
- FP constrained mode must stay consistent across all relevant floating-point operations.
- There is visible unreachable/dead code after `return EmitNeonCall(...)` in the `vminnmv_f16` case: `return Builder.CreateTrunc(Ops[0], HalfTy);`.
- BPF enum preservation assumes a specific AST shape using unchecked `cast<>` chains.
- `BuiltinSeqNum` is a static counter, so behavior is intentionally stateful during codegen to avoid CSE.

**Study notes:**

- Read this as a lowering table: each builtin family maps either to an LLVM intrinsic, a direct IR instruction sequence, or a memory operation.
- Pay close attention to type normalization before calls: many builtins bitcast operands to expected NEON vector/scalar shapes.
- For ARM NEON correctness, lane index extension, signedness selection, and vector width selection are the main recurring concerns.
- For BPF, the key concept is preserving source-level type/field/enum identity in IR metadata for later BTF-aware tooling.
