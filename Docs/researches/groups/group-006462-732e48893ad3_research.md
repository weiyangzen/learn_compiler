## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.cpp`

Implements AMDGPU’s concrete `TargetRegisterInfo` for SI/GCN backends. This is the backend’s register-policy core: it decides which physical registers are reserved or callee-saved, how frame indices become real addressing modes, how SGPR/VGPR/AGPR classes are related, and how spills/restores are emitted for scalar, vector, and accumulator registers.

Important symbols and behavior:
- `EnableSpillSGPRToVGPR`: hidden flag enabling SGPR-to-VGPR spilling.
- `SIRegisterInfo::RegSplitParts` and `SubRegFromChannelTable`: lazily initialized lookup tables that map register widths/subregister layouts to subreg indices. They underpin tuple splitting, spill decomposition, and `getSubRegFromChannel`.
- `SGPRSpillBuilder`: central helper for SGPR spill/restore lowering. It scavenges temporary VGPR/SGPRs, saves/restores `EXEC`, handles wave32 vs wave64, and supports two fallback paths:
  - spill SGPRs into VGPR lanes (`SI_SPILL_S32_TO_VGPR` / `SI_RESTORE_S32_FROM_VGPR`)
  - spill through scratch memory using a temporary VGPR plus scratch load/store ops
- `getReservedRegs`: extensive reservation policy for special registers (`EXEC`, `FLAT_SCR`, `M0`, `SCC`-like pseudos, apertures, trap regs, `XNACK_MASK`, `LDS_DIRECT`, scratch RSRC, frame/base/SP regs, WWM helpers, AGPR/VGPR copy scratch regs, spill helper regs).
- `buildSpillLoadStore`: the most complex lowering routine. It emits actual scratch/MUBUF/flat-scratch spills, handles AGPR<->VGPR conversion, alignment-sensitive tuple splitting, large offsets via scavenged SGPR/VGPR temporaries, wave-size swizzling, WWM restore hazards, partial 16-bit restores, and block CSR load liveness fixes.
- `eliminateFrameIndex`: large switch that lowers frame-index-bearing pseudos and arithmetic. It special-cases SGPR spill pseudos, VGPR/AGPR/AV spills, WWM scratch flows, `V_ADD_*` / `S_ADD_*` folding, flat scratch vs MUBUF addressing, and emergency scavenging paths.
- Register-class selection helpers: `getVGPRClassForBitWidth`, `getAGPRClassForBitWidth`, `getVectorSuperClassForBitWidth`, `getEquivalent*Class`, `isProperlyAlignedRC`, `getVGPR64Class`.
- Allocation/analysis helpers: `getRegPressureLimit`, `getRegAllocationHints` for true16 pairing, `findReachingDef`, `findUnusedRegister`, `isUniformReg`, `getNumUsedPhysRegs`.

Dependencies and integration:
- Depends heavily on `GCNSubtarget` for wave mode, flat scratch availability, aligned VGPR requirements, GFX90A/MAI capabilities, occupancy/register count limits, and opcode legality.
- Coupled with `SIMachineFunctionInfo` for reserved helper regs, spill-lane mappings, WWM metadata, scratch descriptors, and CSR block masks.
- Uses `SIInstrInfo`/`AMDGPU` opcode metadata for named operands, legal offsets, scratch opcode families, and copy/add builders.
- Interacts with PEI/regalloc infrastructure via `RegScavenger`, `LiveIntervals`, `LiveRegUnits`, `SlotIndexes`, `MachineFrameInfo`, and `MachineDominators`.

Risks and sharp edges:
- Many fallback paths depend on scarce scavenged regs; some unsupported cases diagnose or `report_fatal_error`, especially around SCC liveness and no-register-left situations.
- `EXEC` save/restore manipulation is delicate; incorrect lane-mask handling would corrupt inactive lanes or WWM semantics.
- Alignment-sensitive tuple spilling and AGPR/VGPR crossover paths are brittle, especially on gfx90a+/aligned-VGPR targets.
- Several comments mark incomplete handling (`FIXME`) for SCC preservation, verifier issues around AV classes, frame-base materialization, and ABI/runtime-computed block masks.

Study notes:
- Read in layers: reservation policy, frame-index elimination, then spill machinery.
- Trace `spillSGPR`/`restoreSGPR` together with `buildVGPRSpillLoadStore` and `buildSpillLoadStore`; that is the core scalar spill story.
- Wave32/wave64 and flat-scratch/MUBUF branching explain much of the code structure.
- The helper methods near the end are the bridge from TableGen register classes to runtime backend policy.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.h`

Declares `SIRegisterInfo`, the AMDGPU-specific `TargetRegisterInfo` implementation, plus the main API surface used by instruction selection, register allocation, prolog/epilog insertion, and spill lowering.

Important symbols and configuration:
- Core state:
  - `const GCNSubtarget &ST`
  - `bool SpillSGPRToVGPR`
  - `bool isWave32`
  - `BitVector RegPressureIgnoredUnits`
  - static lookup tables `RegSplitParts` and `SubRegFromChannelTable`
- `SpilledReg`: small value type describing a spill location in a VGPR lane.
- Public APIs cluster into:
  - register reservation/preservation: `getReservedRegs`, `getCalleeSavedRegs`, `getCallPreservedMask`, `getNoPreservedMask`
  - frame/base-pointer and scavenging policy: `getFrameRegister`, `hasBasePointer`, `shouldRealignStack`, `requiresRegisterScavenging`, `materializeFrameBaseRegister`, `resolveFrameIndex`, `eliminateFrameIndex`
  - spill lowering: `buildSpillLoadStore`, `buildVGPRSpillLoadStore`, `spillSGPR`, `restoreSGPR`, `spillEmergencySGPR`, `eliminateSGPRToVGPRSpillFrameIndex`
  - class/typing queries: `getVGPRClassForBitWidth`, `getAGPRClassForBitWidth`, `getVectorSuperClassForBitWidth`, `getEquivalent*Class`, `getCompatibleSubRegClass`, `getRegClassForSizeOnBank`
  - classification helpers: `isSGPRClass`, `isVGPRClass`, `isAGPRClass`, `hasVGPRs`, `hasAGPRs`, `hasSGPRs`, `isVectorRegister`, `isUniformReg`
  - pressure/allocation helpers: `getRegPressureLimit`, `getRegAllocationHints`, `getRegUnitPressureSets`, `findUnusedRegister`
  - misc ABI/backend helpers: `getVCC`, `getExec`, `getReturnAddressReg`, `getAll*RegMask`, `getNumUsedPhysRegs`, `getVRegFlagsOfReg`

Dependencies and integration:
- Includes generated `AMDGPUGenRegisterInfo.inc` and `SIDefines.h`; this class sits on top of TableGen-generated register metadata.
- Forward-declares LLVM codegen types instead of including them all, so the header is the narrow integration contract between AMDGPU register policy and the rest of codegen.
- `SGPRSpillBuilder` is only forward-declared here; its implementation remains private to the `.cpp`.

Risks and design notes:
- Many helpers encode AMDGPU-specific invariants directly in the interface, especially around bank/class equivalence and aligned tuple handling; callers must choose the right “equivalent” class for the phase they are in.
- The comment on `isDivergentRegClass` explicitly documents a known approximation: SGPR class alone is not enough to decide uniformity for `i1` values like `VCC`.
- API breadth signals that this class owns both declarative register metadata interpretation and imperative spill/addressing lowering, which makes it high-impact for backend regressions.

Study notes:
- Use this header as the map before reading the `.cpp`.
- The most important conceptual groups are: reservation/preservation, frame-index handling, spill lowering, class conversion, and pressure/allocation heuristics.
- The inline class predicates (`isSGPRClass`, `hasVGPRs`, etc.) are the vocabulary the rest of AMDGPU codegen uses to reason about register banks and tuple classes.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.td`

TableGen source defining AMDGPU SI/GCN register objects, subregister indices, register tuples, register classes, alignment-mode variants, and operand wrappers. This file is the declarative source that generates the register metadata consumed by `SIRegisterInfo.cpp/.h` and the rest of the backend.

Important symbols and structure:
- Subregister model:
  - primitive indices `lo16`, `hi16`, `sub0`…`sub31`
  - composed 16-bit indices like `subN_lo16` / `subN_hi16`
  - generated wider covering subregs for tuples of size `{2...6,8,16}`
- Register primitives:
  - `SIReg`, `SIRegLoHi16`, `ApertureRegister`, `FlatReg`
  - encode AMDGPU-specific `HWEncoding` bits for register index, VGPR/AGPR identity, and hi16 marking
- Special/pseudo registers:
  - `VCC`, `EXEC`, `SCC`, `M0`, `FLAT_SCR`, `PRIVATE_RSRC_REG`, `FP_REG`, `SP_REG`, `PC_REG`
  - pseudo/source-only operands like `SRC_VCCZ`, `SRC_EXECZ`, `SRC_SCC`, aperture regs, `LDS_DIRECT`, `ASYNCcnt`, `TENSORcnt`, trap regs, `XNACK_MASK`
- Physical register banks:
  - scalar: `SGPR0..105`
  - vector: `VGPR0..1023`
  - accumulator: `AGPR0..255`
  - trap temporaries: `TTMP*`
- Register classes and tuples:
  - SGPR families (`SGPR_32`, `SGPR_64`, … `SGPR_1024`, plus `SReg_*` supersets and restricted variants excluding `M0`/`EXEC`)
  - VGPR families (`VGPR_16`, `VGPR_32`, tuples `VReg_*`, aligned and low-256 variants)
  - AGPR families (`AGPR_32`, tuples `AReg_*`)
  - mixed classes:
    - `VS_*` for SGPR+VGPR source domains
    - `AV_*` for VGPR+AGPR superclasses
    - alignment-target wrappers via `RegClassByHwMode`
- TSFlags contract in `SIRegisterClass`:
  - bits encode tuple alignment units and whether a class has VGPR/AGPR/SGPR members
  - this is what `SIRegisterInfo` predicates consume (`SIRCFlags`)
- Operand wrappers:
  - `SSrc_*`, `VSrc_*`, `VRegSrc_*`, `VGPROp_*`, `AVSrc_*`, `AVDst_*`, `AVLdSt_*`, `AISrc_*`
  - they encode decoder/encoder methods and register-or-immediate constraints, including true16/fake16 and aligned-load/store cases

Dependencies and integration:
- Generated output feeds `AMDGPUGenRegisterInfo.inc`, register class IDs, decoder methods, named register sets, and subregister metadata.
- `RegClassByHwMode` is used to make the same logical class resolve differently across wave32/wave64 and aligned-VGPR/AV load-store modes; the runtime code in `SIRegisterInfo.cpp` relies on these mode-dependent classes.
- Decoder method strings (`DecodeVReg_*`, `decodeAVLdSt`, `decodeSrcRegOrImm9`, etc.) tie register metadata to MC/instruction decoding.

Risks and sharp edges:
- TSFlags layout must stay synchronized with `SIRCFlags`; breaking that silently corrupts runtime class predicates.
- Alignment-mode cross products are intentionally complex; wrong `RegClassByHwMode` selection would surface as verifier failures, illegal copies, or misaligned spills.
- Artificial hi16, pseudo regs, and source-only registers share names/encodings patterns that are easy to misuse if a caller assumes all classes are allocatable or addressable.
- Allocation priority encodings are nontrivial and deliberately biased by tuple size and AV-vs-A/V constraints; changing them affects regalloc behavior broadly.

Study notes:
- Read this as the declarative schema behind the `.cpp` logic.
- Start with subregs, then physical registers, then class families (`SGPR`, `VGPR`, `AGPR`, `VS`, `AV`), then the hw-mode alignment wrappers.
- The operand definitions matter because many runtime legality checks in `SIRegisterInfo.cpp` are really enforcing constraints declared here.
