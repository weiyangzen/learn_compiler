## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/DirectX.cpp`
- Purpose: lowers DirectX-specific Clang builtins into LLVM IR inside `CodeGenFunction::EmitDirectXBuiltinExpr`.
- Important symbols: only `DirectX::BI__builtin_dx_dot2add` is handled here. It evaluates vector operands `A`/`B` and accumulator `Acc`, extracts lanes 0 and 1 with `CreateExtractElement`, then emits `llvm::Intrinsic::dx_dot2add`.
- Dependencies: `CodeGenFunction` expression emission (`EmitScalarExpr`), LLVM IR builder APIs, and `clang/Basic/TargetBuiltins.h` for builtin IDs.
- Integration role: this is a target hook used after semantic checking; it converts a frontend builtin call into a named intrinsic call (`"dx.dot2add"`), preserving the accumulator type as the intrinsic return type.
- Risks: the code assumes `A` and `B` are at least 2-lane vectors and that `Acc->getType()` is the correct intrinsic return type; unsupported DirectX builtins fall through to `nullptr`, so dispatch coverage depends on callers and Sema.
- Study notes: this file is minimal and shows the basic target-builtin pattern in Clang CodeGen: evaluate args, normalize shape, then call a target intrinsic.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/Hexagon.cpp`
- Purpose: lowers Hexagon builtins, especially cases where Clang builtin signatures do not match LLVM intrinsic signatures directly.
- Important symbols: `getIntrinsicForHexagonNonClangBuiltin` builds a sorted builtin-to-intrinsic table, including `BuiltinsHexagonMapCustomDep.def`; `EmitHexagonBuiltinExpr` handles predicate tuple returns, masked-store legacy forms, circular addressing (`MakeCircOp`), and bit-reverse loads (`MakeBrevLd`).
- Dependencies: `llvm/IR/IntrinsicsHexagon.h`, Clang builtin enums, `CGM.getIntrinsic`, `EmitPointerWithAlignment`, and Hexagon-specific vector predicate conversions through `V2Q`/`Q2V`.
- Integration role: adapts frontend calling conventions to backend intrinsic conventions, especially for builtins that update base pointers or predicates through pointer arguments rather than return values.
- Risks: evaluation-order-sensitive expressions are called out explicitly in `MakeBrevLd`; code relies on correct alignment and pointer element typing, and legacy masked-store handling strips only a specific `CK_BitCast` implicit cast shape.
- Study notes: the tuple-return handling is the key pattern here: LLVM intrinsics may return `{value, predicate}` or `{value, new_base}`, while C builtins express the extra result through pointer arguments and stores.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/NVPTX.cpp`
- Purpose: implements a large amount of NVPTX/NVVM builtin lowering, including atomics, cache/global loads, MMA fragment load/store/multiply, half/bfloat math, async copy, barriers, and cluster builtins.
- Important symbols: `NVPTXMmaLdstInfo` and `NVPTXMmaInfo` encode builtin-to-intrinsic variant selection for WMMA/MMA operations; helpers like `MakeLdu`, `MakeLdg`, `MakeScopedAtomic`, `MakeCpAsync`, `EnsureNativeHalfSupport`, `MakeHalfType`, and `MakeFMAOOB` factor repeated lowering logic.
- Dependencies: `CGBuiltin.h` for generic atomic helpers, `llvm/IR/IntrinsicsNVPTX.h`, target/language options from `CGM.getContext()`, and exact LLVM intrinsic overload selection through `CGM.getIntrinsic(...)`.
- Integration role: this file is the bridge between CUDA-style builtin APIs and NVVM IR conventions. It rewrites pointer/value argument order, selects overloads from constant layout/satfinite arguments, materializes tuple returns into stores, and emits many backend-recognized intrinsics directly.
- Risks: many paths require compile-time constant operands (`layout`, `satf`, `isColMajor`) and return `nullptr` when not constant or unsupported; MMA lowering hardcodes fragment element counts and 4-byte aligned loads/stores; native half support is explicitly diagnosed; `MakeCpAsync`’s `SrcSize` parameter is unused in visible code.
- Study notes: the MMA sections are the most ABI-sensitive part. They define how fragment arrays in C/C++ memory are packed into intrinsic operand lists and how multi-result intrinsics are unpacked back into memory.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/PPC.cpp`
- Purpose: handles extensive PowerPC-specific builtin lowering for CPU detection, AltiVec/VSX vector ops, MMA/crypto helpers, atomics, inline-asm reservation loads, floating-point helpers, and miscellaneous ISA utilities.
- Important symbols: `emitPPCLoadReserveIntrinsic` emits `ldarx/lwarx/lharx/lbarx` via inline asm; `EmitPPCBuiltinCpu` implements `__builtin_cpu_is` / `__builtin_cpu_supports` using `PPCTargetParser.def`; `EmitPPCBuiltinExpr` contains the main lowering switch and explicitly preserves argument evaluation order.
- Dependencies: `CGBuiltin.h`, `llvm/IR/IntrinsicsPowerPC.h`, `llvm/TargetParser/PPCTargetParser.def`, `clang/Basic/BuiltinsPPC.def`, target endianness queries, constrained-FP mode, and generic atomic helpers.
- Integration role: this is a major compatibility layer between Clang builtin APIs and PowerPC backend expectations. It handles endian-aware lane/index rewriting, pointer-based result storage for MMA/VSX pair/accumulator builtins, custom immediate insertion for AES/Galois/hash builtins, and OS-specific CPU-feature probing.
- Risks: many paths depend on constant integer operands and sometimes only `assert` them; endian handling is pervasive and easy to regress; several builtins intentionally lower to loads/stores around an intrinsic rather than a direct call, which is sensitive to pointer types and alignment; inline asm load-reserve lowering depends on target clobber strings.
- Study notes: the file mixes three styles of lowering: direct intrinsic calls, standard LLVM IR synthesis for more optimizable behavior, and custom pointer/result marshaling for MMA-style builtins. The macro-expanded PPC builtin blocks are central to understanding coverage.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/RISCV.cpp`
- Purpose: lowers RISC-V scalar builtins and a very large set of RVV vector builtins, plus runtime CPU feature/model queries.
- Important symbols: policy bits `RVV_VTA`/`RVV_VMA`; many `LLVM_ATTRIBUTE_NOINLINE` RVV helper routines that normalize operand order, insert passthru poison values, add rounding/policy operands, and handle tuple/segment load-store forms; `EmitRISCVCpuInit`, `EmitRISCVCpuSupports`, and `EmitRISCVCpuIs`.
- Dependencies: `llvm/IR/IntrinsicsRISCV.h`, `llvm/TargetParser/RISCVISAInfo.h`, `llvm/TargetParser/RISCVTargetParser.h`, and generated lowering includes `riscv_vector_builtin_cg.inc`, `riscv_sifive_vector_builtin_cg.inc`, and `riscv_andes_vector_builtin_cg.inc`.
- Integration role: this file is the CodeGen adapter from Clang builtin signatures to LLVM’s RISC-V intrinsic families. It also loads runtime globals like `__riscv_feature_bits` and `__riscv_cpu_model` for `__builtin_cpu_*`.
- Risks: RVV lowering is highly convention-driven; correctness depends on exact operand rotations, policy insertion, tuple packing, and segment SEW metadata. Aggregate tuple args are loaded eagerly. `ntl_load` alignment for scalable vectors is derived from known-min element count only in visible code.
- Study notes: the scalar switch is relatively small; most complexity is in the RVV helpers plus generated include fragments. The helpers are effectively a calling-convention layer for LLVM’s pseudo-intrinsic APIs.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/SPIR.cpp`
- Purpose: lowers SPIR-V-oriented builtins for math operations, subgroup shuffle, workgroup/global queries, derivative ops, and explicit generic-pointer casts.
- Important symbols: `CodeGenFunction::EmitSPIRVBuiltinExpr`; math mappings include `spv_distance`, `spv_length`, `spv_reflect`, `spv_refract`, `spv_smoothstep`, `spv_faceforward`; execution-model queries map to `spv_num_workgroups`, `spv_group_id`, `spv_thread_id`, etc.
- Dependencies: `CodeGenFunction`, LLVM generic intrinsics (`llvm/IR/Intrinsics.h`), and builtin IDs from `clang/Basic/TargetBuiltins.h`.
- Integration role: provides a direct frontend-to-intrinsic mapping for SPIR-V-flavored builtins, using the source expression type to choose return types and overloads.
- Risks: type checks are mostly `assert`s, so misuse is only guarded in debug builds here; `__builtin_spirv_generic_cast_to_ptr_explicit` verifies a second integer argument exists but does not pass it into the emitted intrinsic in visible code, so that argument’s effect is not represented here except via type/selection.
- Study notes: compared with other target files, this one is thin and declarative. It is useful as a reference for “straight-through” builtin lowering with minimal ABI reshaping.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/SystemZ.cpp`
- Purpose: lowers SystemZ transactional-memory and vector builtins, preferring generic LLVM IR when semantics match and falling back to target intrinsics when needed.
- Important symbols: `EmitSystemZIntrinsicWithCC` handles builtins whose last argument is a pointer receiving the condition code from an intrinsic that returns `{result, cc}`; `EmitSystemZBuiltinExpr` covers `tbegin/tabort/non_tx_store`, vector clz/ctz/rotate/sqrt/fma/abs/round/min/max/bswap, and a large macro list of CC-producing intrinsics.
- Dependencies: `llvm/IR/IntrinsicsS390.h`, standard LLVM intrinsics (`ctlz`, `cttz`, `fshl`, `sqrt`, `fma`, `bswap`, rounding ops), and constrained-FP support.
- Integration role: converts builtin APIs into either common IR or `s390_*` intrinsics, and marshals post-instruction condition codes back through pointer outputs expected by the C builtin surface.
- Risks: some floating-point builtins only optimize specific constant `M4`/`M5` control combinations and otherwise fall back to target intrinsics; there is an explicit `FIXME` about constrained handling for one fallback path; CC-output builtins assume the final pointer argument is writable and correctly typed.
- Study notes: this file shows a deliberate optimization strategy: when a SystemZ builtin is semantically expressible with standard IR, Clang emits generic IR to expose more optimization opportunities.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/WebAssembly.cpp`
- Purpose: lowers WebAssembly-specific builtins spanning memories, tables, TLS, exceptions, atomics, numeric conversions, SIMD/Relaxed SIMD, reference types, and table operations.
- Important symbols: `EmitWebAssemblyBuiltinExpr`; notable special cases include `__builtin_wasm_throw`/`rethrow` using `EmitRuntimeCallOrInvoke`, `__builtin_wasm_test_function_pointer_signature` encoding function type info as poison varargs, and table builtins selecting externref vs funcref intrinsics from static types.
- Dependencies: `CGBuiltin.h`, `llvm/IR/IntrinsicsWebAssembly.h`, standard LLVM intrinsics like `minimum`, `maximum`, `fptosi_sat`, `sqrt`, plus array-to-pointer decay for wasm table builtins.
- Integration role: maps Clang’s wasm builtin API directly onto LLVM wasm intrinsics and synthesizes a few operations in generic IR (`abs` for integer SIMD, shuffle result widening for some truncation builtins).
- Risks: many cases rely on static type assertions, especially table/reference builtins; shuffle lanes are expected to be constant integer expressions; `table_copy` visibly passes `{TableX, TableY, SrcIdx, DstIdx, NElems}`, so operand order must match the intrinsic exactly.
- Study notes: this file is broad rather than deep. The most non-obvious part is reference/table lowering, where the static C type is used to choose the intrinsic or to smuggle signature metadata into IR.
