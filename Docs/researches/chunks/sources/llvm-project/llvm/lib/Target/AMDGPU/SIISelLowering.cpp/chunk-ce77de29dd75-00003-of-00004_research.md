## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

**Purpose:** This chunk implements AMDGPU SelectionDAG lowering, DAG combines, post-isel fixups, inline asm constraint handling, known-bits reasoning, loop alignment policy, divergence classification, and part of IR atomic expansion decisions for the SI/GCN backend.

**Important symbols and behavior:**
- Memory lowering:
  - `LowerSTORE` legalizes vector/i1 stores by address space, alignment, private element size, and flat/private scratch constraints.
  - Load/store vector handling splits, scalarizes, or widens unsupported vector sizes, especially v3/v4 and private/global/flat/local cases.
- FP lowering:
  - `LowerFDIV16/32/64`, `lowerFastUnsafeFDIV*`, `lowerFDIV_FAST` build AMDGPU reciprocal/div-scale/div-fmas/div-fixup sequences.
  - `lowerFSQRTF16/F32/F64` lowers sqrt using hardware sqrt/rsq plus correction steps depending on precision, denormals, and fast-math flags.
  - `LowerTrig` maps sin/cos to AMDGPU hardware trig nodes, with optional range reduction.
  - `LowerFFREXP` lowers frexp mantissa/exponent via AMDGPU intrinsics and handles a subtarget fract bug.
- DAG combines:
  - `PerformDAGCombine` dispatches target-specific combines for arithmetic, bitwise ops, selects, min/max, FP ops, vector element access, loads, and AMDGPUISD nodes.
  - Combines include `v_perm_b32` recognition, dot4 folding, med3/min3/max3 folding, 64-bit MAD formation, fdiv/sqrt rsq folding, f64 compare high-half reductions, carry-chain rewrites, and constant/FP canonicalization.
  - `calculateByteProvider`, `calculateSrcByte`, `matchPERM`, `resolveSources`, and related helpers analyze byte provenance through shifts, ors, truncs, extracts, loads, bswaps, and perms.
- Canonicalization:
  - `isCanonicalized` has both SelectionDAG and GlobalISel/MIR forms.
  - `getCanonicalConstantFP` folds NaNs and denormals according to function denormal mode.
  - `performFCanonicalizeCombine` handles constants, undef, and `v2f16 build_vector` cases.
- Post-selection:
  - `adjustWritemask` shrinks image instruction dmask/result type based on used extracted lanes.
  - `legalizeTargetIndependentNode` rewrites frame-index operands and physical i1 `CopyToReg` handling.
  - `PostISelFolding` applies image writemask folding and fixes `V_DIV_SCALE_*` undef operand register constraints.
  - `AddMemOpInit` inserts initialization/tied implicit operands for image/MUBUF instructions using TFE/LWE.
  - `AdjustInstrPostInstrSelection` legalizes VOP3 constant bus constraints and image operand alignment.
- Register/resource handling:
  - `wrapAddr64Rsrc`, `buildRSRC`, and `buildSMovImm32` construct resource descriptors via `REG_SEQUENCE`.
  - `finalizeLowering` reserves/replaces stack/scratch/frame registers, sets EXEC-copy SGPR, fixes implicit operands for wave32, limits occupancy, and adjusts aligned AGPR/VGPR classes.
- Inline asm:
  - `getRegForInlineAsmConstraint`, `getConstraintType`, `LowerAsmOperandForConstraint`, `getAsmOperandConstVal`, and `checkAsmConstraintVal*` define AMDGPU register/immediate constraints such as `s`, `v`, `a`, `VA`, `I/J/A/B/C`, `DA`, and `DB`.
- Analysis hooks:
  - `computeKnownBitsForTargetNode`, `computeKnownBitsForTargetInstr`, `computeKnownBitsForFrameIndex`, and `computeKnownAlignForTargetInstr` provide AMDGPU-specific value facts.
  - `isSDNodeSourceOfDivergence` marks private/flat loads, calls, divergent intrinsics, and atomics as divergence sources.
  - `denormalsEnabledForType` and `isKnownNeverNaNForTargetNode` feed FP legality/optimization decisions.
- Atomic IR expansion:
  - Visible helpers classify legal atomic RMW types and memory scopes.
  - `shouldExpandAtomicRMWInIR` begins deciding whether integer/FP atomics lower directly, expand to cmpxchg, custom expand, or are unsupported, depending on address space, type, metadata, subtarget features, denormal behavior, and system scope.

**Dependencies and configuration inputs:**
- Heavy dependencies on `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `SelectionDAG`, `MachineFunction`, `MachineRegisterInfo`, `KnownBits`, `KnownFPClass`, LLVM intrinsics, and AMDGPU address-space constants.
- Many decisions are gated by subtarget feature predicates such as `has16BitInsts`, `hasMad64_32`, `hasDot*Insts`, `hasDwordx3LoadStores`, `hasScalarSubwordLoads`, `hasDenormModeInst`, `hasLoopHeadInstSplitSensitivity`, `hasInstPrefetch`, atomic feature flags, and denormal/FP mode settings.
- Metadata and function attributes influence atomic legality, notably `amdgpu.no.remote.memory`, `amdgpu.no.fine.grained.memory`, `amdgpu.ignore.denormal.mode`, `noalias.addrspace`, and `amdgpu-unsafe-fp-atomics`.

**Integration role:** This code is central glue between LLVM generic DAG/IR semantics and AMDGPU machine instructions. It preserves target legality, exploits AMDGPU-specific instructions, handles hardware errata and mode-register constraints, and feeds later instruction selection, register allocation, and machine scheduling with better-shaped DAG/MIR.

**Risks and sharp edges:**
- FP correctness is sensitive to fast-math flags, denormal modes, NaN/sNaN behavior, DX10 clamp mode, and strict exception assumptions.
- Byte-provider and `v_perm` combines are complex recursive pattern matchers with depth limits; small semantic mistakes can silently miscompile packed/sub-dword code.
- Atomic legality depends on hardware generation, memory location metadata, scope, remote/fine-grained memory behavior, and denormal support; conservative or unsafe choices affect correctness.
- Post-isel rewrites mutate users, chains, dmask/result types, and tied operands, so stale assumptions can break machine verifier constraints.
- The chunk ends mid-function inside `shouldExpandAtomicRMWInIR`, so the full atomic decision table is not visible here.

**Study notes:**
- Read this as several subsystems in one file: custom lowering, DAG combines, post-isel repair, asm constraints, value tracking, and atomic policy.
- For backend changes, identify the exact stage first: SelectionDAG lowering vs DAG combine vs post-isel vs MIR/finalize behavior.
- Most transformations require checking subtarget predicates, divergence/uniformity, legality, one-use constraints, and fast-math/denormal semantics together.
