## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

This chunk implements PowerPC SelectionDAG lowering combines, address-mode selection helpers, libcall lowering, and selected IR atomic expansion hooks. It is backend code that rewrites generic DAG/IR constructs into PPC-specific nodes, intrinsics, or addressing forms when profitable and legal for the active subtarget.

Important symbols and behavior:

- `combineVectorShift`, `combineSHL`, `combineSRA`, `combineSRL` optimize vector shifts, including splat shift amounts and `shl x, 1` to `add x, x` for legal 64-bit vector cases.
- `combineADDToADDZE` rewrites `add X, zext(setcc Z, C)` into carry-producing/add-with-carry forms for PPC64 when constants fit signed 16-bit negated immediate constraints.
- `combineADDToMAT_PCREL_ADDR` folds constant adds into `PPCISD::MAT_PCREL_ADDR` global-address offsets when PC-relative calls are enabled and the final offset fits signed 34 bits.
- `combineADDToSUB` rewrites vector add-by-one into subtracting an all-ones vector when VSX is available.
- `combineTRUNCATE` avoids store/reload sequences for extracting halves of `f128` bitcasts by bitcasting to `v2i64` and extracting the correct endian-dependent lane.
- `combineMUL` replaces multiplication by constants near powers of two with shift/add/sub sequences, gated by CPU directive and size/profitability.
- `combineFMALike` toggles between FMA-like opcodes when operands can be cheaply negated, requiring legal FMA and `nsz` semantics.
- Tail-call and compare-mask hooks include `mayBeEmittedAsTailCall` and `isMaskAndCmp0FoldingBeneficial`.

Addressing-mode logic is a major integration point:

- `computeFlagsForAddressComputation`, `computeMOFlags`, and `getAddrModeForFlags` classify memory operands using `PPC::MOF_*` flags.
- Subtarget flags distinguish pre-P9/P9/P10/SPE behavior.
- Address forms include D-Form, DS-Form, DQ-Form, Prefix D-Form, PC-relative, and X-Form.
- `SelectOptimalAddrMode` converts those classifications into `Base`/`Disp` DAG operands, including frame-index fixups, 16-bit/34-bit immediates, `@lo` relocations, constant-address materialization, and PC-relative handling.
- `SelectForceXFormMode` forces indexed addressing for cases where folding an add is undesirable or impossible.

Libcall lowering in this chunk targets IBM MASS-style scalar math entries:

- `lowerToLibCall` builds a `TargetLowering::CallLoweringInfo`, handles argument/result extension, and preserves possible tail-call lowering.
- `lowerLibCallBase` gates conversion on `PPCGenScalarMASSEntries`, approximate-function flags, and finite/no-NaN/no-inf/no-signed-zero safety.
- `lowerPow`, `lowerSin`, `lowerCos`, `lowerLog`, `lowerLog10`, and `lowerExp` select finite or non-finite MASS names for `f32`/`f64`.

Atomic expansion hooks:

- `shouldInlineQuadwordAtomics` requires PPC64 plus quadword atomics.
- `shouldExpandAtomicRMWInIR` and `shouldExpandAtomicCmpXchgInIR` select masked intrinsics or compare-exchange/LLSC strategies.
- `emitMaskedAtomicRMWIntrinsic` and `emitMaskedAtomicCmpXchgIntrinsic` split `i128` values into low/high `i64` halves and call PPC-specific intrinsics, then reconstruct an `i128`.

Other visible helpers:

- `splitValueIntoRegisterParts` handles small integer scalar values split into `f64` register parts through zero-extension and bitcast.
- `hasMultipleConditionRegisters` reflects CR-bit usage.
- `isShuffleMaskLegal` rejects `i1` vector shuffle masks because those vectors are reserved for MMA/DM.
- `DAGCombineBitcast` and `GenerateVBPERM` optimize bit extraction from truncated vector masks using `ppc_altivec_vbpermq`, with endian-sensitive bit index construction.

Dependencies are almost entirely LLVM backend infrastructure: `SelectionDAG`, `DAGCombinerInfo`, `SDNode`/`SDValue`, `EVT`/`MVT`, `MachineFrameInfo`, `IRBuilderBase`, LLVM IR atomic instructions, PPC subtarget feature queries, PPC target opcodes, PPC intrinsics, and target memory operand/addressing flags.

Risks and details worth studying:

- Many transforms are legality- and subtarget-sensitive; missing a guard can create illegal DAG nodes or select instructions unavailable on older CPUs.
- Endianness affects constant splat detection, `f128` half extraction, and `vbpermq` bit index layout.
- Address-mode flag computation is dense and order-sensitive; changing flags can alter instruction selection broadly.
- Carry-based `ADDZE` transforms depend on one-use checks, condition-code shape, carry type (`i1` vs `i32`), and signed-immediate limits.
- Atomic `i128` lowering assumes quadword support and manually splits/reassembles halves, so ordering fences and intrinsic ABI shape are critical.
- MASS libcall lowering relies on fast-math-style flags; using finite variants without the required flags would be semantically unsafe.
