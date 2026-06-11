## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td`

Purpose: this TableGen chunk defines LLVM VE target intrinsics and their Clang builtin names for vector-mask operations, control-register access, fences, and related side-effecting VE operations.

Important symbols/configuration:
- `let TargetPrefix = "ve"` scopes every intrinsic to the VE target intrinsic namespace.
- Mask logical intrinsics:
  - `int_ve_vl_xorm_mmm`, `int_ve_vl_eqvm_mmm`, `int_ve_vl_nndm_mmm`, `int_ve_vl_negm_mm`
  - `MMM` variants use `v512i1`; lowercase `mmm/mm` variants use `v256i1`.
- Mask-to-scalar intrinsics:
  - `int_ve_vl_pcvm_sml`, `int_ve_vl_lzvm_sml`, `int_ve_vl_tovm_sml`
  - Return `i64`, take a `v256i1` mask plus `i32`.
- Control-register/system intrinsics:
  - `int_ve_vl_lcr_sss` returns `i64`, no side effects marked.
  - `int_ve_vl_scr_sss`, `int_ve_vl_tscr_ssss`, `int_ve_vl_fidcr_sss` are marked `IntrHasSideEffects`.
- Fence/system-ordering intrinsics:
  - `int_ve_vl_fencei`, `int_ve_vl_fencem_s`, `int_ve_vl_fencec_s`, `int_ve_vl_svob`
  - All are void-returning and side-effecting.

Dependencies:
- Relies on LLVM TableGen intrinsic constructs: `ClangBuiltin`, `Intrinsic`, `LLVMType`, and intrinsic property flags.
- Uses VE-specific vector predicate types `v256i1` and `v512i1`, plus scalar `i32`/`i64`.

Integration role:
- Connects Clang builtins such as `__builtin_ve_vl_xorm_mmm` to LLVM IR intrinsics like `llvm.ve.vl.xorm.mmm`.
- The type signatures here are ABI/codegen-relevant because frontend builtin lowering, intrinsic verification, and backend instruction selection must agree exactly.

Risks:
- The visible first line is truncated, so one preceding intrinsic definition is incomplete in this chunk.
- Incorrect `IntrNoMem`/`IntrHasSideEffects` flags would affect optimization legality. The fence and control-register writes are explicitly protected with side effects, while pure mask operations are not.
- `mmm` versus `MMM` naming encodes different mask widths; mixing `v256i1` and `v512i1` signatures would create frontend/backend mismatches.

Study notes:
- The suffix convention is significant: lowercase mask forms operate on `v256i1`, uppercase forms on `v512i1`.
- `Intrinsic<[], ...>` denotes void-returning intrinsics.
- `IntrNoMem` does not mean “no observable effect” when paired with `IntrHasSideEffects`; it only says memory is not read or written.
