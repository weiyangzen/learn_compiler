# Chunk Research: chunk_fdddbd8b1f4b_0002

Source path: `sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMOps.td`  
Line range: 5923-6851

## Chunk Overview

This chunk is the final segment of `NVVMOps.td`. It defines a family of MLIR NVVM dialect TableGen records for fifth-generation tensor-core MMA operations, SIMT floating-point arithmetic operations, `sqrt` operations, `tensormap.replace`, and the `#nvvm.target` attribute. The chunk is declarative TableGen, but several records declare generated C++ APIs, custom verifiers, canonicalizers, and LLVM IR builders that are implemented elsewhere in the MLIR NVVM dialect.

The first visible lines continue the `Tcgen05MMAKindAttr` documentation table from a previous chunk, so this range begins inside an existing attribute definition. The file ends at `#endif // NVVMIR_OPS`.

## APIs And TableGen Records

### tcgen05 MMA Attributes And Kind Constraints

- `Tcgen05MMAKindAttr` continues its documented matrix kind table for `i8`, `mxf8f6f4`, `mxf4`, and `mxf4nvf4` and uses assembly syntax `<value>`.
- `Tcgen05MMACollectorOp` is an `I32EnumAttr` with cases `DISCARD`, `LASTUSE`, `FILL`, and `USE`, exposed through `Tcgen05MMACollectorOpAttr` as `#nvvm.tcgen05_mma_collectorop<...>`.
- `Tcgen05MMANonBlockScaleKindAttr` confines `Tcgen05MMAKindAttr` to `f16`, `tf32`, `f8f6f4`, and `i8`.
- `Tcgen05MMABlockScaleKindAttr` confines `Tcgen05MMAKindAttr` to `mxf8f6f4`, `mxf4`, and `mxf4nvf4`.
- `Tcgen05MMABlockScale` is an enum attribute with `DEFAULT`, `BLOCK16`, and `BLOCK32`, exposed through `Tcgen05MMABlockScaleAttr`.
- `Tcgen05MMACollectorBBuffer` is an enum attribute for weight-stationary B collector buffers `B0` through `B3`, exposed through `Tcgen05MMACollectorBBufferAttr`.

### tcgen05 MMA Operations

The chunk defines six fifth-generation tensor core operations, all gated by `NVVMRequiresSMf<[100, 101, 110]>`:

- `NVVM_Tcgen05MMAOp` (`nvvm.tcgen05.mma`) models asynchronous dense MMA. It has `AttrSizedOperandSegments`, a custom verifier, and an LLVM builder that calls `NVVM::Tcgen05MMAOp::getIntrinsicIDAndArgs(...)` before `createIntrinsicCall(...)`.
- `NVVM_Tcgen05MMASparseOp` (`nvvm.tcgen05.mma.sp`) extends dense MMA with `sparseMetadata`. It also uses `AttrSizedOperandSegments`, a custom verifier, and an intrinsic-ID helper.
- `NVVM_Tcgen05MMABlockScaleOp` (`nvvm.tcgen05.mma.block_scale`) models block-scaled MMA with `scaleA` and `scaleB`. It has a custom verifier and intrinsic-ID helper.
- `NVVM_Tcgen05MMASparseBlockScaleOp` (`nvvm.tcgen05.mma.sp.block_scale`) adds `sparseMetadata` to block-scaled MMA. It has a custom verifier and intrinsic-ID helper.
- `NVVM_Tcgen05MMAWsOp` (`nvvm.tcgen05.mma.ws`) models weight-stationary convolution MMA. It has optional `zeroColMask` and an intrinsic-ID helper, but this chunk does not set `hasVerifier`.
- `NVVM_Tcgen05MMAWsSparseOp` (`nvvm.tcgen05.mma.ws.sp`) adds `sparseMetadata` to weight-stationary MMA. It has optional `zeroColMask` and an intrinsic-ID helper, but this chunk does not set `hasVerifier`.

Common operands across these ops include tensor-memory pointers (`LLVM_PointerTensor`) for `matrixD`, optional tensor-pointer or `i64` descriptor forms for `matrixA`, `i64` `matrixB` descriptors, `i32` instruction descriptors (`idesc`), and `i1` `enableInputD`. Dense and sparse non-block-scale ops allow optional `scaleInputD` and optional vector masks of either `vector<4xi32>` or `vector<8xi32>`. Block-scale ops use `scaleA` and `scaleB` tensor pointers instead.

### SIMT Floating-Point Arithmetic

- `SIMTFloatType` accepts scalar `f16`, `bf16`, `f32`, `f64`, and two-lane vectors of those same element types.
- `SaturationModeSatOrNone` restricts saturation to `none` or `sat`.
- `FPArithRoundingMode` restricts rounding to `none`, `rm`, `rn`, `rp`, or `rz`.
- `NVVM_FloatBinaryOp` is a reusable TableGen class for binary floating-point ops. It adds `Pure` and `SameOperandsAndResultType`, accepts `lhs`, `rhs`, defaulted `rnd`, `sat`, and `ftz`, and emits one `SIMTFloatType` result.
- `NVVM_AddFOp` (`nvvm.addf`) is commutative, has a custom verifier, and declares static lowering API `lowerAddFToLLVMIR(...)`.
- `NVVM_SubFOp` (`nvvm.subf`) has a canonicalizer and verifier. Its LLVM builder lowers by creating `fneg(rhs)` and reusing `AddFOp::lowerAddFToLLVMIR(...)`.
- `NVVM_FmaOp` (`nvvm.fma`) is a pure same-type ternary op with explicit `rnd`, defaulted `sat`, `ftz`, `relu`, and `oob` attributes. It declares `lowerFmaToLLVMIR(...)` and calls it from the LLVM builder.

### Sqrt Operations

- `NVVM_SqrtOp` is an `NVVM_SingleResultIntrinsicOp<"sqrt">` with `Pure` and `SameOperandsAndResultType`. It accepts `f32` or `f64`, a confined floating-point rounding mode, defaulted `ftz`, and has a verifier.
- `NVVM_SqrtApproxOp` is an `NVVM_F32UnaryApproxOp<"sqrt.approx">`. Its behavior is documented as a fast approximation with `ftz` handling; inherited details of the base class are outside this range.

### Tensormap Attributes And Operation

The chunk defines the enum vocabulary for `nvvm.tensormap.replace`:

- `TensormapFieldAttr` covers field selectors `global_address`, `rank`, `box_dim`, `global_dim`, `global_stride`, `element_stride`, `elemtype`, `interleave_layout`, `swizzle_mode`, `swizzle_atomicity`, and `fill_mode`.
- `TensormapElemtypeAttr` covers element types from integer widths through `f16`, `f32`, `f64`, `bf16`, `tf32`, `tf32.ftz`, and packed low-bit formats such as `b4x16_p64` and `b6x16_p32`.
- `TensormapInterleaveLayoutAttr`, `TensormapSwizzleModeAttr`, `TensormapSwizzleAtomicityAttr`, and `TensormapFillModeAttr` define the attribute-only replacement domains.
- `TensormapFieldValueAttr` is an `AnyAttrOf` union over the attribute-valued field domains.
- `NVVM_TensormapReplaceOp` (`nvvm.tensormap.replace`) is a void intrinsic op gated by `NVVMRequiresSMaOrSMf<[90, 103], [100, 101, 110, 120]>`. It has a verifier, accepts a tensor-map address in global or shared memory, either an optional integer `new_value` or optional `new_value_attr`, and an optional `ord` confined to integer values 1 through 5.

### Target Attribute

`NVVM_TargetAttr` defines the `#nvvm.target` GPU target attribute and declares `GPUTargetAttrVerifyInterface` methods. It carries:

- Optimization level `O`, default `2`.
- Target triple, default `nvptx64-nvidia-cuda`.
- Target chip, default `sm_75`.
- Target features string, default empty.
- Optional target flags dictionary.
- Optional link file array.
- `verifyTarget`, default `true`, controlling SM version checks on ops.

It uses optional struct assembly, skips default builders, generates a verifier declaration, and supplies helper APIs `hasFlag`, `hasFastMath`, `hasFtz`, `hasCmdOptions`, `getCmdOptions`, and `verifyTarget`. The inline helper definitions inspect the `flags` dictionary for `fast`, `ftz`, and `ptxas-cmd-options`.

## Control Flow And Lowering

Most of this chunk is declarative operation schema, but several records define generated lowering control flow:

1. Each `tcgen05.mma*` op LLVM builder asks a static `getIntrinsicIDAndArgs(Operation &, LLVM::ModuleTranslation &, llvm::IRBuilderBase &)` helper for an LLVM intrinsic ID and argument list.
2. The builder then emits the intrinsic through `createIntrinsicCall(builder, ID, args)`.
3. `nvvm.addf` delegates lowering to `NVVM::AddFOp::lowerAddFToLLVMIR(...)`.
4. `nvvm.subf` creates an LLVM `fneg` of the RHS and then delegates to the same add lowering helper, so subtraction lowering is intentionally expressed as add-with-negated-RHS.
5. `nvvm.fma` delegates all LLVM IR emission to `NVVM::FmaOp::lowerFmaToLLVMIR(...)`.
6. `nvvm.sqrt` and `nvvm.tensormap.replace` inherit intrinsic-lowering behavior from their base classes, with custom verification enabled in this chunk.
7. `NVVM_TargetAttr` inline helper methods perform simple dictionary lookups; its declared `verifyTarget(Operation *gpuModule)` is external to the chunk.

There is no imperative parser or verifier body in this range, only TableGen declarations that generate C++ classes and dispatch into external implementations.

## State And Data Model

The state represented here is the schema state for the NVVM dialect:

- Attribute state includes enum numeric values and mnemonic spellings. These values become part of generated C++ enums and textual MLIR assembly.
- Operand/result state defines MLIR operation interfaces for tensor-core MMA, arithmetic, square root, and tensormap mutation.
- Default attribute state is significant: collector ops default to `DISCARD`, weight-stationary B buffer defaults to `B0`, block scale defaults to `DEFAULT`, arithmetic `sat` defaults to `NONE`, `ftz` defaults to `false`, and `#nvvm.target` parameters decay to CUDA/NVPTX defaults.
- Architecture-gating traits encode target availability for tcgen05, tensormap, and target verification workflows.
- `NVVM_TargetAttr` carries compilation configuration state for GPU modules, including flags that later code can query for fast math, FTZ, and ptxas command options.

The chunk does not define mutable runtime state. Operations such as `tcgen05.mma*` and `tensormap.replace` model side effects at the target instruction level, but their memory effects or side-effect interfaces are inherited or implemented outside this line range.

## Dependencies

This chunk depends on earlier definitions in the same TableGen file and adjacent MLIR/LLVM infrastructure:

- `NVVM_Op`, `NVVM_VoidIntrinsicOp`, `NVVM_SingleResultIntrinsicOp`, `NVVM_F32UnaryApproxOp`, and `NVVM_Attr` base classes are defined earlier.
- Type constraints such as `LLVM_PointerTensor`, `LLVM_PointerGlobal`, `LLVM_PointerShared`, `I1`, `I32`, `I64`, `F16`, `BF16`, `F32`, `F64`, `VectorOfLengthAndType`, and `FixedVectorOfLengthAndType` are imported or defined outside this chunk.
- `Tcgen05MMAKind*` enum cases and `CTAGroupKindAttr` are defined before this range.
- `SaturationModeAttr`, `SaturationModeNone`, `SaturationModeSat`, `FPRoundingModeAttr`, and the individual rounding enum cases are defined before this range.
- Architecture traits `NVVMRequiresSMf` and `NVVMRequiresSMaOrSMf`, intrinsic helpers such as `createIntrinsicCall`, and translation types `LLVM::ModuleTranslation` and `llvm::IRBuilderBase` are external to this chunk.
- Custom verifiers, canonicalizers, target verification, and most intrinsic-selection helpers are declared here but implemented in generated or C++ source files outside this TableGen slice.

## Risks And Edge Cases

- The chunk starts inside the `Tcgen05MMAKindAttr` description, so a chunk-local reader misses the enum case definitions and the first part of the supported-kind table.
- Several textual descriptions contain small inconsistencies or likely typos, such as stray backticks in tcgen05 block-scale and weight-stationary formulas, and `tcgen05.mma.sp.block_scale` saying one branch applies "if `enableInputD` is specified" while other ops use `enableInputD` false/otherwise wording.
- The optional `disableOutputLane` mask accepts two vector lengths; the description ties length to `ctaGroup`, but the declarative type constraint alone does not enforce that mapping. The custom verifier must do so.
- `scaleInputD` is documented as an immediate with valid range `[0, 15]`, but the TableGen type is only `Optional<I64>`. Range/immediacy enforcement must be in the verifier or lowering.
- `matrixA` can be either a tensor pointer or an `i64` descriptor. The legality of `aShift`, sparse metadata, and descriptor forms depends on verifier/lowering logic not visible here.
- Weight-stationary tcgen05 ops declare no `hasVerifier` in this chunk, unlike the dense and block-scale variants. If verifier logic exists elsewhere, it is not connected visibly here; if it does not, constraints such as `zeroColMask` and kind legality may rely only on types and lowering failures.
- `TensormapReplaceOp` allows both `new_value` and `new_value_attr` to be optional at the declarative level. The verifier must enforce exactly the valid replacement form for each field.
- `TensormapReplaceOp` confines `ord` to 1 through 5, but the description says it is required only for dimension/stride fields. Field-specific ord presence and integer width checks are not expressible in this record alone.
- `NVVM_TargetAttr::getCmdOptions()` calls `getFlags().getNamed("ptxas-cmd-options")` without the null guard used by `hasFlag`. Callers should avoid invoking it unless `hasCmdOptions()` is true or the generated optional/dictionary accessor is known to tolerate absence.
- Enum numeric values and mnemonic strings are ABI/textual-IR sensitive. Reordering or renaming any enum case would affect generated C++ APIs and MLIR assembly compatibility.

## Unresolved Cross-Chunk References

- Full `Tcgen05MMAKind` case definitions and the beginning of `Tcgen05MMAKindAttr` are before line 5923.
- The `tcgen05.mma_smem_desc` op referenced by multiple descriptions is defined earlier in this file, outside this chunk.
- `CTAGroupKindAttr`, target architecture traits, NVVM base op classes, and pointer address-space aliases are defined before this line range.
- Implementations for `getIntrinsicIDAndArgs`, `lowerAddFToLLVMIR`, `lowerFmaToLLVMIR`, operation verifiers, `SubFOp` canonicalization, and `NVVM_TargetAttr::verifyTarget` are not in this chunk.
- The exact LLVM intrinsics selected for tcgen05 MMA, arithmetic, sqrt, and tensormap operations must be resolved from the corresponding MLIR NVVM C++ lowering files and generated intrinsic definitions.
