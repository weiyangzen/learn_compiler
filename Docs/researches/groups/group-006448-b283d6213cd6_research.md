## `sources/llvm-project/llvm/lib/Target/AMDGPU/FLATInstructions.td`

- Purpose: this is the AMDGPU backend’s main TableGen spec for FLAT-family memory instructions: flat, global, scratch, LDS-transfer, prefetch, async LDS, tensor, and atomics. It defines both pseudo instructions used during selection/scheduling and the final per-generation encodings.
- Important symbols/config:
  - Address-selection `ComplexPattern`s at the top (`FlatOffset`, `GlobalOffset`, `ScratchOffset`, `GlobalSAddr*`, `ScratchSAddr`, `ScratchSVAddr`) are the selection hooks from DAG/GISel address forms into instruction operands.
  - `FLAT_Pseudo` is the semantic base class. It carries operand layout, memory effects, cache/control flags (`glc`, `dlc`, `sccb`, `cpol`-related support), address-mode capabilities (`has_saddr`, `has_vaddr`, `has_sve`), subtarget predicates, and counter behavior (`VM_CNT`, `LGKM_CNT`, `ASYNC_CNT`).
  - `FLAT_Real` and `VFLAT_Real` are the concrete encoders for 64-bit and 96-bit formats. `VFLAT_Real` is the newer wide encoding used by GFX12+.
  - Reusable multiclasses generate families of loads/stores/atomics: `FLAT_Flat_Load_Pseudo`, `FLAT_Global_Load_Pseudo`, `FLAT_Scratch_Load_Pseudo`, `FLAT_Atomic_Pseudo`, and their `_t16`, `_LDS`, `_AddTid`, `_Prefetch`, `_Tensor` variants.
  - `True16D16Table` and the final `GenericTable` definition create a helper table mapping true-16 instructions to their D16 hi/lo helpers.
- Dependencies/integration:
  - Built on target-wide TableGen infrastructure such as `InstSI`, `SIMCInstr`, `Enc64`, `Enc96`, `GCNPat`, named operands, register classes (`VGPROp_*`, `AVLdSt_*`, `SReg_*`), and many AMDGPU subtarget predicates (`HasFlatAddressSpace`, `HasFlatGlobalInsts`, `HasFlatScratchInsts`, `HasVmemPrefInsts`, `isGFX12Plus`, etc.).
  - The large “Patterns” section is the bridge from IR/legalized SelectionDAG nodes and AMDGPU intrinsics to these pseudo ops, including address-space-specific lowering and AddedComplexity tuning.
  - The per-generation sections (`CI`, `VI`, `GFX10`, `GFX11`, `GFX12`, `GFX1250`, `GFX13`) bind the abstract pseudos to exact opcodes, encoding families, assembler predicates, decoder namespaces, and mnemonic aliases.
- Risks:
  - This file duplicates the same logical ops across many generations and addressing modes; a change to one family can easily miss SADDR, RTN, AGPR, true16, LDS, or scratch variants.
  - Encoding details vary subtly by generation: `saddr` disabled encoding, `sve`/`lds` bit placement, `cpol` layout, segment bits, and 64-bit vs 96-bit encodings. These are easy regression points.
  - Pattern complexity ordering is doing real selection work. Small `AddedComplexity` or predicate mistakes could silently steer selection toward the wrong flat/global/scratch form.
  - GFX11+/GFX12+ introduce canonical mnemonic renames and aliases; assembler/disassembler compatibility depends on these staying consistent.
- Study notes:
  - Read in layers: `FLAT_Pseudo`/`FLAT_Real` first, then the load/store/atomic multiclasses, then the instantiated `defm`s, then the pattern classes, then generation-specific encodings.
  - The file models three distinct axes at once: semantic op family, address form (flat/global/scratch/SADDR/SVS/ST), and hardware generation. Keeping those axes separate helps navigation.
  - GFX12+ is the architectural pivot: `VFLAT_Real` moves these ops to the 96-bit VFLAT encoding and adds newer operations like block ops, conditional-sub atomics, invalidate/writeback, transpose loads, and async LDS traffic.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNCreateVOPD.cpp`

- Purpose: a machine pass that fuses adjacent VALU instructions into a single VOPD instruction on hardware that supports dual-issue VOPD, restricted here to wave32.
- Important symbols/config:
  - `GCNCreateVOPD::VOPDCombineInfo` stores the two source instructions plus whether the pair uses the VOPD3 form.
  - `run(MachineFunction&)` scans each block for adjacent non-debug instruction pairs and calls `tryMatchVOPDPair`; matches are queued before rewriting.
  - `doReplace` computes the final opcode via `AMDGPU::getVOPDOpcode`, `getVOPDFull`, and encoding-family lookup, then builds the combined instruction, copies dst/src operands in component order, adds per-source modifiers, handles VOPD3-specific fields, fixes implicit operands, and erases the originals.
  - Special case: `V_CNDMASK_B32_e32` in VOPD3 form gets an added `VCC_LO` operand.
- Dependencies/integration:
  - Depends on `GCNVOPDUtils.h` for pairing/mapping logic, `SIInstrInfo` for operand queries and legality, and AMDGPU base-info helpers for encoding-family/opcode tables.
  - The header comment notes it expects `shouldCombineVOPD` in the post-RA scheduler to place candidates back-to-back; this pass is the final materialization step.
  - Exposes both legacy and new pass-manager entry points; preserves CFG only.
- Risks:
  - Fusion is adjacency-based. Any scheduling change that separates a legal pair prevents formation.
  - Candidate collection happens before mutation, which avoids iterator invalidation but assumes the queued `MachineInstr*` remain valid until replacement.
  - Correctness depends on table-driven operand ordering from `getVOPDInstInfo`; mismatches there would build malformed fused instructions.
  - Limited scope: no attempt to search beyond immediate neighbors, no wave64 support, and only pairs recognized by `tryMatchVOPDPair`.
- Study notes:
  - Read `run` first to see pass placement/selection, then `doReplace` to understand how two component instructions are serialized into one MC-level VOPD form.
  - The pass is mostly a thin table-driven assembler/rebuilder layer; legality and pairing intelligence live in shared VOPD utilities.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNDPPCombine.cpp`

- Purpose: a machine optimization pass that folds `V_MOV_*_dpp` lane-permute moves into DPP-capable VALU users so the DPP transform becomes an operand modifier instead of a standalone instruction. If every use cannot be rewritten, it rolls the whole sequence back.
- Important symbols/config:
  - `combineDPPMov` is the main driver. It validates the DPP move, checks EXEC stability, inspects `row_mask`/`bank_mask`/`bound_ctrl`, computes whether bound-control-zero can be preserved (`CombBCZ`), walks all uses, and either rewrites all of them or aborts.
  - `getOldOpndValue` traces the `old` operand back through simple defs (`IMPLICIT_DEF`, `COPY`, `V_MOV_B32/B64`) to distinguish undef, immediate identity values, or non-combinable values.
  - `isShrinkable` allows a VOP3 use to be shrunk to its e32 form before forming DPP, but only when modifiers are default-safe and no live `sdst` users would be lost.
  - `getDPPOp` chooses the DPP opcode, preferring DPP32 or a shrink target, then falling back to VOP3DPP/DPP64 when supported.
  - `createDPPInst` does the actual reconstruction of the destination, old/src operands, modifiers, op_sel constraints, clamp/omod/byte_sel/bitop3 fields, DPP control fields, and legality checks.
  - `isIdentityValue` encodes the algebraic identity constants required when reusing `src1` as the “old” value for non-BCZ combines.
- Dependencies/integration:
  - Uses `SIInstrInfo`, `MachineRegisterInfo`, subtarget feature checks (`hasDPP`, `hasVOP3DPP`, `hasDPALU_DPP`), legality helpers like `isOperandLegal`, and AMDGPU-specific analysis utilities such as `execMayBeModifiedBeforeAnyUse`.
  - The pass requires SSA (`getRequiredProperties`) and preserves CFG. It has both legacy and new PM wrappers.
  - For unsupported 64-bit DPP cases, it falls back to `expandMovDPP64` and then tries to combine the split pieces.
- Risks:
  - All-or-nothing semantics are deliberate: one bad use causes rollback of all speculative rewritten instructions.
  - The pass is conservative around EXEC changes, physical registers, duplicate same-instruction uses, non-default modifiers, `op_sel`/`op_sel_hi`, and unsupported DPP controls. That protects correctness but can reduce coverage.
  - `REG_SEQUENCE` forwarding and subregister handling are subtle; mis-tracking subregs or register classes would create illegal combined instructions.
  - The legality check happens after building the candidate instruction, which works but shows the API is not ideal and makes the failure path more delicate.
- Study notes:
  - The file header gives the key combining rules; then map them to the `CombBCZ` and identity-value branches in `combineDPPMov`.
  - The two `createDPPInst` overloads separate policy from instruction construction: one decides how to map the old value, the other serializes the final operand list.
  - Reverse BB traversal matters because the pass rewrites use chains rooted at a DPP move and may erase multiple instructions.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNDPPCombine.h`

- Purpose: declaration for the new-pass-manager form of the DPP combine pass.
- Important symbols/config:
  - `GCNDPPCombinePass` derives from `OptionalPassInfoMixin`.
  - `run(MachineFunction&, MachineFunctionAnalysisManager&)` is the pass entry point.
  - `getRequiredProperties()` requires `MachineFunctionProperties().setIsSSA()`.
- Dependencies/integration:
  - Includes only `MachinePassManager.h`; implementation lives in `GCNDPPCombine.cpp`.
  - This is the public hook used by the AMDGPU pass pipeline when running the new PM.
- Risks:
  - Minimal on its own; the main integration constraint is the SSA requirement, which must remain consistent with the implementation’s assumptions.
- Study notes:
  - This header is intentionally thin; all meaningful combine logic is in the `.cpp`.
