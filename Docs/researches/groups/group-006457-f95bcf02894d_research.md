## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.h`

`SIInstrInfo` is the central AMDGPU backend instruction-info interface for the SI/GCN family. It extends generated instruction metadata (`AMDGPUGenInstrInfo`) with target-specific legality checks, opcode/property classification, branch analysis and insertion, spill/load/store helpers, pseudo expansion, post-RA hazard handling, waitcnt handling, operand legalization, scalar-to-vector lowering, constant-bus/immediate encoding checks, and MIR serialization hooks. The header also exposes small utility types used by legalization passes, notably `SIInstrWorklist` and `V2PhysSCopyInfo`.

Important symbols and configuration:
- `DefaultMemoryClusterDWordsLimit` and MMO target flags `MONoClobber`, `MOLastUse`, `MOCooperative`, `MOThreadPrivate` annotate AMDGPU-specific memory semantics.
- `SIInstrWorklist` manages rewrite queues plus a deferred set, implying multi-phase instruction mutation.
- `TargetOperandFlags` defines ELF/relocation-flavored operand encodings such as `MO_GOTPCREL32_HI`, `MO_REL64`, `MO_FAR_BRANCH_OFFSET`, `MO_ABS64`.
- `BranchPredicate` plus `getBranchOpcode`/`getBranchPredicate` encode SCC/VCC/EXEC-based branch semantics.
- The class stores `SIRegisterInfo`, `GCNSubtarget`, `TargetSchedModel`, and lazily built `AMDGPUMIRFormatter`, showing tight coupling to register banking, subtarget generation, scheduling, and MIR text I/O.

Dependencies visible here are LLVM CodeGen core types (`MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, `LiveIntervals`, `ScheduleHazardRecognizer`, `MachineMemOperand`, etc.) and AMDGPU-specific headers (`AMDGPUMIRFormatter.h`, `AMDGPUMCTargetDesc.h`, `SIRegisterInfo.h`, `AMDGPUBaseInfo.h`). Generated opcode/descriptor content comes from `AMDGPUGenInstrInfo.inc`, so many helpers rely on `TSFlags` bits such as `SIInstrFlags::SALU`, `VALU`, `MUBUF`, `FLAT`, `IsAtomicRet`, `WQM`, `Spill`, `DPP`, `IsMAI`, `FPClamp`, and many others.

Integration role:
- This is the main semantic layer consumed by instruction selection aftermath, peepholes, scheduling, RA, spill code, pseudo lowering, control-flow lowering, and MIR parsing/printing.
- The huge family of `is*` predicates is effectively the ABI between TableGen-emitted opcode descriptors and later backend passes.
- Public helpers like `legalizeOperands`, `moveToVALU`, `expandPostRAPseudo`, `insertBranch`, `analyzeCompare`, `foldMemoryOperandImpl`, and hazard recognizer constructors indicate this class is active across most late backend phases.

Risks and maintenance hotspots:
- The class is very broad; correctness depends on consistency between hardcoded switch-based opcode logic and `TSFlags`/TableGen metadata.
- Comments explicitly call out sync requirements with generated mappings and hardware behavior, e.g. barrier behavior, soft waitcnt opcodes, true16/fake16 operand rules, scratch/flat ambiguity.
- Many helpers encode architecture-generation subtleties (`gfx11`, `gfx12+`, packed math, MFMA/WMMA/SWMMAC, barrier split instructions). Subtarget drift can easily break legality or scheduling.
- Several methods mutate CFG or insert waterfall/readlane copies, so pass ordering and SSA assumptions matter; comments note SSA-only assumptions for some EXEC-tracking helpers.
- Some APIs are conservatively named and intentionally over-approximate (`mayAccessScratch`, `hasUnwantedEffectsWhenEXECEmpty`), which is safe but can inhibit optimization.

Study notes:
- Read this file as an index of backend responsibilities rather than implementation detail; clusters of methods reveal optimization domains: branch/control flow, memory/spills, scalar/vector legalization, encoding legality, scheduling/hazards, EXEC uniformity.
- The opcode-classification helpers are especially important because later passes likely depend on them instead of re-inspecting descriptors directly.
- The free functions at the end (`getVRegSubRegDef`, `execMayBeModifiedBeforeUse`, namespace `AMDGPU` opcode-mapping helpers) are part of the same semantic surface and bridge between machine SSA reasoning and generated mapping tables.
- `SI::KernelInputOffsets` exposes fixed ABI offsets for kernel input buffer fields, which is small but directly ABI-relevant.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.td`

This TableGen source is the declarative backbone behind AMDGPU SI instruction metadata, operand parsing/printing, SelectionDAG node definitions, instruction-family mappings, and reusable VOP/VINTRP profile machinery. It does not define only instructions; it also defines the classification data and generated lookup tables that `SIInstrInfo.h/.cpp` consume.

Important symbols and configuration:
- `SIEncodingFamily` enumerates encoding families/subtarget columns for generated MC opcode mapping; the comment says it must stay in sync with `SIInstrInfo.cpp` and `getMCOpcodeGen`.
- `GFXGen` plus `GFX13Gen`, `GFX12Gen`, `GFX11Gen`, etc. package assembler predicates, decoder namespaces, suffixes, and encoding-family ids per generation.
- Numerous `SDNode`, `SDTypeProfile`, and `PatFrag` definitions describe AMDGPU-specific DAG nodes for buffer/tbuffer/sbuffer loads and stores, atomics, d16 loads, LDS/glue forms, prefetch, denorm mode, and MFMA optimizations.
- Operand/modeling infrastructure is extensive: custom operands (`SOPPBrTarget`, `SplitBarrier`, `SendMsg`, `SWaitCnt`, `DepCtr`), named-bit/int operands (`gds`, `Clamp`, `CPol`, `DMask`, `ByteSel`, wait fields), parser classes for bool regs and input modifiers, and many `SDNodeXForm` converters for immediate rewriting.
- The large `VOPProfile` family computes destination/source register operands, modifier operand types, asm strings, DPP/SDWA/VOP3 variants, extension availability, clamp/omod support, and packed/true16 behavior from a type tuple. `VOPProfile_True16` and `VOPProfile_Fake16` specialize true 16-bit vs fake16 encodings.
- Mapping tables such as `getVOPe64`, `getVOPe32`, `getSDWAOp`, `getDPPOp32`, `getMCOpcodeGen`, `getGlobalSaddrOp`, `getFlatScratchInst*`, `getVCMPXOpFromVCMP`, and VOPD tables are ABI/tooling relevant because they drive opcode translation across encodings and subtargets.

Dependencies visible here:
- Includes `SIInstrFormats.td`, `VIInstrFormats.td`, then later `SIInstructions.td`, `DSInstructions.td`, `MIMGInstructions.td`, so this file is a central coordinator rather than a leaf definition file.
- It relies on many preexisting TableGen classes/macros from LLVM backend infrastructure: `MnemonicAlias`, `PredicateControl`, `SDNode`, `ComplexPattern`, `InstrMapping`, `GenericTable`, `SearchIndex`, `RegisterOperand`, `OperandWithDefaultOps`, `PatFrag`, and target-specific register classes/operands defined elsewhere.

Integration role:
- This file generates instruction descriptors, asm parser/printer behavior, SelectionDAG patterns, and lookup tables consumed by C++ helpers such as opcode conversion and legality checks.
- It is the schema that aligns assembler syntax, machine instruction flags/operands, and DAG selection behavior across GPU generations.
- The VOP profile system reduces duplication for the massive matrix of scalar/vector, packed, DPP, SDWA, VOP3, VOP3P, true16/fake16, and modifier-bearing instruction variants.

Risks and maintenance hotspots:
- Multiple explicit “must be kept in sync” comments indicate fragile cross-file contracts, especially `SIEncodingFamily` and generated mapping columns.
- The profile/meta-programming layer is dense. Small changes to helpers like `getVOP3SrcForVT`, `getSrc0Mod`, `getHasSDWA`, or `VOPProfile` fields can silently affect many emitted instructions.
- True16/fake16 handling is subtle and duplicated across classes; the file even warns that some profile classes do not inherit from `VOPProfile_True16`, so edits must be mirrored manually.
- Operand parsing/printing rules mix syntax and encoding constraints; mistakes can create assembler/disassembler mismatches or allow invalid machine operands.
- Mapping tables for opcode conversion, scratch/global address mode transforms, MFMA/VOPD lookup, and cache policy extraction are critical generated metadata; stale rows can break legalization and pseudo expansion in non-obvious ways.

Study notes:
- Read top-down in layers: subtarget ids, DAG nodes/pattern fragments, operand definitions, immediate transforms, complex selectors, then VOP meta-classes and mapping tables.
- The most consequential part for understanding later generated instruction records is `VOPProfile`; it explains how operand classes, modifier operands, asm syntax, and extension availability are derived.
- The “glue” load/store/atomic patterns are notable because they encode M0-coupled local/region memory forms, which matters for DS/LDS selection.
- The generic tables near the end are key bridges into C++: they are likely queried by helpers declared in `SIInstrInfo.h` under `namespace AMDGPU`.
