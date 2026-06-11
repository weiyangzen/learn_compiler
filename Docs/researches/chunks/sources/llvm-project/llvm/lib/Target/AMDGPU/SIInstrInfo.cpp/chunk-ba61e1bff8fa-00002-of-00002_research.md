## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp`

Partial chunk covers AMDGPU `SIInstrInfo` backend logic for operand legalization, SALU-to-VALU lowering, waterfall loop construction, instruction sizing/encoding, memory-offset legality, uniformity analysis, and scheduling/prologue helpers.

**Purpose:**  
This section implements core AMDGPU machine-instruction rewriting after instruction selection. It legalizes operands that must be SGPRs, creates waterfall loops when per-lane VGPR values must feed scalar operands, lowers scalar instructions to vector equivalents, splits unsupported scalar 64-bit operations, and provides target hooks used by scheduling, register allocation, MIR serialization, instruction encoding, and compare optimization.

**Important symbols and behavior:**

- `generateWaterFallLoop(...)` splits a machine basic block into loop/body/remainder blocks, saves/restores `EXEC`, optionally saves/restores `SCC`, updates dominators, and calls `emitLoadScalarOpsFromVGPRLoop` so VGPR scalar operands are iterated lane-value by lane-value as SGPRs.
- `extractRsrcPtr(...)` extracts a pointer from a VGPR resource descriptor and builds a zero/default SGPR resource descriptor using `getDefaultRsrcDataFormat()`.
- `SIInstrInfo::legalizeOperands(...)` is a central dispatcher for operand legality:
  - handles VOP2/VOP3/SMRD/FLAT legalization;
  - normalizes `PHI`, `REG_SEQUENCE`, `INSERT_SUBREG`;
  - converts VGPR scalar operands with `V_READFIRSTLANE_B32`;
  - waterfalls image, MUBUF/MTBUF, shader resource, sampler, call, and `soffset` operands when scalar form is required.
- `SIInstrInfo::moveToVALU(...)` and `moveToVALUImpl(...)` drive conversion of scalar instructions or SGPR-producing copies into VALU-compatible forms.
- `legalizeOperandsVALUt16(...)` handles real true-16 register-size mismatches by adding `lo16` subregs or creating `REG_SEQUENCE` values.
- Scalar lowering helpers include:
  - `lowerSelect`
  - `lowerScalarAbs`
  - `lowerScalarAbsDiff`
  - `lowerScalarXnor`
  - `splitScalarNotBinop`
  - `splitScalarBinOpN2`
  - `splitScalar64BitUnaryOp`
  - `splitScalar64BitBinaryOp`
  - `splitScalarSMulU64`
  - `splitScalarSMulPseudo`
  - `splitScalar64BitBCNT`
  - `splitScalar64BitBFE`
  - `splitScalar64BitCountOp`
- `addUsersToMoveToVALUWorklist(...)`, `addSCCDefUsersToVALUWorklist(...)`, and `addSCCDefsToVALUWorklist(...)` propagate lowering through dependent users, especially when `SCC` uses become vector condition-mask uses.
- `getDestEquivalentVGPRClass(...)` maps SGPR-like destination classes to VGPR/AGPR equivalents for moved instructions.
- `getDefaultRsrcDataFormat()` and `getScratchRsrcWords23()` encode generation- and OS-specific resource descriptor defaults.
- `getInstSizeInBytes(...)` estimates emitted instruction size, including literals, MIMG NSA words, bundles, inline asm, D16 pseudos, FMA-mix pseudos, and branch offset bug padding.
- `pseudoToMCOpcode(...)` maps target pseudos to MC opcodes by subtarget encoding family, with special handling for GFX9 renames, SDWA encodings, MFMA early-clobber variants, GFX90A/GFX940 fallback, GFX11.7/GFX12.5 fallback, and asm-only opcodes.
- `isLegalMUBUFImmOffset`, `splitMUBUFOffset`, `isLegalFLATOffset`, `splitFlatOffset`, and `allowNegativeFlatOffset` encode subtarget-specific offset legality and hardware bug workarounds.
- `getValueUniformity(...)` and `getGenericValueUniformity(...)` classify machine defs as default, always uniform, or never uniform based on opcode, memory address space, atomics, copies, register banks, intrinsics, and globally addressable scratch behavior.
- `optimizeCompareInstr(...)` folds redundant scalar compares when prior SCC-producing ops already establish the needed condition, and can replace unused `s_and` plus compare with `s_bitcmp`.
- Target hooks here include hazard recognizer creation, MIR target flag serialization, live-range split opcode choice, PHI copy placement, prologue classification, latency computation, stack-slot recognition, and DS shader type encoding.

**Dependencies visible in the chunk:**

- LLVM codegen infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineOperand`, `MachineDominatorTree`, `MachineMemOperand`, `RegScavenger`, `LiveIntervals`, `VirtRegMap`, `ScheduleDAG`, `ScheduleDAGMI`.
- AMDGPU target tables and helpers: `AMDGPU::*` opcodes/registers/subregs, `SIInstrFlags`, `SIEncodingFamily`, `AMDGPU::OpName`, `LaneMaskConstants`, `SIMachineFunctionInfo`, `GCNSubtarget`, `SIRegisterInfo`, `GCNHazardRecognizer`.
- Subtarget feature checks are pervasive: wave32/wave64, GFX generation, GFX90A/GFX940/GFX11.7/GFX12.5/GFX13, real true16, addr64, add-no-carry, flat-offset support, scratch-offset bugs, restricted `soffset`, unpacked D16 VMEM, globally addressable scratch.

**Integration role:**

This code is a backend legalization and target-policy hub. It bridges selected AMDGPU machine instructions to forms acceptable by hardware encoding, register allocation, scheduling, and later MC emission. Waterfall-loop generation changes CFG shape and dominator information; SALU-to-VALU lowering changes register classes and propagates through users; encoding and size hooks inform branch relaxation, assembly emission, scheduling, and MIR stability.

**Risks and sharp edges:**

- Waterfall loops mutate CFG, `EXEC`, `SCC`, kill flags, PHIs, and dominators; mistakes can cause miscompiles across divergent control flow.
- Several scans are intentionally bounded or local to one block, such as SCC inversion and EXEC modification checks; missed inter-block behavior is conservatively treated as unsafe in some places but not all transformations are global.
- Physical SGPR copy handling for `SI_CALL_ISEL` relies on local scanning until redefinition and later waterfall creation.
- Offset legality encodes many architecture-specific bugs; changing conditions without hardware knowledge risks invalid memory instructions.
- `getInstSizeInBytes` must match MC encoding behavior, especially literals, D16 pseudos, branch errata, and NSA operands.
- True16 handling is transitional and comments note it can be removed after SGPR16 support; this area is likely sensitive to register-class mismatches.
- `optimizeCompareInstr` deletes or rewrites SCC-producing instructions only after proving SCC availability and invertibility; live/dead flag maintenance is critical.

**Study notes:**

Start with `legalizeOperands`, `moveToVALUImpl`, and `generateWaterFallLoop`; they explain most transformations in this chunk. Track three recurring invariants: whether an operand must be SGPR or can be VGPR, whether `SCC`/`EXEC` semantics are preserved, and whether the selected opcode is encodable for the active subtarget. For memory instructions, study resource descriptor rewriting and offset splitting together, since both are hardware-contract code rather than general optimization.
