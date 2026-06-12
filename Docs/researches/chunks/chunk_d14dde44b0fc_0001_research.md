# Chunk Research: chunk_d14dde44b0fc_0001

Source: `sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMOps.td`  
Line range: 1-5922

## Scope

This chunk contains the beginning and most of the body of the MLIR NVVM dialect operation TableGen file. It defines common NVVM operation/attribute base classes, NVVM memory-space and memory-order attributes, special-register ops, synchronization/barrier/fence ops, inline PTX support, cp.async and TMA ops, conversion ops, WMMA/MMA/WGMMA op families, cluster launch control ops, dot-accumulate ops, and the beginning of tcgen05 MMA kind attributes. The source file continues beyond this chunk; this report intentionally stops at line 5922.

## APIs And Definitions

The chunk starts by including dialect, enum, type, interface, and trait TableGen dependencies for GPU compilation attributes, LLVM/NVVM dialect base definitions, PTX builder support, memory-space interfaces, integer range inference, type inference, and side-effect interfaces. It then defines pointer type constraints for NVVM address spaces 0, 1, 3, 4, 5, 6, and 7: generic, global, shared, constant, local, tensor, and shared cluster.

Core base APIs are:

- `NVVM_Op`, the dialect-specific op base over `LLVM_OpBase<NVVM_Dialect, ...>`.
- `NVVM_PTXBuilder_Op`, which adds `BasicPtxBuilderOpInterface`.
- `NVVM_Attr`, the dialect-specific attribute base.
- `NVVM_IntrOp`, `NVVM_IntrinsicLoweringOp`, `NVVM_VoidIntrinsicOp`, and `NVVM_SingleResultIntrinsicOp`, which centralize naming and lowering to LLVM/NVVM intrinsics.
- `NVVM_F32UnaryApproxOp`, used by approximate f32 unary math ops with optional `ftz`.

Attribute APIs defined in this chunk include cache eviction priority, memory space, memory scope, shared-space kind, memory order, reduction kind, barrier reduction, proxy kind, shuffle/vote/match kinds, permute modes, cache modifiers, MMA/WGMMA/tcgen05 enum attributes, TMA load/store/reduction modes, CTA group kind, prefetch cache level, cluster launch query type, dot accumulate signedness, and custom structured attributes such as `NVVM_MMAShapeAttr` and `LdStMatrixShapeAttr`.

Special register APIs define pure and range-inferable register reads for lane, warp, SM, grid, thread, block, cluster, shared-memory size, lane masks, clocks, global timer, and envreg registers. Range-aware special-register ops accept an optional `LLVM_ConstantRangeAttr`, implement `InferIntRangeInterface`, import/export LLVM range metadata, and verify the constant range.

Major operation families in this chunk:

- Inline PTX: `nvvm.inline_ptx`, with read-only/read-write/write-only operands, optional predicate, PTX string, PTX builder interface, and `getAsmValues` extension point.
- Approximate math and scalar intrinsics: reciprocal approximation, sin/cos/log2/ex2, rsqrt, nanosleep, performance monitor event.
- Mbarrier and barrier synchronization: init/inval/expect-tx/complete-tx/arrive variants, wait/test/try-wait variants, CTA barrier, barrier arrive, cluster arrive/wait, membar, and fence variants.
- Warp communication: shuffle, vote, warp sync, elect sync, match sync, and permute.
- Async copy: `cp.async.shared.global`, commit/wait, cp.async mbarrier arrive, bulk cp.async commit/wait, global/shared/shared-cluster bulk copies, tensor copies, prefetch, and tensor reduction.
- Conversion ops: TF32, f4/f6/f8 packed conversions, S2F6 conversions, stochastic rounding conversions, and reverse packed-to-fp conversions.
- Matrix ops: WMMA load/store/mma, ldmatrix/stmatrix/movmatrix, `mma.sync`, sparse `mma.sp.sync`, dense/sparse block-scale MMA, WGMMA fence/commit/wait/mma async.
- Control/misc ops: grid dependency control, mapa, bulk shared store, exit, breakpoint.
- tcgen05 ops up to the chunk boundary: tensor memory alloc/dealloc/relinquish/fence/wait/commit/shift, cp, shared-memory descriptor creation, tensor memory load/load-reduce/store, and the beginning of tcgen05 MMA kind attributes.

## Control Flow And Lowering

Most ops encode lowering through TableGen `llvmBuilder` snippets. The dominant pattern is to compute an LLVM intrinsic ID, build translated arguments, and call `createIntrinsicCall`. For simple wrappers, the intrinsic ID is fixed. For configurable ops, helper methods generated or declared in TableGen choose the correct intrinsic based on operands, attributes, address spaces, shapes, or optional flags.

Control decisions are primarily attribute driven:

- Predicated PTX-builder ops such as `mbarrier.init`, `mbarrier.arrive.expect_tx`, TMA tensor copies, and prefetch can choose between intrinsic lowering and inline PTX formatting through `hasIntrinsic()`.
- Fence, memory barrier, proxy, grid dependency, tcgen05 fence/wait/shift, and setmaxregister ops switch over enum attributes to select intrinsic IDs.
- Result-shape-dependent tcgen05 load/store ops compute vector length from the LLVM result or operand type and use `getTcgen05LdIntrinsicID` / `getTcgen05StIntrinsicID`; invalid signatures fatal-error during lowering after verification should have prevented them.
- WMMA/MMA helper TableGen classes synthesize C++ `if` chains mapping `(m,n,k, layout, element type, saturation, sparsity, block-scale format)` to exact LLVM intrinsic enum values.
- Ops returning multi-value LLVM intrinsics, such as elect sync and tcgen05 load-reduce, extract tuple elements with `CreateExtractValue`.

Parsing/printing behavior is mostly declarative through `assemblyFormat`. Some complex matrix ops use custom assembly formats, especially `nvvm.mma.sync`, `nvvm.mma.sp.sync`, and block-scale variants, because they group variadic operands as matrix A/B/C, metadata, selectors, and scale operands.

## State And Invariants

The chunk models many hardware-visible state machines and memory ordering contracts:

- Mbarrier state: current phase, expected arrival count, pending arrival count, and transaction count. Arrive/drop/expect/complete/wait ops mutate or query that state, with scope and relaxed attributes controlling memory synchronization semantics.
- CTA and cluster barrier state: barrier IDs, number of participating threads, reduction predicate/results, and cluster aligned/relaxed behavior.
- Memory ordering state: memory scopes, memory orders, proxy kinds, shared-space qualifiers, and special sync-restrict/proxy rules.
- Async copy state: cp.async groups, cp.async.bulk groups, TMA mbarriers, completion tracking, multicast masks, and L2 cache hints.
- Matrix operation state: matrix shapes, layouts, fragment kinds, accumulator/result types, sparse metadata, ordered metadata, block scale kind, scale vector size, scale format, and operand/result struct types.
- Tensor memory state for tcgen05: allocation/deallocation permissions, tensor memory addresses, CTA groups, async operation commit/wait state, load/store shapes, pack/unpack modes, and shared-memory descriptor bit fields.

Important invariants are expressed through type constraints, traits, optional/default-valued attributes, custom verifiers, and generated helper methods:

- Address-space constraints distinguish generic/global/shared/shared-cluster/tensor pointers and encode undefined behavior when a generic pointer must actually refer to shared/global memory.
- `AttrSizedOperandSegments` is used whenever variadic and optional operands coexist and segment sizes must survive parsing/lowering.
- `AllTypesMatch`, `SameOperandsAndResultType`, `InferTypeOpAdaptor`, and custom predicates enforce result/operand compatibility.
- Many ops have `hasVerifier = 1`, so semantic checks live in generated C++ definitions outside this TableGen chunk.
- Architecture gating uses `NVVMRequiresSM`, `NVVMRequiresSMa`, `NVVMRequiresSMf`, and `NVVMRequiresSMaOrSMf`.

## Dependencies

This chunk depends on definitions from the included TableGen files for:

- `NVVM_Dialect`, enum helpers, memory-space traits, and architecture requirement traits.
- LLVM dialect operation/type bases, pointer type constraints, LLVM constant range attributes, and LLVM module translation support.
- PTX builder interface types, `PtxPredicate`, `PTXRegisterMod`, and `BasicPtxBuilderOpInterface`.
- MLIR attribute constraint utilities such as `ConfinedAttr`, `EnumAttrIsOneOf`, `EnumAttrIsNoneOf`, `IntMinValue`, and `TypeAttrOf`.
- Type and inference interfaces such as `InferIntRangeInterface`, `InferTypeOpAdaptor`, and side-effect interfaces.

Several declared helpers are implemented outside this file, most likely in NVVM dialect C++ sources. Visible examples include `getIntrinsicIDAndArgs` methods for many ops, `getReduxIntrinsicId`, `getMembarIntrinsicID`, `getFenceProxyID`, `getUnidirectionalFenceProxyID`, `getShflIntrinsicId`, `getVoteSyncIntrinsicId`, `getMatchSyncIntrinsicId`, `getStBulkIntrinsicId`, `getLdMatrixIntrinsicId`, `getStMatrixIntrinsicId`, `getTcgen05LdIntrinsicID`, `getTcgen05StIntrinsicID`, range inference helpers, and verifier methods.

The generated lowering snippets also depend on LLVM intrinsic enum names matching TableGen-generated strings. The WMMA/MMA/block-scale mapping classes explicitly state that they mirror `IntrinsicsNVVM.td`, so drift between these two TableGen sources is a key dependency.

## Risks

- This is a large TableGen file with many generated C++ string fragments. Small naming drift between MLIR NVVM op attributes and LLVM intrinsic enum names can silently generate invalid mappings that return `0` or `not_intrinsic` until verification/lowering catches them.
- Several ops mention undefined behavior for mismatched generic address spaces, barrier participation, mbarrier validity, or warp/cluster convergence. The TableGen type system can only partially enforce these constraints.
- Many semantic checks are delegated to external verifiers. This chunk alone does not show exactly which combinations are rejected, so behavior depends on C++ implementations outside the line range.
- Optional predicates create dual lowering paths. Intrinsic and inline PTX paths must stay semantically equivalent for operations such as mbarrier and TMA tensor copies.
- Matrix operation support is encoded through dense TableGen combinatorics. Adding or changing one shape/type/layout requires careful updates across `NVVM_MMA_OPS`, support predicates, intrinsic name builders, verifiers, parsers, and LLVM intrinsic definitions.
- Some architecture requirements look uneven in this chunk, for example only selected cluster special-register ops carry explicit `NVVMRequiresSM<90>` even though nearby cluster registers are related. This may be intentional or covered elsewhere, but it is a cross-check point.
- Fatal errors in tcgen05 load/store lowering for unknown intrinsic signatures indicate verifier coverage is expected to be complete. If verifier logic lags new shapes, invalid IR could reach a fatal lowering path.
- The chunk boundary cuts into `Tcgen05MMAKindAttr`; later collector attributes and tcgen05 MMA op definitions are outside this report. Any interpretation of tcgen05 MMA APIs here is incomplete.

## Unresolved Cross-Chunk References

- Lines after 5922 continue the tcgen05 MMA kind documentation and define collector attributes, tcgen05 MMA ops, SIMT floating arithmetic ops, sqrt ops, tensormap attributes/ops, and target attributes. Those later definitions are not covered here.
- Custom verifier and parser/printer implementations for ops marked `hasVerifier` or `hasCustomAssemblyFormat` are external to this TableGen chunk.
- Helper functions declared in `extraClassDeclaration` and referenced in `llvmBuilder` snippets are not defined here.
- The exact LLVM intrinsic universe is defined in LLVM NVVM intrinsic TableGen files outside this chunk; generated intrinsic IDs here must remain synchronized with that source.
- Documentation references to PTX ISA describe hardware behavior but are not authoritative for verifier coverage in this file.
