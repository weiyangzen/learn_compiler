## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCCodeEmitter.cpp`
- Purpose: ARM/Thumb MC layer encoder that turns `MCInst` into final instruction bits and emits relocation fixups when operands cannot be resolved immediately.
- Core class: `ARMMCCodeEmitter : MCCodeEmitter`, parameterized by `MCInstrInfo`, `MCContext`, and target endianness. `encodeInstruction` is the top-level emission path and delegates opcode-specific encoding to TableGen-generated `getBinaryCodeForInstr`.
- Important helpers: `getMachineOpValue`, `EncodeAddrModeOpValues`, many `get*OpValue` methods for branch targets, ADR forms, Thumb IT/VPT masks, ARM/Thumb/MVE/NEON/VFP addressing modes, shift encodings, register lists, and immediate packing. `addFixup` centralizes `MCFixup` creation and decides `PCRel`.
- Dependencies: heavily tied to `ARMAddressingModes.h`, `ARMBaseInfo.h`, `ARMFixupKinds.h`, `ARMMCAsmInfo.h`, MC core types, and generated `ARMGenMCCodeEmitter.inc`. Uses `MCSubtargetInfo` feature bits to switch between ARM, Thumb, Thumb2, MVE, Mach-O, etc.
- Integration role: sits between parsed/assembled `MCInst` and object writers. Its fixup kinds are consumed later by ELF/Mach-O/COFF backends; its register encodings and bit layouts must match TableGen descriptions and ABI/object-format relocation semantics.
- Notable behavior: Thumb BL/BLX encodings rewrite sign bits (`encodeThumbBLOffset`); NEON/VFP post-encoders patch ARM encodings into Thumb2 forms; Q-register encoding differs between NEON and MVE; PC-relative constant-pool/reference cases increment `MCNumCPRelocations`.
- Risks: many encoders assume prevalidated operands and use `assert`/`llvm_unreachable`; several comments note FIXME-level design debt where complex operands should have been pre-encoded earlier, especially around signed-zero distinctions and Thumb2 scaled immediates. A mismatch between fixup kind choice and object writer support will surface later as relocation failures.
- Study notes: follow `encodeInstruction` -> `getBinaryCodeForInstr` -> specific `get*OpValue` method for any opcode family. Pay attention to `TSFlags`/subtarget feature gating and to places where immediates are encoded as magnitude plus separate add/sub bit.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCTargetDesc.cpp`
- Purpose: main ARM MC target-description registration unit. It wires together asm info, register/instruction/subtarget info, streamers, printers, relocation info, instruction analysis, and code emitters.
- Important symbols: `ARM_MC::ParseARMTriple`, `createARMMCSubtargetInfo`, `createARMMCInstrInfo`, `createARMMCRegisterInfo`, `createARMMCAsmInfo`, `createARMMCRelocationInfo`, and `LLVMInitializeARMTargetMC`.
- Instruction-analysis logic: `ARMMCInstrAnalysis` customizes branch classification/evaluation, PC-relative memory address evaluation, and PLT entry discovery. `evaluateMemoryOperandAddress` decodes several ARM-specific addressing modes by inspecting `TSFlags`.
- Deprecation diagnostics: `getMCRDeprecationInfo`, `getMRCDeprecationInfo`, `getARMStoreDeprecationInfo`, `getARMLoadDeprecationInfo` encode assembler/disassembler warnings for legacy coprocessor instructions and deprecated register-list forms.
- Dependencies: generated `ARMGenRegisterInfo.inc`, `ARMGenInstrInfo.inc`, `ARMGenSubtargetInfo.inc`; ARM MC headers; `TargetRegistry`; CodeView register IDs; `Triple`.
- Integration role: canonical entry point for registering ARM MC services for ARM/Thumb, little/big endian variants. Other subsystems depend on these factories to get a coherent target pipeline.
- Risks: memory-address evaluation and PLT pattern matching are intentionally lightweight and pattern-based; if opcode forms or linker stubs change, tooling using `MCInstrAnalysis` can silently miss cases. Triple/feature parsing also composes strings manually, so behavior depends on exact feature naming conventions.
- Study notes: this file is the map of the ARM MC subsystem. When tracing how a target object is instantiated, start here. For analysis tooling, the most interesting code is `ARMMCInstrAnalysis`; for assembly setup, inspect the factory registrations in `LLVMInitializeARMTargetMC`.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCTargetDesc.h`
- Purpose: public declarations for the ARM MC target-description layer plus generated enum exposure for registers, instructions, and subtarget features.
- Important APIs: `ARM_MC::ParseARMTriple`, `initLLVMToCVRegMapping`, `isPredicated`, `isCPSRDefined`, `evaluateBranchTarget`, `createARMMCSubtargetInfo`, object-writer/streamer/backend/code-emitter factories, and Mach-O relocation-info creation.
- Inline utility: `ARM_MC::isLDMBaseRegInList` is a small generic helper for checking whether the base register appears in an LDM-style operand list.
- ARM-specific metadata: defines target operand types `OPERAND_VPRED_R` / `OPERAND_VPRED_N` and `ARM::isVpred`, plus `ARM::isCDECoproc`.
- Dependencies: only lightweight MC and support headers here, but it includes generated `ARMGen*Info.inc` at the end to publish symbolic enums.
- Integration role: shared contract between implementation files in `MCTargetDesc` and external consumers of ARM MC functionality.
- Risks: because it exposes generated enums/macros and low-level factories, small signature changes ripple broadly. Header ordering matters due to generated includes and macro-based declarations.
- Study notes: use this as the index of ARM MC entry points. If a symbol is implemented elsewhere in this subset, it is probably declared here first.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMachORelocationInfo.cpp`
- Purpose: Mach-O-specific `MCRelocationInfo` subclass that interprets ARM disassembler C API variant kinds.
- Important symbol: `ARMMachORelocationInfo::createExprForCAPIVariantKind`, which maps `LLVMDisassembler_VariantKind_ARM_HI16` / `_LO16` to ARM-specific `MCExpr` wrappers via `ARM::createUpper16` / `createLower16`.
- Dependencies: `ARMMCAsmInfo.h` for ARM expr constructors, `ARMMCTargetDesc.h`, LLVM C disassembler variant constants, `MCExpr`.
- Integration role: used by Mach-O disassembly/relocation tooling so variant-tagged symbolic references are reconstructed as the right ARM relocation expressions.
- Risks: only handles HI16/LO16 explicitly; all other kinds fall back to generic behavior. If additional ARM Mach-O variant kinds are introduced, they must be added here.
- Study notes: this is a narrow adapter layer, not the relocation writer itself. Pair it with `ARMMachObjectWriter.cpp` to understand both decode-side and encode-side Mach-O relocation handling.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMachObjectWriter.cpp`
- Purpose: Mach-O ARM object-writer backend that converts ARM fixups into Mach-O relocation entries, including scattered relocations and ARM-specific pair relocations.
- Core class: `ARMMachObjectWriter : MCMachObjectTargetWriter`, with `recordRelocation` as the main dispatch, assisted by `recordARMScatteredRelocation`, `recordARMScatteredHalfRelocation`, and `requiresExternRelocation`.
- Important mapping: `getARMFixupKindMachOInfo` translates `FK_*` and `ARM::fixup_*` kinds into Mach-O relocation types/sizes, განსაკუთრებით for BR24/Thumb BR22 and MOVW/MOVT half relocations.
- Dependencies: ARM fixup kinds, Mach-O format constants, assembler/symbol/object-streamer infrastructure, and thumb-function tracking in the assembler.
- Integration role: final ARM Mach-O relocation encoding stage. It consumes fixup kinds emitted by `ARMMCCodeEmitter` and produces relocation records that linkers understand.
- Notable behavior: handles section-difference/scattered relocations, MOVW/MOVT PAIR relocations, Thumb-function bit adjustments, and branch-island forcing via external relocations when local branch reach is insufficient.
- Risks: relocation correctness depends on delicate fixup-kind semantics, PC biases, and Thumb low-bit conventions. Unsupported fixup kinds error out here, so code-emitter/object-writer drift is dangerous. Many paths assume symbols in subtraction expressions are defined in fragments.
- Study notes: trace `recordRelocation` first. The half-relocation logic is the most ARM/Mach-O-specific piece, especially the overloaded `r_length` encoding for ARM/Thumb and MOVW/MOVT halves.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMTargetStreamer.cpp`
- Purpose: base ARM target streamer implementation shared across object/asm/null streamers, including constant-pool support, raw instruction-byte emission, and target attribute emission.
- Key state: `ARMTargetStreamer` owns `AssemblerConstantPools` and provides `addConstantPoolEntry`, `emitCurrentConstantPool`, and `emitConstantPools`.
- Important logic: `emitInst` serializes ARM or Thumb encodings into bytes while handling endian differences and Thumb 32-bit halfword ordering. `emitTargetAttributes` derives `.eabi_attribute` style metadata from `MCSubtargetInfo`.
- Dependencies: MC streamer/context/asm info, constant-pool support, ARM build attribute enums, target features from `ARMSubtargetInfo`.
- Integration role: abstraction point for per-format streamers. Generic behavior lives here; ELF/Mach-O/COFF subclasses override format-specific directives and metadata emission.
- Notable configuration mapping: `getArchForCPU`, `isV8M`, and the long `emitTargetAttributes` ladder translate feature bits into architecture profile, ISA usage, FPU/MVE/DSP/divide/unaligned/TZ/virtualization/PACBTI attributes.
- Risks: feature-to-attribute mapping is policy-heavy and easy to regress when new ARM extensions appear. `emitInst` is sensitive to suffix interpretation (`'\0'`, `'n'`, `'w'`) and byte ordering.
- Study notes: if investigating `.arch`, `.fpu`, `.eabi_attribute`, or constant-pool emission behavior, this is the file. The many no-op virtual methods define the target-streamer surface expected by object-format subclasses.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMUnwindOpAsm.cpp`
- Purpose: assembles ARM EHABI unwind directives into compact opcode byte streams.
- Core pieces: internal `UnwindOpcodeStreamer` writes bytes in EHABI-required MSB-to-LSB-within-word order; `UnwindOpcodeAssembler` methods emit register-save, VFP-save, SP-set, SP-adjust, and final packed records.
- Important behaviors: `EmitRegSave` chooses among compact one-byte, two-byte, and special RA-auth encodings; `EmitVFPRegSave` compresses runs of saved D registers; `EmitSPOffset` emits compact increments/decrements or ULEB128 form for large positive adjustments.
- Finalization: `Finalize` selects personality format (`pr0` vs `pr1`/`pr2` vs explicit personality), writes size/prefix bytes, reverses op groups using `OpBegins`, and pads trailing bytes with `FINISH`.
- Dependencies: `ARMEHABI` opcode constants and `encodeULEB128`.
- Integration role: utility beneath ARM exception-table emission, converting higher-level unwind directives into `.ARM.exidx`/EHABI compact model payload bytes.
- Risks: layout is format-sensitive: byte order within 32-bit words, opcode reversal, and size-word rounding all matter. Assertions enforce EHABI limits such as at most 256 extra words.
- Study notes: the unusual byte ordering is the key detail. Read `Finalize` together with `UnwindOpcodeStreamer::EmitByte` to understand why opcodes are stored in reverse-looking order.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMUnwindOpAsm.h`
- Purpose: declaration of the small stateful helper that accumulates ARM EHABI unwind opcodes before final packing.
- Key data members: `Ops` stores emitted bytes, `OpBegins` records boundaries between logical emitted opcode groups, and `HasPersonality` tracks whether an explicit personality routine was requested.
- Public API: `Reset`, `setPersonality`, `EmitRegSave`, `EmitVFPRegSave`, `EmitSetSP`, `EmitSPOffset`, `EmitRaw`, and `Finalize`.
- Internal helpers: `EmitInt8`, `EmitInt16`, `emitBytes` append encoded opcodes and update `OpBegins`.
- Dependencies: only ADT containers and fixed-width types in the header; implementation-specific EHABI knowledge stays in the `.cpp`.
- Integration role: reusable utility class used by unwind/emission code without exposing EHABI byte-packing details everywhere.
- Risks: correct `OpBegins` maintenance is essential because `Finalize` relies on those segment boundaries when reversing emission order.
- Study notes: compact header; most semantics live in the `.cpp`. The shape of the API makes it clear this object is meant for one unwind record at a time, with explicit `Reset` after `Finalize`.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMWinCOFFObjectWriter.cpp`
- Purpose: Windows ARM COFF object-writer backend that maps ARM fixups to PE/COFF relocation types.
- Core class: `ARMWinCOFFObjectWriter : MCWinCOFFObjectTargetWriter`, targeting `IMAGE_FILE_MACHINE_ARMNT`.
- Important mapping: `getRelocType` handles `FK_Data_4`, section relocations, Thumb branch relocations (`BRANCH20T`, `BRANCH24T`, `BLX23T`), and Thumb MOVW/MOVT relocation pairs (`MOV32T`). It also recognizes `VK_COFF_IMGREL32` and `ARM::S_COFF_SECREL`.
- `recordRelocation` suppresses emission for `fixup_t2_movt_hi16`, implying MOV32T uses a single recorded relocation for the pair.
- Dependencies: ARM fixup kinds, ARM COFF asm-info specifiers, COFF constants, generic MC object writer APIs.
- Integration role: final relocation selection for ARM Windows object emission, consuming fixups produced upstream by the assembler/code emitter.
- Risks: cross-section handling is strict and reports “Cannot represent this expression” for unsupported forms. `PCRel` is currently hardcoded false except in the cross-section special case, so this code assumes specific upstream normalization.
- Study notes: this file is small and policy-centric. Compare it with the much more elaborate Mach-O writer to see how much simpler COFF relocation modeling is for this target subset.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMWinCOFFStreamer.cpp`
- Purpose: ARM-specific WinCOFF streamer and target streamer, mainly for Windows unwind-info production and Thumb-function marking.
- Main classes: `ARMWinCOFFStreamer : MCWinCOFFStreamer` owns a `Win64EH::ARMUnwindEmitter`; `ARMTargetWinCOFFStreamer : ARMTargetStreamer` translates ARM Windows CFI directives into `WinEH::Instruction` records.
- Important methods: `emitWinEHHandlerData`, `emitWindowsUnwindTables`, `finishImpl`, and a family of `emitARMWinCFI*` methods for alloc/save/epilog/prolog/custom unwind opcodes.
- Dependencies: generic WinCOFF streamer infrastructure, `MCWin64EH` unwind encoding support, assembler state, and ARM target-streamer interface from `ARMMCTargetDesc.h`.
- Integration role: ties ARM assembly directives for Windows EH into `.xdata`/`.pdata` emission, and ensures Thumb functions are flagged in the assembler for relocation/codegen correctness.
- Notable logic: `emitARMWinUnwindCode` appends unwind ops either to the prolog or current epilog; save-mask emission compresses contiguous register ranges into compact unwind opcodes when possible; epilog ending can fold trailing NOP into specialized end opcodes.
- Risks: unwind encoding is stateful and sequencing-sensitive. Prolog/epilog boundaries, frame presence, and mask shape assumptions must match Windows ARM unwind ABI exactly. The code uses many asserts for mask legality.
- Study notes: if investigating `.seh_`-style ARM directives or WinEH emission, start here. The target streamer methods form the semantic bridge between parsed directives and low-level unwind tables.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/CMakeLists.txt`
- Purpose: build manifest for the `LLVMARMDesc` component library.
- Sources included: MC/descriptor/object-writer/streamer/unwind files for ARM target description, including both Mach-O and WinCOFF support and the code emitter.
- Link dependencies: `ARMInfo`, `ARMUtils`, `BinaryFormat`, `CodeGenTypes`, `MC`, `MCDisassembler`, `Object`, `Support`, `TargetParser`.
- Integration role: defines the boundary of the ARM target-description library and ensures the generated/linked dependencies required by files in this subset are present.
- Risks: if a source file starts depending on a new LLVM component and this list is not updated, link failures or missing symbol issues occur.
- Study notes: useful as a quick inventory of what belongs to the descriptor layer versus later codegen passes.

## `sources/llvm-project/llvm/lib/Target/ARM/MLxExpansionPass.cpp`
- Purpose: machine-function pass that expands floating-point `VMLA`/`VMLS`-style instructions into separate multiply and add/sub instructions when certain ARM core hazards make the fused form slower.
- Core pass: `MLxExpansion : MachineFunctionPass`, created by `createMLxExpansionPass()`. It inspects VFP/NEON machine instructions late in codegen.
- Important state/heuristics: `ForceExpand`, `ExpandLimit`, `NumExpand`, rolling window `LastMIs[4]`, `IgnoreStall`, and subtarget flags `isLikeA9` / `isSwift`.
- Hazard detection: `getAccDefMI`, `getDefReg`, `hasLoopHazard`, `hasRAWHazard`, and `FindMLxHazard` recognize accumulator chains, RAW stalls, self-loop hazards, and Swift/A9-like pipeline quirks.
- Expansion logic: `ExpandFPMLxInstruction` creates a temp virtual register, emits `VMUL*` then `VADD*`/`VSUB*`, preserves predication/lane operands, and erases the original MLx instruction.
- Dependencies: ARM machine opcode tables/instr info/subtarget info, machine register info, command-line flags, statistics.
- Integration role: microarchitecture-specific peephole/performance pass in the ARM backend, converting semantically equivalent instructions to avoid poor scheduling/retirement behavior.
- Risks: this is heuristic and target-model-specific; over-expansion can regress code size or performance on unaffected cores. It also assumes certain operand layouts for FP MLx instructions and relies on local MBB-only def/use tracing in several helpers.
- Study notes: read `FindMLxHazard` first to understand why expansion happens, then `ExpandFPMLxInstruction` for the exact replacement pattern. The reverse scan with a small MI history is central to the pass design.

## `sources/llvm-project/llvm/lib/Target/ARM/MVEGatherScatterLowering.cpp`
- Purpose: IR-level ARM MVE pass that lowers generic `llvm.masked.gather` / `llvm.masked.scatter` intrinsics into ARM MVE-specific gather/scatter intrinsics, while also rewriting address expressions into forms that MVE supports efficiently.
- Core pass: `MVEGatherScatterLowering : FunctionPass`, gated by `EnableMaskedGatherScatters` and `ARMSubtarget::hasMVEIntegerOps()`.
- Major responsibilities: legality checks (`isLegalTypeAndAlignment`), pointer decomposition (`lookThroughBitcast`, `decomposePtr`, `decomposeGEP`, `computeScale`), constant/increment analysis (`getIfConst`, `getVarAndConst`), direct lowering (`lowerGather`, `lowerScatter`), and address-loop optimizations (`optimiseAddress`, `optimiseOffsets`, `pushOutAdd`, `pushOutMulShl`, `foldGEP`).
- Important lowering variants: base-pointer gathers/scatters, base+offset forms, predicated/unpredicated forms, extending/truncating integration, incrementing “writeback” forms, and special QI-style incrementing patterns for loop IVs.
- Dependencies: LoopInfo, TargetPassConfig/TargetMachine/ARMSubtarget, DataLayout, IRBuilder, ARM MVE intrinsics, pattern matching, local simplification utilities.
- Integration role: canonicalization bridge between target-independent masked memory IR and target-specific MVE intrinsics expected by later ARM lowering/isel.
- Risks: many transformations rely on narrow structural patterns: simple GEPs, fixed vector sizes, loop-header PHIs, constant increments, and offset-width safety. Failed pattern matches conservatively bail out, but incorrect offset overflow reasoning would miscompile. The pass mutates loop IV/address structure, so use-def and dominance assumptions matter.
- Study notes: the main mental split is “can this become base+vector-offset?” vs “can this become vector-of-pointers or incrementing writeback?”. `decomposeGEP` and `tryCreateIncrementingWBGatScat` are the most ARM-specific pieces.

## `sources/llvm-project/llvm/lib/Target/ARM/MVELaneInterleavingPass.cpp`
- Purpose: IR-level MVE preparation pass that inserts shuffle-based lane interleaving around extend/truncation-heavy vector code so later lowering can use MVE top/bottom lane move instructions (`VMOVL*`/`VMOVN*`) efficiently.
- Core pass: `MVELaneInterleaving : FunctionPass`, enabled by `EnableInterleave` and requiring MVE integer ops in the subtarget.
- Main algorithm: `tryInterleave` starts from vector truncs or add reductions, walks the connected DAG of allowed vector ops/intrinsics, collects extend leaves, trunc sinks, reductions, and other leaf operands, then inserts input/output shuffles if the pattern is type-compatible and profitable.
- Profitability logic: `isProfitableToInterleave` avoids cases where loads/stores can already absorb extends/truncs cheaply, while preferring conversions that remove expensive FP extends or expose useful multiply patterns.
- Supported graph nodes: integer/fp extends and truncs, arithmetic/shifts/comparisons/selects, some math intrinsics (`abs`, min/max, saturating ops, `fma`, rounding ops), vector reduce add, and splat-like shuffles.
- Dependencies: TargetPassConfig/ARMSubtarget, IRBuilder, set vectors, intrinsic IDs.
- Integration role: transforms generic vector IR into a lane order better suited for MVE’s half-vector extension/narrowing instruction model before instruction selection.
- Risks: pattern acceptance is deliberately conservative; unsupported ops abort the whole candidate region. Correctness depends on the shuffle masks (`LeafMask`, `TruncMask`) and on assumptions about element counts/bitwidths. Profitability is heuristic, not cost-model-driven.
- Study notes: this pass is about data layout, not arithmetic changes. The key idea is “shuffle once around a whole blob” instead of emitting many per-op widen/narrow operations later.
