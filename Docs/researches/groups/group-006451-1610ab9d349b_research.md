## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNSubtarget.cpp`
- Purpose: implements `GCNSubtarget` runtime setup and policy decisions for AMD GCN/rdna-like targets: feature normalization, scheduler policy, occupancy/register budgeting, wave-size validation, and user-SGPR usage calculation.
- Important symbols/config:
  - CLI flags: `EnableVGPRIndexMode`, `UseAA`, `NSAThreshold`.
  - `initializeSubtargetDependencies()` builds `FullFS`, injects default features for HSA, resolves mutually exclusive wavefront-size bits, fills fallback hardware defaults (`MaxPrivateElementSize`, `LDSBankCount`, `FlatOffsetBitWidth`, `InstCacheLineSize`), and initializes `TargetID`.
  - `checkSubtargetFeatures()` diagnoses invalid `wavefrontsize32/64` combinations and illegal xnack settings.
  - Resource/occupancy helpers: `computeOccupancy`, `getBaseMaxNumSGPRs`, `getBaseMaxNumVGPRs`, `getMaxNumVectorRegs`, `getBaseReservedNumSGPRs`.
  - Scheduler-sensitive helpers: `getRealSchedDependency`, `adjustSchedDependency`, `overrideSchedPolicy`, `overridePostRASchedPolicy`, `mirFileLoaded`.
- Dependencies: heavily relies on `AMDGPU::IsaInfo`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, generated subtarget feature data from `AMDGPUGenSubtargetInfo.inc`, and function attributes like `amdgpu-num-sgpr`, `amdgpu-num-vgpr`, `amdgpu-agpr-alloc`, `amdgpu-post-ra-direction`.
- Integration role: this is the central backend policy object used by instruction selection, legalizer, register bank info, SelectionDAG, scheduling, MIR parsing, and function-level ABI/resource planning.
- Risks:
  - Many defaults are implicit and generation-dependent; changing feature strings or wave defaults can silently alter ABI/resource behavior.
  - Scheduling dependency refinement handles only specific subregister/VOP3P cases; gaps can mis-model hazards or lose latency precision.
  - Attribute parsing often falls back silently on invalid values, so bad metadata may degrade to default behavior instead of hard-failing.
- Study notes: trace `initializeSubtargetDependencies()` first, then the SGPR/VGPR limit pipeline (`getReservedNumSGPRs` -> `getBaseMaxNumSGPRs` / `getBaseMaxNumVGPRs` -> `computeOccupancy`), then scheduling hooks.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNSubtarget.h`
- Purpose: declares the AMDGPU GCN-specific subtarget interface: feature queries, hazard predicates, resource limits, scheduler hooks, and ABI-facing SGPR accounting helpers.
- Important symbols/config:
  - Core state: `TargetID`, `Gen`, `InstrItins`, `LDSBankCount`, `InstCacheLineSize`, `DynamicVGPR`, `MaxHardClauseLength`, and generated feature booleans from `AMDGPUGenSubtargetInfo.inc`.
  - Backend service objects: `SIInstrInfo`, `SITargetLowering`, `SIFrameLowering`, GlobalISel members, `SelectionDAGTargetInfo`.
  - Large family of feature predicates (`hasFlatScratchEnabled`, `hasExtendedWaitCounts`, `hasVOPD3`, `supportsWave32`, `supportsWave64`, hazard checks, instruction availability queries).
  - Resource APIs: SGPR/VGPR/AGPR totals, alloc granules, max/min counts, occupancy, workgroup/waves-per-EU helpers.
  - `GCNUserSGPRUsageInfo` models per-function user SGPR ABI payloads and field widths.
- Dependencies: generated subtarget info, `AMDGPUSubtarget`, `SI*` lowering/instr/frame classes, `AMDGPU::IsaInfo`, HSA kernel descriptor constants, LLVM machine scheduler interfaces.
- Integration role: the rest of the AMDGPU backend uses this header as the capability contract for codegen legality, instruction availability, hazard insertion, register allocation budgets, and ABI lowering.
- Risks:
  - The header exposes a very broad boolean surface; subtle semantic overlap between flags can make feature reasoning brittle.
  - Many helpers encode hardware errata and generation cutoffs inline, so correctness depends on keeping them synchronized with ISA evolution.
- Study notes: group methods by concern rather than reading top-to-bottom: capability predicates, hazard predicates, occupancy/register math, then ABI/user-SGPR helpers.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNVOPDUtils.cpp`
- Purpose: implements VOPD pairing analysis and a machine-scheduler DAG mutation that tries to place pairable VALU instructions adjacently for later dual-issue encoding.
- Important symbols/config:
  - `checkVOPDRegConstraints()` enforces scalar bus, literal, modifier, DPP/VOP3, VGPR overlap, and special VOPD3 restrictions.
  - `tryMatchVOPDPairVariant()` and `tryMatchVOPDPair()` decide X/Y assignment and whether plain VOPD or `VOPD3` encoding is legal.
  - `shouldScheduleVOPDAdjacent()` adapts matching logic into a `MacroFusionPredTy`.
  - `VOPDPairingMutation::apply()` greedily fuses candidate `SUnit`s when the subtarget supports VOPD and wave32.
- Dependencies: `SIInstrInfo`, `GCNSubtarget`, `AMDGPU::VOPD` metadata helpers, `ScheduleDAGInstrs`, `MacroFusion`, register info/MRI.
- Integration role: hooks into machine scheduling to improve chances that later lowering/encoding can emit packed VOPD instructions.
- Risks:
  - Greedy `O(n^2)` pairing may miss globally better pairings.
  - Correctness depends on detailed operand-class and anti-dependency logic; under-modeling here could produce illegal pairs, over-modeling could miss performance wins.
  - VOPD3 support is gated by multiple modifier and literal constraints, so ISA evolution can easily invalidate assumptions.
- Study notes: follow the flow `tryMatchVOPDPair()` -> `checkVOPDRegConstraints()` -> scheduler mutation; the helper comments document architecture-specific exceptions well.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNVOPDUtils.h`
- Purpose: declares the public VOPD pairing utilities used by schedulers or later AMDGPU backend stages.
- Important symbols/config:
  - `checkVOPDRegConstraints(...)`
  - `VOPDMatchInfo { MIX, MIY, IsVOPD3 }`
  - `tryMatchVOPDPair(...)`
  - `createVOPDPairingMutation()`
- Dependencies: `MachineScheduler.h`, forward declarations for `MachineInstr` and `SIInstrInfo`, and C++ `std::optional`.
- Integration role: small API surface bridging instruction legality checks and scheduler mutation creation.
- Risks: the API exposes raw `MachineInstr*` in `VOPDMatchInfo`; callers must preserve instruction lifetime/order assumptions.
- Study notes: this header is intentionally minimal; the real behavior is entirely in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/AMDGPUCustomBehaviour.cpp`
- Purpose: adds AMDGPU-specific llvm-mca behavior for waitcnt semantics and instruction post-processing, especially because raw `MCInst -> mca::Instruction` lowering loses operand detail needed for `s_waitcnt`.
- Important symbols/config:
  - `AMDGPUInstrPostProcess::postProcessInstruction()` re-attaches waitcnt operands by copying MC operands into MCA operands.
  - `AMDGPUCustomBehaviour::checkCustomHazard()` routes waitcnt opcodes to `handleWaitCnt()`.
  - `handleWaitCnt()` scans in-flight instructions, counts outstanding VM/EXP/LGKM/VS events, and returns a stall cycle estimate.
  - `computeWaitCnt()` decodes per-ISA wait counters from specific waitcnt forms.
  - `generateWaitCntInfo()` precomputes which counters each source instruction may affect, using MC descriptor flags.
  - `LLVMInitializeAMDGPUTargetMCA()` registers custom behavior and post-processing for both R600 and GCN.
- Dependencies: llvm-mca `CustomBehaviour`, `Instruction`, `InstRef`, target registry hooks, AMDGPU instruction flags, `decodeWaitcnt`, target parser/ISA version helpers.
- Integration role: makes llvm-mca simulations more realistic for AMDGPU by modeling hazards not represented cleanly in schedule tables.
- Risks:
  - The implementation is intentionally conservative for FLAT/memory classification because MC-layer information is incomplete; this can over-stall analyses.
  - `s_waitcnt_depctr` is explicitly unmodeled.
  - Accuracy depends on `InstrWaitCntInfo` matching backend waitcnt semantics from other passes like `SIInsertWaitcnts`.
- Study notes: compare `generateWaitCntInfo()` comments with `SIInsertWaitcnts::updateEventWaitcntAfter()` when studying fidelity gaps.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/AMDGPUCustomBehaviour.h`
- Purpose: declares llvm-mca extensions for AMDGPU-specific dispatch hazards and waitcnt operand restoration.
- Important symbols/config:
  - `AMDGPUInstrPostProcess` with `processWaitCnt()` / `postProcessInstruction()`.
  - `WaitCntInfo` bitset struct for `VmCnt`, `ExpCnt`, `LgkmCnt`, `VsCnt`.
  - `AMDGPUCustomBehaviour` members: `InstrWaitCntInfo`, `generateWaitCntInfo`, `handleWaitCnt`, `computeWaitCnt`, and helper classifiers (`isVMEM`, `isGWS`, `isAlwaysGDS`, `hasModifiersSet`).
- Dependencies: `AMDGPUBaseInfo.h`, `SmallVector`, `llvm/MCA/CustomBehaviour.h`.
- Integration role: the header defines the MCA-side contract and internal precomputed state needed by the `.cpp`.
- Risks: comments acknowledge intentional conservatism; consumers should treat modeled wait behavior as approximate rather than ISA-perfect.
- Study notes: read the comments here first; they explain why MCA needs custom logic beyond the schedule model.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/CMakeLists.txt`
- Purpose: builds the `LLVMAMDGPUTargetMCA` component containing AMDGPU-specific llvm-mca support.
- Important symbols/config:
  - Source list only includes `AMDGPUCustomBehaviour.cpp`.
  - Links against `AMDGPUDesc`, `AMDGPUInfo`, `AMDGPUUtils`, `MC`, `MCA`, `MCParser`, `Support`, `TargetParser`, plus `CodeGenTypes`.
  - `ADD_TO_COMPONENT AMDGPU` ties it into the AMDGPU backend component graph.
- Dependencies: CMake/LLVM component build system.
- Integration role: ensures MCA support is compiled and linked into the AMDGPU target toolchain.
- Risks: missing or incorrect link component declarations would show up as target registration/runtime symbol issues rather than algorithmic bugs.
- Study notes: useful as the dependency boundary for MCA-specific code; there are no tests/config toggles shown here.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUAsmBackend.cpp`
- Purpose: implements the MC assembler backend for AMDGPU ELF output: instruction relaxation, fixup application, nop emission, and object-writer selection.
- Important symbols/config:
  - `AMDGPUAsmBackend` overrides `applyFixup`, `fixupNeedsRelaxationAdvanced`, `relaxInstruction`, `mayNeedRelaxation`, `writeNopData`, `getFixupKind`, `getFixupKindInfo`.
  - Relaxation is focused on SOPP branches and the `FeatureOffset3fBug` workaround.
  - `adjustFixupValue()` encodes `fixup_si_sopp_br` as branch displacement in instruction units and reports overflow.
  - `ELFAMDGPUAsmBackend` chooses ELF OSABI (`AMDHSA`, `AMDPAL`, `Mesa3D`) and whether relocations carry addends.
- Dependencies: MC assembler/object writer APIs, `AMDGPUFixupKinds`, ELF relocation tables, `AMDGPU::getSOPPWithRelaxation`, target triple/feature checks.
- Integration role: final MC-layer backend between assembled instructions/fixups and ELF object emission.
- Risks:
  - Branch relaxation/workaround logic is hardware-bug-specific; wrong displacement math or feature gating will misassemble control flow.
  - `applyFixup()` ORs bytes into encoded data, so callers must ensure fields are pre-zeroed appropriately.
- Study notes: pair with `AMDGPUELFObjectWriter.cpp` and `AMDGPUFixupKinds.h`; together they define how symbolic references become relocations or patched bits.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUELFObjectWriter.cpp`
- Purpose: maps AMDGPU MC fixups/expressions to concrete ELF relocation types.
- Important symbols/config:
  - `AMDGPUELFObjectWriter` subclasses `MCELFObjectTargetWriter`.
  - `getRelocType()` handles:
    - special scratch symbols `SCRATCH_RSRC_DWORD0/1`
    - `AMDGPUMCExpr` specifiers such as `S_GOTPCREL`, `S_REL32_LO`, `S_ABS64`
    - generic `FK_Data_4`, `FK_Data_8`, `FK_SecRel_4`
    - target-specific `fixup_si_sopp_br` -> `R_AMDGPU_REL16` with undefined-label diagnostics.
- Dependencies: `AMDGPUMCExpr`, `AMDGPUFixupKinds`, MC ELF writer APIs, AMDGPU ELF relocation enums.
- Integration role: the relocation policy companion to the assembler backend; it decides ABI-visible relocation records in produced objects.
- Risks:
  - Relocation correctness depends on specifier/fixup alignment with parser/emitter conventions.
  - The scratch-resource symbol special case is hard-coded and ABI-sensitive.
- Study notes: useful for understanding how AMDGPU’s custom `@lo/@hi/gotpcrel` syntax survives into ELF.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUELFStreamer.cpp`
- Purpose: defines the factory for an AMDGPU-specific `MCELFStreamer`.
- Important symbols/config:
  - `AMDGPUELFStreamer` currently just inherits `MCELFStreamer` without additional behavior.
  - `createAMDGPUELFStreamer(...)` returns a new instance.
- Dependencies: `MCAsmBackend`, `MCCodeEmitter`, `MCObjectWriter`, `MCELFStreamer`.
- Integration role: target-specific construction hook for ELF streaming/output, leaving room for AMDGPU-specific hooks later.
- Risks: none visible in current code; it is a thin wrapper.
- Study notes: comments suggest this exists for future hook points more than present functionality.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUELFStreamer.h`
- Purpose: declares the ELF streamer factory for AMDGPU MC output.
- Important symbols/config: single exported function `createAMDGPUELFStreamer(...)`.
- Dependencies: forward declarations plus `<memory>`.
- Integration role: header boundary for streamer construction from target-registration code.
- Risks: effectively none; very small API.
- Study notes: pairs directly with the `.cpp`; no hidden logic here.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUFixupKinds.h`
- Purpose: declares AMDGPU-specific MC fixup kinds.
- Important symbols/config:
  - `AMDGPU::fixup_si_sopp_br` for 16-bit PC-relative SOPP branch fixups.
  - `LastTargetFixupKind` / `NumTargetFixupKinds` bookkeeping.
- Dependencies: `llvm/MC/MCFixup.h`.
- Integration role: shared enum contract across parser/code emitter/asm backend/object writer.
- Risks: adding new fixups requires synchronized updates across all MC components.
- Study notes: only one target-specific fixup is visible in this subset, emphasizing that most AMDGPU relocation handling uses generic data fixups plus custom specifiers.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUInstPrinter.cpp`
- Purpose: converts AMDGPU `MCInst` objects back into textual assembly, including numerous operand-format, modifier, policy, and ISA-generation-specific print rules.
- Important symbols/config:
  - Core flow: `printInst()` -> `printInstruction()` (tblgen) + many custom operand printers.
  - Register handling: `printRegName`, `getRegForPrinting`, `getRegFromMIA`, overloaded `printRegOperand`.
  - Immediate/literal formatting: `printImmediate*`, `printLiteral64`, inline-literal pretty-printing for f16/bf16/f32/f64 and packed forms.
  - Instruction-specific formatting families: offsets, cache policy (`printCPol`, `printTH`, `printScope`), DPP/SDWA modifiers, packed op_sel/neg printers, export targets/sources, sendmsg/waitcnt/depctr/hwreg, matrix-format modifiers, VCC-implied operands.
  - Includes `AMDGPUGenAsmWriter.inc` for autogenerated mnemonic/operand dispatch.
- Dependencies: `AMDGPUMCTargetDesc`, `AMDGPUBaseInfo`, `AMDGPUAsmUtils`, `SIDefines`, MC descriptor/register/subtarget info, `AMDGPUMCInstrAnalysis`.
- Integration role: textual assembly/disassembly surface for AMDGPU tools, including syntax needed by the integrated/non-integrated assembler and developer diagnostics.
- Risks:
  - Many formatting decisions are generation-specific and instruction-class-specific; mismatches with encoder/parser semantics can break round-tripping.
  - Several printers emit comments for invalid decoded states instead of failing, which is useful diagnostically but may hide upstream decode bugs.
  - Implied/default operand printing (`VCC`, packed modifiers, compressed exports) is subtle and ABI-visible in assembly text.
- Study notes: read by concern: immediate printers, register printers, modifier printers, then special instruction families. This file is large but highly modular.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUInstPrinter.h`
- Purpose: declares the AMDGPU instruction printer and its large set of specialized operand/modifier printing hooks.
- Important symbols/config:
  - Public entry points: `getMnemonic`, `printInstruction`, `printInst`, `printRegName`, `getRegisterName`.
  - Private/custom helpers mirror the `.cpp` functional clusters: offsets, cache policy, immediates, DPP/SDWA, packed modifiers, matrix attrs, sendmsg/waitcnt/depctr/hwreg, exports, implied VCC logic.
  - Static utilities: `printIfSet`, `printRegOperand`.
- Dependencies: `llvm/MC/MCInstPrinter.h`, forward declaration of `MCInstrDesc`.
- Integration role: class contract consumed by tblgen-generated asm-writer logic and target-registration code.
- Risks: the very broad helper surface makes cross-file synchronization with autogenerated operand printers important.
- Study notes: the header is a good map of the printer’s feature surface; use it to navigate the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCAsmInfo.cpp`
- Purpose: configures generic assembly-format properties for AMDGPU targets and exposes target-specific max-instruction-length logic.
- Important symbols/config:
  - `atSpecifiers[]` maps AMDGPU relocation suffix syntax (`gotpcrel`, `rel32@lo`, `abs64`, etc.) to `AMDGPUMCExpr` specifiers.
  - Constructor sets ELF-style properties: pointer size by arch, upward-growing stack, instruction alignment/length, comment syntax `;`, inline asm markers, DWARF/CFI behavior, no integrated assembler.
  - `shouldOmitSectionDirective()` suppresses directives for certain HSA sections.
  - `getMaxInstLength()` refines max encoded instruction size by subtarget features (`NSAEncoding`, `GFX950/GFX1250`, `VOP3Literal`).
- Dependencies: `AMDGPUMCExpr`, `AMDGPUMCTargetDesc`, `MCAsmInfo`, target triple/subtarget info.
- Integration role: drives assembler/disassembler textual conventions and object emission assumptions.
- Risks:
  - `UseIntegratedAssembler = false` is a notable policy choice for toolchain behavior.
  - Max instruction length is feature-sensitive; mistakes affect parsing/streaming buffer assumptions.
- Study notes: tie `atSpecifiers` back to relocation handling in `AMDGPUELFObjectWriter.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCAsmInfo.h`
- Purpose: declares `AMDGPUMCAsmInfo`, the ELF assembly-info specialization for AMDGPU.
- Important symbols/config:
  - Constructor `AMDGPUMCAsmInfo(const Triple&, const MCTargetOptions&)`
  - Overrides `shouldOmitSectionDirective` and `getMaxInstLength`
- Dependencies: `MCAsmInfoELF`.
- Integration role: header boundary for assembler-info instantiation during target setup.
- Risks: minimal in isolation.
- Study notes: comments highlight a general MC caveat about `InternalSymbolPrefix`, though this class does not override it here.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCCodeEmitter.cpp`
- Purpose: encodes AMDGPU `MCInst` objects into machine-code bytes and fixups, including AMDGPU-specific inline literal encodings, operand encodings, and post-encoding patchups.
- Important symbols/config:
  - `encodeInstruction()` drives tblgen-generated `getBinaryCodeForInstr`, writes encoded bytes, appends NSA extra address bytes, and emits trailing literal payloads.
  - Literal encoding helpers: `getIntInlineImmEncoding`, `getLit16Encoding`, `getLitBF16Encoding`, `getLit32Encoding`, `getLit64Encoding`, `getLitEncoding`.
  - Operand encoders: `getMachineOpValue*`, `getSOPPBrEncoding`, `getSMEMOffsetEncoding`, `getSDWASrcEncoding`, `getSDWAVopcDstEncoding`, `getAVOperandEncoding`.
  - Post-encode helpers: `postEncodeVOP3` zero-fill unused source fields on GFX10+, `postEncodeVOPCX` forces implied `EXEC` dst for promoted compare-with-exec forms.
  - Includes generated emitter logic via `AMDGPUGenMCCodeEmitter.inc`.
- Dependencies: MC code-emitter APIs, `AMDGPUMCExpr`, `AMDGPUFixupKinds`, `SIDefines`, `AMDGPUBaseInfo`, register info/descriptor tables.
- Integration role: critical MC backend stage translating parsed/selected instructions into exact hardware binary encodings and relocations.
- Risks:
  - Literal encoding rules are dense and subtarget-sensitive; any mismatch with printer/parser semantics breaks round-trip or accepts illegal inline constants.
  - NSA emission and mandatory literal handling add variable-length encoding behavior that is easy to get wrong.
  - Register encoding rules depend on AMDGPU hardware encoding bit layouts (`HWEncoding::*`), so ISA updates require careful auditing.
- Study notes: study in three passes: literal encodings, operand encodings, then `encodeInstruction()` control flow.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCExpr.cpp`
- Purpose: implements AMDGPU-specific `MCExpr` variants used for assembler-time computations, special literal wrappers, and expression folding/known-bits simplification.
- Important symbols/config:
  - `AMDGPUMCExpr` stores `VariantKind` plus variadic arguments allocated from `MCContext`.
  - Printable variants include `or`, `max`, `extrasgprs`, `totalnumvgprs`, `alignto`, `occupancy`, `instprefsize`, `lit`, `lit64`.
  - Evaluation helpers: `evaluateExtraSGPRs`, `evaluateTotalNumVGPR`, `evaluateAlignTo`, `evaluateOccupancy`, `evaluateInstPrefSize`, all driven through `evaluateAsRelocatableImpl()`.
  - Utilities: `createExtraSGPRs`, `createTotalNumVGPR`, `createInstPrefSize`, `createLit`, `foldAMDGPUMCExpr`, `printAMDGPUMCExpr`, `isLitExpr`, `getLitValue`, `getExprKind`.
  - Folding uses `KnownBits` analysis over generic MC expression trees and AMDGPU-specific target expressions to simplify constants/identities.
- Dependencies: `AMDGPUBaseInfo`, MC expression/assembler/streamer APIs, `KnownBits`, HSA kernel descriptor constants, subtarget info.
- Integration role: enables assembler-time symbolic computations for AMDGPU metadata/resource fields and preserves custom literal syntax through MC layers.
- Risks:
  - Expression evaluation depends on `MCContext` subtarget availability; missing STI can reduce simplification precision.
  - Known-bits folding is intentionally partial and depth-limited; incorrect simplification would be very hard to diagnose because it changes emitted constants silently.
  - Custom variants like `occupancy` encode backend resource math into MC expression evaluation, so assembler/object behavior must stay aligned with codegen resource policy.
- Study notes: the key mental model is “MC-time resource arithmetic.” `lit/lit64` are wrappers used to preserve literal treatment, while the other variants compute kernel/resource metadata fields.
