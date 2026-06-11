## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp`

Partial view of AArch64 SelectionDAG instruction selection. This chunk maps legalized AArch64-specific DAG nodes and intrinsics to concrete NEON/SVE/SME machine opcodes, then defines helper matchers used by tablegen patterns or selector code.

Purpose:
- Selects NEON structured loads/stores, lane loads/stores, duplicate loads, and post-indexed variants for `LD1/LD2/LD3/LD4` and `ST1/ST2/ST3/ST4`.
- Handles SVE structured stores such as `aarch64_sve_st2`, `st3`, `st4`, and quad variants `st2q/st3q/st4q`.
- Provides addressing-mode recognizers for SVE indexed memory and SVE register-register scaled addressing.
- Adds late DAG preprocessing for selected AArch64 patterns before final instruction selection.

Important symbols and behavior:
- `SelectStore`, `SelectStoreLane`, `SelectPredicatedStore`, `SelectPostLoad`, `SelectPostStore`, `SelectPostLoadLane`, and `SelectPostStoreLane` are invoked with vector counts and target opcodes.
- NEON vector type dispatch is explicit through `MVT`, including integer, FP, FP16, and BF16 vector forms.
- Some single-lane 64-bit structured forms map to `LD1*/ST1*` opcodes even under `LD2/LD3/LD4` or `ST2/ST3/ST4` handling, e.g. `v1i64/v1f64`.
- `getPackedVectorTypeFromPredicateType()` converts scalable predicate types like `nxv16i1`, `nxv8i1`, `nxv4i1`, `nxv2i1` into packed scalable integer vector memory types, scaled by `NumVec`.
- `getMemVTFromNode()` extracts memory value type from `MemIntrinsicSDNode`, `MemSDNode`, selected AArch64 custom ISD nodes, and specific SVE/SME intrinsics.
- `SelectAddrModeIndexedSVE<Min, Max>()` recognizes base plus VL-scaled immediate addressing, including scalable stack frame indexes.
- `SelectSVERegRegAddrMode()` recognizes `base + offset`, `base + imm`, or `base + (reg << scale)` forms.
- `SelectAllActivePredicate()` delegates to `AArch64TargetLowering::isAllActivePredicate`.
- `SelectAnyPredicate()` accepts scalable vector predicates with `i1` element type.
- `SelectSMETileSlice()` matches SME tile slice offsets as immediate scaled offsets or register-plus-offset.
- `SelectCmpBranchUImm6Operand()` conservatively matches compare-branch immediates in a range that remains legal if branch conditions are later inverted.
- `SelectCmpBranchExtOperand<MatchCBB>()` matches byte/halfword zero/sign-extend forms for compare-branch pseudos.
- `tryFoldCselToFMaxMin()` folds certain scalar floating `FCMP` + `CSEL` patterns into `FMAXNM`/`FMINNM` machine nodes.
- `PreprocessISelDAG()` applies late transformations for `SCALAR_TO_VECTOR` bitcast hints and `AArch64ISD::CSEL` folding, then removes dead nodes if changed.

Dependencies:
- LLVM SelectionDAG APIs: `SDNode`, `SDValue`, `SelectionDAGISel`, `CurDAG`, `MemSDNode`, `LoadSDNode`, `StoreSDNode`, masked memory nodes, `ConstantSDNode`, `ConstantFPSDNode`.
- AArch64 target namespaces and constants: `AArch64ISD`, `AArch64`, `AArch64CC`, `AArch64_AM`, `AArch64TargetLowering`.
- Type infrastructure: `EVT`, `MVT`, `ElementCount`, `TypeSize`, `LLVMContext`.
- Frame/layout information: `DataLayout`, `MachineFrameInfo`, scalable stack IDs.
- Intrinsic IDs from `Intrinsic::aarch64_*`.

Integration role:
- This is backend instruction-selection glue between AArch64 lowering/custom DAG nodes and final machine instructions.
- It complements TableGen-generated selection via `SelectCode(Node)` fallback.
- The helper matchers are likely referenced by AArch64 instruction patterns to validate addressing modes, predicates, tile slices, immediates, and extension operands.
- `createAArch64ISelDag()` constructs the legacy DAG-to-DAG selector pass for the AArch64 target.

Risks:
- Large explicit type-to-opcode tables are easy to desynchronize when adding new vector element types or new intrinsics.
- Operand indices in `getMemVTFromNode()` for intrinsics are fragile; incorrect indices would infer wrong memory types for SVE addressing selection.
- SVE indexed addressing depends on `MemVT.getSizeInBits().getKnownMinValue()` and VL scaling; wrong memory type inference can silently reject valid addressing modes or select invalid offsets.
- `tryFoldCselToFMaxMin()` is semantics-sensitive: it guards against NaN, signaling NaN, and signed-zero issues, but any expansion of conditions must preserve those exact FP semantics.
- `SelectCmpBranchUImm6Operand()` intentionally rejects some otherwise legal immediates to tolerate later branch reversal; relaxing it could introduce illegal pseudo lowering cases.

Study notes:
- Read this chunk as late, target-specific pattern recognition rather than generic optimization.
- The repeated NEON cases encode the architectural distinction between element width, vector register size, number of structured registers, and post-indexed forms.
- SVE memory addressing selection needs the memory type because offsets are scaled by the accessed vector size, not just by scalar element size.
- `PreprocessISelDAG()` is used here for transformations that are too late-sensitive for DAGCombine, especially the `FCMP`/`CSEL` to `FMAXNM/FMINNM` fold.
