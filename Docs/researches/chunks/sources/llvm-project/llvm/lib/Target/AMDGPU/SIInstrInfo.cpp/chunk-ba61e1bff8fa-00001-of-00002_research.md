## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp`

This chunk implements much of LLVM AMDGPU `SIInstrInfo`, the target instruction-info layer for Southern Islands/GCN-style AMDGPU codegen. It supplies target hooks for register copies, rematerialization, memory clustering, stack spills/restores, pseudo expansion, branch analysis/insertion, operand legality, instruction verification, and SALU-to-VALU lowering.

Important symbols and configuration:
- `SIInstrInfo::SIInstrInfo(const GCNSubtarget &ST)` wires generated AMDGPU instruction descriptors to `SIRegisterInfo RI`, the subtarget, and scheduler model.
- Hidden options:
  - `amdgpu-s-branch-bits`: debug limit for branch offset range.
  - `amdgpu-fix-16-bit-physreg-copies`: enables special 16/32-bit physical copy repair.
- Register/copy machinery:
  - `copyPhysReg`, `expandSGPRCopy`, `indirectCopyToAGPR`, `reportIllegalCopy`.
  - Handles SGPR/VGPR/AGPR copies, true16 copies, SCC/VCC special cases, GFX908 AGPR indirect copies through temporary VGPRs, and GFX90A direct AGPR moves.
- Memory analysis:
  - `areLoadsFromSameBasePtr`, `getMemOperandsWithOffsetWidth`, `shouldClusterMemOps`, `shouldScheduleLoadsNear`, `areMemAccessesTriviallyDisjoint`.
  - Handles DS, SMRD, MUBUF/MTBUF, image, FLAT memory families and computes base operands, offsets, and widths.
- Spill/restore:
  - `getSGPRSpillSaveOpcode`, `getVGPRSpillSaveOpcode`, `getAVSpillSaveOpcode`, corresponding restore helpers, `storeRegToStackSlot`, `loadRegFromStackSlot`.
  - Selects spill pseudos by register class, size, WWM flag, and MAI/AGPR availability.
- Pseudo expansion:
  - `expandPostRAPseudo` lowers many AMDGPU pseudos and terminator-form pseudos into real instructions or bundles.
  - Covers `S_MOV_*_term`, spill-to-VGPR pseudos, AV/V_MOV 64-bit pseudos, indirect register indexing, PC-relative address pseudos, strict WWM/WQM, `SI_RETURN`, stack-base setup, BF16 packed max pseudo, and others.
- Branch support:
  - `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `insertIndirectBranch`, `isBranchOffsetInRange`.
  - Maps `BranchPredicate` values to SOPP/SOPK branch opcodes and supports long branch expansion via `s_add_pc_i64` or `s_getpc_b64` plus arithmetic.
- Select support:
  - `insertVectorSelect`, `canInsertSelect`, `insertSelect`, `insertEQ`, `insertNE`.
  - Uses `V_CNDMASK_B32`, `S_CSELECT_B32/B64`, and lane-mask constants for EXEC/VCC/SCC predicates.
- Operand folding/legalization:
  - `foldImmediate`, `getConstValDefinedInReg`, `getImmOrMaterializedImm`, `isInlineConstant`, `isImmOperandLegal`, `isOperandLegal`.
  - Includes FMA immediate folding into `V_FMAAK/V_FMAMK/V_MADAK/V_MADMK`, literal/constant-bus checks, subregister immediate extraction, and copy folding.
- Instruction transformation:
  - `convertToThreeAddress` and `convertToThreeAddressImpl` convert two-address MAC/FMAC/MFMA/WMMA forms to three-address forms, updating live variables/intervals.
  - `canShrink`, `buildShrunkInst`, `commuteInstructionImpl`, `findCommutedOpIndices` manage VOP3/VOP2 shrinking and commuting.
- Verification:
  - `verifyInstruction` is a large target-specific verifier for operand count, register classes, SDWA/DPP/image/VOP constant-bus restrictions, SOPK immediates, movrel implicit operands, EXEC implicit reads, SMRD/FLAT/DS restrictions, AGPR load/store constraints, packed FP32 GFX12 rules, and hardware hazards.
- SALU-to-VALU:
  - `getVALUOp` maps many scalar opcodes to vector equivalents, with subtarget-dependent choices for carry behavior and true16/fake16 instruction forms.

Dependencies visible in this chunk are almost entirely LLVM CodeGen and AMDGPU target internals: `MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `LiveVariables`, `LiveIntervals`, `RegScavenger`, `GCNSubtarget`, `SIMachineFunctionInfo`, generated `AMDGPUGenInstrInfo.inc`, and searchable AMDGPU tables.

Integration role: this file is a central backend policy layer. Selection, register allocation, post-RA expansion, branch relaxation, scheduling, verification, and hazard-sensitive lowering all call into this implementation to understand what AMDGPU instructions mean and how illegal or pseudo forms become legal machine code.

Risks and study notes:
- Many paths are subtarget-sensitive; GFX908, GFX90A, GFX10+, GFX11+, GFX12+, true16, MAI, SDWA, DPP, flat scratch, and branch-offset quirks all affect legality.
- Copying between SGPR/VGPR/AGPR is high risk because illegal vector-to-scalar copies are diagnosed or rewritten, and AGPR paths may require scavenged temporaries.
- Memory alias/disjoint logic is conservative and relies on named operands plus memoperands; missing or unusual memoperands often force `false`.
- `expandPostRAPseudo` mutates or erases instructions in place; operand order and implicit operands are critical.
- Constant bus and literal legality are recurring constraints. Folding or commuting operands can silently make an instruction illegal if SGPR/literal counts are not rechecked.
- The verifier is the best map of backend invariants: when studying AMDGPU instruction forms, read `verifyInstruction` alongside TableGen operand definitions.
