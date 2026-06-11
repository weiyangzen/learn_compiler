## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.td`
- Purpose: primary TableGen source for 32-bit CSKY instruction selection, operand encoding/decoding, pseudo ops, custom DAG nodes, and many SelectionDAG patterns.
- Important symbols/configuration: defines CSKY-specific SDNodes like `CSKY_CALL`, `CSKY_TAIL`, `CSKY_LOAD_ADDR`, many operand classes (`uimm*`, `simm*`, `oimm*`, `br_symbol`, `constpool_symbol`, `data_symbol`), pattern helpers (`LdPat`, `StPat`, `LdrPat`, `StrPat`), and feature gating through predicates such as `iHasE2`, `iHas2E3`, `iHas3E3r1`, `iHasMP1E2`.
- Dependencies: includes `CSKYInstrFormats.td`, then later includes 16-bit, FPUv1, FPUv2, and alias files; relies on target flags/specifiers from `CSKYII` and fixup names consumed by MC emission/disassembly.
- Integration role: this file is the semantic center of the backend, binding LLVM IR/DAG forms to concrete opcodes, assembler syntax, relocatable symbol operands, and compressed/pseudo instruction expansion entry points.
- Risks: much behavior is implicit in operand predicates and `Pat` ordering; small changes can silently alter instruction selection, relocation choice, or immediate legality. Pseudos like `SPILL_CARRY`, `RESTORE_CARRY`, `LOAD_PAIR`, `STORE_PAIR`, `ISEL32`, and relaxation-facing branch pseudos depend on later C++ lowering/legalization paths.
- Study notes: follow the file in layers: custom SDNodes and xforms first, operand/fixup-bearing symbol classes second, real opcode definitions third, and the pattern section last. The load/store and branch multiclasses are the best map of how CSKY addressing and compare/branch lowering work.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo16Instr.td`
- Purpose: defines 16-bit CSKY ISA instructions, 16-bit specific branches and constant-pool loads, and compression mappings from 32-bit instructions.
- Important symbols/configuration: adds `CSKY_NIE` and `CSKY_NIR` SDNodes, 16-bit symbol operands `br_symbol_16bit` and `constpool_symbol_16bit`, many `R16_*`/`I16_*` instructions, and `CompressPat` rules mapping 32-bit opcodes to 16-bit encodings.
- Dependencies: includes `CSKYInstrFormats16Instr.td`; reuses operand classes and pattern multiclasses defined in `CSKYInstrInfo.td`, so it is not standalone.
- Integration role: provides the short-encoding half of the backend. The compression table is especially important because it teaches TableGen how post-isel compression can replace 32-bit ops with 16-bit equivalents when register/immediate constraints match.
- Risks: many instructions are limited to `sGPR` or `mGPR`; register-class mismatch is the main hidden constraint. Constant materialization is marked as a temporary workaround for `e801`, so it is likely fragile or suboptimal.
- Study notes: read the compression section after the real opcode definitions; it makes the architectural split between 32-bit semantic ops and 16-bit encodings much clearer.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfoF1.td`
- Purpose: TableGen definitions for CSKY floating-point v1/v2-style instruction sets, including arithmetic, conversions, loads/stores, compare/branch/select lowering, and GPR/FPR bitcasts.
- Important symbols/configuration: defines `CSKY_BITCAST_TO_LOHI` and `CSKY_BITCAST_FROM_LOHI`, FP immediate xforms, FPU constant-pool operand `fconstpool_symbol`, FPU register-sequence operands, and large predicate-gated families like `HasFPUv2_SF` and `HasFPUv2_DF`.
- Dependencies: includes `CSKYInstrFormatsF1.td`; reuses generic branch/select machinery from the main instruction file and relies on integer-side `BT32`, `BF32`, `MVC32`, `MVCV32`.
- Integration role: bridges LLVM floating DAG ops to older CSKY FP encodings while reusing the integer condition-code machinery. It also defines how FP values move to/from GPRs for ABI and lowering purposes.
- Risks: FP compare lowering is dense and duplicated across ordered/unordered cases; mistakes here would show up as wrong NaN semantics or inverted select/branch behavior. Some double-precision register moves are `isCodeGenOnly`, so assembly/parser behavior differs from generated code paths.
- Study notes: the `BRCond_Bin*` multiclasses are the core logic for FP comparisons; read them before scanning the many instantiated condition-code cases.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfoF2.td`
- Purpose: TableGen definitions for newer FPUv3-style floating-point instructions, including scalar arithmetic, fused operations, loads/stores, compare/select, and conversion pipelines.
- Important symbols/configuration: defines FPUv2 register-sequence operands `regseq_f2`/`regseq_d2`, `FPR32Op`/`FPR64Op`, `f2FSEL`, `f2FCMP*`, `f2FF*` conversion families, and many `HasFPUv3_SF`/`HasFPUv3_DF` gated patterns.
- Dependencies: includes `CSKYInstrFormatsF2.td`; reuses main-file load/store pattern multiclasses, `CSKY_BITCAST_*` nodes from F1, and integer compare/branch instructions for condition propagation.
- Integration role: this is the newer FP lowering surface for v3 hardware, especially around fused multiply-add/subtract, zero-compare opcodes, and FP select lowering directly into `f2FSEL`.
- Risks: the file mixes semantic conversions (`sint_to_fp`, `fp_to_sint`) with representation moves (`fmtvr`, `fmfvr`) and with multiple rounding modes; regressions here would likely be silent miscompiles. Zero-compare select patterns intentionally swap true/false operands in some cases, which is easy to break.
- Study notes: group the file mentally into arithmetic, memory, move/bitcast, conversion, and compare/select blocks; otherwise the large number of `f2`-prefixed opcodes is hard to track.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYMCInstLower.cpp`
- Purpose: lowers `MachineInstr` to `MCInst` for asm/object emission.
- Important symbols/configuration: `CSKYMCInstLower::Lower`, `lowerOperand`, and `lowerSymbolOperand`; `lowerSymbolOperand` maps `CSKYII` machine operand flags to `CSKY::Specifier` variants such as `S_GOT`, `S_GOTOFF`, `S_ADDR_HI16`, `S_ADDR_LO16`.
- Dependencies: uses `AsmPrinter`, `MCContext`, `MCSymbolRefExpr`, and `MCSpecifierExpr`; depends directly on flag definitions from `CSKYBaseInfo.h` and specifier enum from `CSKYMCAsmInfo.h`.
- Integration role: this is the handoff from machine codegen to MC layer. Its specifier mapping must match both TableGen operand target flags and ELF relocation selection in the object writer.
- Risks: the `switch` is intentionally exhaustive and `llvm_unreachable` on unknown flags/types. Adding a new relocation/specifier in TableGen or lowering requires updating this file or assembly emission will crash.
- Study notes: compare this file with `CSKYELFObjectWriter.cpp` and `CSKYMCAsmInfo.cpp`; together they define the full symbol-flag to printed-syntax to relocation pipeline.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYMCInstLower.h`
- Purpose: declaration for the `CSKYMCInstLower` helper class.
- Important symbols/configuration: stores `MCContext &Ctx` and `AsmPrinter &Printer`, and exposes `Lower`, `lowerOperand`, and `lowerSymbolOperand`.
- Dependencies: only forward declarations; implementation details live in the `.cpp`.
- Integration role: used by the asm printer path as the narrow interface between `MachineInstr` and `MCInst`.
- Risks: none in isolation; correctness entirely depends on the `.cpp` implementation and consistency with downstream MC consumers.
- Study notes: useful mainly as the API summary for the lowering stage.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYMachineFunctionInfo.h`
- Purpose: stores CSKY-specific per-`MachineFunction` state.
- Important symbols/configuration: tracks `GlobalBaseReg`, whether condition register spills occurred (`SpillsCR`), varargs frame index/save size, callee-save spill area size, LR spill status, and a monotonic `PICLabelUId`.
- Dependencies: derives from `MachineFunctionInfo`; clone support uses `DestMF.cloneInfo`.
- Integration role: this is the backend’s scratch state for frame lowering, PIC lowering, varargs handling, and CR/LR save decisions. It is instantiated by `CSKYTargetMachine::createMachineFunctionInfo`.
- Risks: almost all fields are plain mutable scalars with no invariants enforced. If a pass forgets to initialize one of them, later frame or PIC code may silently make wrong assumptions.
- Study notes: pair this with frame-lowering and call-lowering code elsewhere in the backend; this header tells you what state those passes are expected to communicate.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.cpp`
- Purpose: implements register masks, reserved registers, callee-save policy, and frame-index elimination.
- Important symbols/configuration: `getCallPreservedMask`, `getFrameRegister`, `getReservedRegs`, `getCalleeSavedRegs`, static helper `IsLegalOffset`, and `eliminateFrameIndex`.
- Dependencies: depends on `CSKYSubtarget` feature queries, frame-lowering queries, generated reginfo tables, and instruction helpers from `CSKYInstrInfo`.
- Integration role: central to stack/frame access legalization. `eliminateFrameIndex` also expands the carry-register pseudos `SPILL_CARRY` and `RESTORE_CARRY` into concrete loads/stores and bit tests before finishing FI elimination.
- Risks: offset legality is tied to `TSFlags & CSKYII::AddrModeMask`; if TableGen address modes change without updating `IsLegalOffset`, stack references can be mis-encoded. The carry spill/restore expansion has separate `E2` and pre-`E2` paths and is a likely source of backend-only bugs.
- Study notes: `eliminateFrameIndex` is the most important routine here. Follow its control flow in three phases: special pseudo expansion, frame-index reference computation, then large-offset scratch-register synthesis.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.h`
- Purpose: declaration of the target register-info implementation.
- Important symbols/configuration: overrides scavenging requirements, reserved-reg queries, frame-register selection, callee-save lists, and FI elimination.
- Dependencies: inherits generated `CSKYGenRegisterInfo`.
- Integration role: defines the interface contract that the codegen pipeline uses for register allocation and stack slot materialization.
- Risks: the header advertises that register scavenging and FI scavenging are always required; this backend expects those generic services to be available.
- Study notes: use this as the quick checklist of register-info hooks the backend customizes.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.td`
- Purpose: TableGen source for CSKY GPR/FPR register definitions, register tuples, alt names, DWARF numbers, and register classes.
- Important symbols/configuration: defines GPRs `R0`-`R31`, pseudo `R32` for tuple formation, carry register `C`, subregister indices, floating registers `F*_32/_64/_128`, tuple class `GPRTuple`, and classes `GPR`, `sGPR`, `mGPR`, `GPRSP`, `GPRPair`, `CARRY`, `FPR32/64/128`, and short variants.
- Dependencies: consumed by generated register info, disassembler decode tables, inst printer naming, and register-class constraints in TableGen instruction files.
- Integration role: this is the canonical register model for the entire backend. Allocation preference order is encoded directly in register-class member ordering, which matters for code quality.
- Risks: alt names are ABI-visible and also used by the printer/parser. The comment about `CSKYFReg64` aliasing 32-bit subregs is important: parser/coercion logic elsewhere must compensate for overlapping names.
- Study notes: pay attention to class membership boundaries: `mGPR` is `R0-R7`, `sGPR` is `R0-R15` with ABI-oriented ordering, and `GPRPair` is built from sliding tuples rather than explicit pair regs.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSelectionDAGInfo.cpp`
- Purpose: constructs the target-specific `SelectionDAGGenTargetInfo` wrapper using generated SDNode descriptors.
- Important symbols/configuration: `CSKYSelectionDAGInfo()` initializes with `CSKYGenSDNodeInfo`; destructor is defaulted.
- Dependencies: generated include `CSKYGenSDNodeInfo.inc`.
- Integration role: supplies target DAG node metadata to the broader SelectionDAG framework and is owned by `CSKYSubtarget`.
- Risks: minimal in this file; any real behavior lives in generated tables and target lowering code.
- Study notes: mostly boilerplate, but it confirms this backend uses generated SDNode info rather than custom DAG target-info hooks.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSelectionDAGInfo.h`
- Purpose: declaration of the target `SelectionDAGTargetInfo` wrapper and the generated SDNode enum export.
- Important symbols/configuration: includes `GET_SDNODE_ENUM` before `CSKYGenSDNodeInfo.inc`.
- Dependencies: consumed by subtarget construction and any code referring to generated CSKY DAG node IDs.
- Integration role: exposes the generated node namespace to the rest of the backend.
- Risks: none locally.
- Study notes: the include order matters because the generated file serves two purposes here and in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSubtarget.cpp`
- Purpose: initializes per-function subtarget state and constructs owned lowering components.
- Important symbols/configuration: `initializeSubtargetDependencies` hard-resets a large matrix of booleans before `ParseSubtargetFeatures`, constructor builds `FrameLowering`, `InstrInfo`, `TLInfo`, and `TSInfo`, and `useHardFloatABI()` reconciles target-option ABI with subtarget defaults.
- Dependencies: generated `CSKYGenSubtargetInfo.inc`, `CSKYSelectionDAGInfo`, and target-lowering/frame-lowering classes.
- Integration role: this is the authoritative source of feature bits and subtarget-owned helper objects. Every later instruction predicate or feature query depends on this initialization being correct.
- Risks: the feature reset list is long and manual; newly added booleans are easy to forget, causing state leakage across subtargets. `useHardFloatABI()` can override parsed defaults based on `TargetOptions`, so ABI behavior is not solely feature-string driven.
- Study notes: the first function is the key. It shows exactly which backend capabilities are modeled as booleans and which ones are expected to come from generated feature parsing.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSubtarget.h`
- Purpose: declares the CSKY subtarget object, owned helper components, processor-family enum, and all backend feature accessors.
- Important symbols/configuration: stores `FrameLowering`, `RegInfo`, `InstrInfo`, `TLInfo`, `TSInfo`, processor-family enum values like `CK801`/`CK860V`, and a large set of booleans covering ISA generations, float units, DSP/vector features, ABI modes, and misc extensions.
- Dependencies: includes frame lowering, isel lowering, instr info, register info, and generated subtarget info.
- Integration role: this class is the feature-query hub used across instruction definitions, asm streamer attribute emission, register policy, and lowering decisions.
- Risks: heavy duplication between boolean fields, generated features, and convenience accessors. Semantic overlap like `hasFPUv2()`, `hasAnyFloatExt()`, `useHardFloat()`, and `useHardFloatABI()` can obscure which condition a caller really needs.
- Study notes: treat the accessors as the public contract; the raw booleans show the backend’s feature vocabulary.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetMachine.cpp`
- Purpose: registers the CSKY target machine, builds per-function subtargets, creates machine-function info, and installs target-specific passes.
- Important symbols/configuration: `LLVMInitializeCSKYTarget`, `getSubtargetImpl(const Function&)`, `createMachineFunctionInfo`, and inner `CSKYPassConfig` with `addIRPasses`, `addInstSelector`, `addPreEmitPass`.
- Dependencies: depends on target registration, constant-island and DAG isel passes, `CSKYMachineFunctionInfo`, `CSKYTargetObjectFile`, and `CSKYSubtarget`.
- Integration role: top-level backend entry point for LLVM’s codegen pipeline. It controls subtarget caching keying by `target-cpu`, `tune-cpu`, and `target-features`, and wires in atomic expansion plus the CSKY constant-island pass.
- Risks: subtarget cache key is raw string concatenation of CPU, tune CPU, and feature string; practically fine, but brittle if separators ever matter. Hard-float without FP extension only emits a warning to `errs()` rather than hard failing, so misconfiguration degrades silently.
- Study notes: the pass pipeline is short and instructive: generic atomic expansion, CSKY DAG isel, then a pre-emit constant-islands pass.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetMachine.h`
- Purpose: declaration of the `CSKYTargetMachine`.
- Important symbols/configuration: owns `TLOF`, a mutable `SubtargetMap`, and overrides `createPassConfig`, `getSubtargetImpl`, `getObjFileLowering`, and `createMachineFunctionInfo`.
- Dependencies: includes `CSKYSubtarget` and generic target-machine base classes.
- Integration role: container for backend-global state plus the factory for per-function subtargets.
- Risks: the deleted no-arg `getSubtargetImpl()` is deliberate and important; callers must be per-function aware because there is no safe default subtarget.
- Study notes: the header makes the backend’s object ownership model clear: one target machine, many cached subtargets.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetObjectFile.cpp`
- Purpose: sets CSKY ELF exception-handling encodings.
- Important symbols/configuration: `Initialize` sets `LSDAEncoding`, `PersonalityEncoding`, and `TTypeEncoding` to DWARF PC-relative 4-byte forms, with personality and type info marked indirect.
- Dependencies: extends `TargetLoweringObjectFileELF`.
- Integration role: affects emitted EH metadata layout and relocation style for CSKY ELF binaries.
- Risks: very small surface, but EH interoperability depends on these exact encodings matching runtime expectations.
- Study notes: this is the EH policy file; no other object-file customization appears here.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetObjectFile.h`
- Purpose: declaration of the CSKY ELF object-file lowering class.
- Important symbols/configuration: single override of `Initialize`.
- Dependencies: generic ELF object-file lowering APIs.
- Integration role: hook point used by `CSKYTargetMachine`.
- Risks: none locally.
- Study notes: mostly a marker type.

## `sources/llvm-project/llvm/lib/Target/CSKY/Disassembler/CMakeLists.txt`
- Purpose: builds the `LLVMCSKYDisassembler` component.
- Important symbols/configuration: compiles `CSKYDisassembler.cpp`, links against `CSKYInfo`, `MCDisassembler`, and `Support`, and adds the library to the `CSKY` component.
- Dependencies: LLVM build-system component graph.
- Integration role: enables disassembly support as a separable target library.
- Risks: none in logic; only build linkage.
- Study notes: useful for locating the exact library boundary for disassembly support.

## `sources/llvm-project/llvm/lib/Target/CSKY/Disassembler/CSKYDisassembler.cpp`
- Purpose: implements instruction decoding from bytes to `MCInst`.
- Important symbols/configuration: register decoder tables for GPR/FPR classes, many operand decoders (`decodeUImmOperand`, `decodeSImmOperand`, `DecodeRegSeqOperand*`, `decodeLRW16Imm8`, `decodeJMPIXImmOperand`), FPUv3 table probing in `decodeFPUV3Instruction`, and top-level `getInstruction`.
- Dependencies: generated decoder tables from `CSKYGenDisassemblerTables.inc`, register definitions from generated headers, and feature bits from `MCSubtargetInfo`.
- Integration role: inverse of code emission/TableGen encodings. It decides 16-bit vs 32-bit decode by inspecting the top two bits of the first halfword, tries FPUv3 tables first for 32-bit instructions, and applies one post-decode fixup for `INS32`.
- Risks: the 16/32-bit split and FPUv3 predecode heuristic are architecture-critical. The manual `INS32` operand rewrite implies the raw table encoding shape does not match the printed semantic operand directly.
- Study notes: the register-sequence decoders mirror the `regseq` operand definitions in TableGen; comparing both sides is a good way to understand encoded register-list operands.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMCSKYDesc` MC/descriptor library.
- Important symbols/configuration: includes asm backend, ELF writer/streamer, inst printer, asm info, target desc, code emitter, and target streamer sources; links `CSKYInfo`, `CodeGenTypes`, `MC`, `Support`, `TargetParser`.
- Dependencies: LLVM MC layer and target-parser infrastructure.
- Integration role: this is the core MC support library consumed by assembler, disassembler, object emission, and asm printing.
- Risks: none in logic.
- Study notes: this file delineates what LLVM treats as the CSKY MC surface.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYAsmBackend.cpp`
- Purpose: assembler backend for fixup definition, application, relaxation, and nop emission.
- Important symbols/configuration: `getFixupKindInfo`, `adjustFixupValue`, `fixupNeedsRelaxationAdvanced`, `evaluateFixup`, `applyFixup`, `mayNeedRelaxation`, `relaxInstruction`, and `shouldForceRelocation`.
- Dependencies: `CSKYFixupKinds.h`, relocation/fixup names from `CSKY` namespace, MC assembler fragments, and subtarget feature bits.
- Integration role: converts symbolic fixups into encoded bitfields, decides when branches and literal loads must relax, and chooses pseudo-to-real relaxed opcodes like `BR16 -> BR32`, `LRW16 -> LRW32`, `JBT16 -> JBT32/JBT_E`.
- Risks: this file encodes many ISA-specific layout quirks manually, especially split-field 16-bit `lrw` and constant-pool relocations relative to `AlignDown(PC, 4)`. Any mismatch with emitter/TableGen bit layouts causes broken binaries rather than obvious compiler errors.
- Study notes: `evaluateFixup` is unusually important; it pre-seeds PC-relative literal-load fixups to compensate for alignment semantics and assembler stretch, which is easy to miss when debugging relocation bugs.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYAsmBackend.h`
- Purpose: declaration of the CSKY assembler backend.
- Important symbols/configuration: exposes overrides for fixup evaluation/application, relaxation checks, nop writing, and object-writer creation.
- Dependencies: `MCAsmBackend`, subtarget info, fixup kinds.
- Integration role: declares the MC-layer policy surface implemented in the `.cpp`.
- Risks: constructor ignores both `STI` and `MCTargetOptions` except for setting little-endian mode; any future backend behavior that should depend on them must be wired explicitly.
- Study notes: use this header to see the exact MC hook set the target customizes.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYBaseInfo.h`
- Purpose: small shared target definitions used across codegen and MC layers.
- Important symbols/configuration: `CSKYII::AddrMode` enum, target operand flags `MO_*`, `AddrModeMask`, and custom `CSKYOp::OperandType` values.
- Dependencies: includes `CSKYMCTargetDesc.h` and `MCInstrDesc.h`.
- Integration role: common vocabulary tying together TableGen TSFlags, frame-index legality checks, MC lowering, and custom operand typing.
- Risks: comments say definitions must match `CSKYInstrFormats.td`; drift between this header and TableGen would corrupt address-mode decoding and relocation handling.
- Study notes: this is the smallest but most cross-cutting file in the subset.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFObjectWriter.cpp`
- Purpose: maps MC fixups/specifiers to CSKY ELF relocation types.
- Important symbols/configuration: `CSKYELFObjectWriter::getRelocType`, `needsRelocateWithSymbol`, and `createCSKYELFObjectWriter`; handles both generic `FK_Data_4` and target fixup kinds, including TLS, GOT, PLT, DOFFSET, and PC-relative branch/literal relocations.
- Dependencies: uses fixup enums, specifier kinds from `CSKYMCAsmInfo.h`, ELF constants, and `MCSymbolELF` for TLS symbol typing.
- Integration role: final relocation selection stage for object emission. It must agree with `CSKYMCInstLower` specifiers and `CSKYAsmBackend` fixup encodings.
- Risks: many cases report an error and return `R_CKCORE_NONE`; unsupported combinations will fail late during assembly/object emission. TLS handling depends on both specifier value and symbol type mutation.
- Study notes: compare the `FK_Data_4` specifier handling with `lowerSymbolOperand`; they are two halves of the same relocation-selection path.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFStreamer.cpp`
- Purpose: emits CSKY ELF-specific attributes, mapping symbols, and ELF header flags.
- Important symbols/configuration: `CSKYTargetELFStreamer` constructor sets `e_flags`; `finishAttributeSection` builds `.csky.attributes`; `emitTargetAttributes` derives ISA/FPU/DSP attribute values from feature bits; `CSKYELFStreamer::EmitMappingSymbol` emits `$t`/`$d`.
- Dependencies: ELF constants, `CSKYAsmBackend`, `CSKYBaseInfo`, `CSKYTargetParser`, `CSKYAttributes.h`, and `MCELFStreamer`.
- Integration role: this is where subtarget features become ELF metadata. It also guarantees mapping symbols switch between text/data emissions for consumers that care about mixed-content sections.
- Risks: feature-to-attribute translation is manual and extensive; new feature bits must be mirrored here or emitted binaries will advertise incorrect capabilities. Processor selection falls back to `EF_CSKY_810` in the default path.
- Study notes: `emitTargetAttributes` is the best compact summary of which architectural features the backend considers externally visible at the ELF level.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFStreamer.h`
- Purpose: declarations for the ELF target streamer and ELF object streamer extensions.
- Important symbols/configuration: `AttributeItem` model, `Contents` accumulator, `finishAttributeSection`, `emitTargetAttributes`, and `CSKYELFStreamer` overrides for `emitFill`, `emitBytes`, `emitInstruction`, `emitValueImpl`, and `reset`.
- Dependencies: MC code emitter/streamer/object-writer APIs.
- Integration role: separates high-level attribute construction (`CSKYTargetELFStreamer`) from low-level mapping-symbol state tracking (`CSKYELFStreamer`).
- Risks: attribute entries are de-duplicated by tag with overwrite semantics; callers relying on append behavior would be surprised.
- Study notes: the header makes the two-streamer split explicit, which is helpful when tracing assembler output.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYFixupKinds.h`
- Purpose: declares target-specific fixup kind IDs.
- Important symbols/configuration: enumerates absolute, PC-relative, GOT/PLT, literal-pool, and data-offset fixups such as `fixup_csky_pcrel_imm16_scale2`, `fixup_csky_pcrel_uimm7_scale4`, `fixup_csky_doffset_imm18_scale4`, plus `NumTargetFixupKinds`.
- Dependencies: `MCFixup.h`.
- Integration role: shared enum namespace used by TableGen encoders, asm backend fixup handling, and ELF relocation writer.
- Risks: ordering matters because the asm backend asserts its fixup-info table size equals `NumTargetFixupKinds`.
- Study notes: treat this as the canonical relocation/fixup inventory for the target.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYInstPrinter.cpp`
- Purpose: prints `MCInst` objects as CSKY assembly syntax, with alias handling and objdump-style options.
- Important symbols/configuration: CLI options `csky-no-aliases` and `csky-arch-reg-names`, `applyTargetSpecificCLOption`, `printInst`, `printOperand`, `printConstpool`, `printCSKYSymbolOperand`, `printPSRFlag`, `printRegisterSeq`, `printRegisterList`, and `printFPR`.
- Dependencies: generated asm writer, `CSKYBaseInfo`, `CSKYMCAsmInfo`, register tables, and subtarget feature bits.
- Integration role: main assembly pretty-printer for both direct asm output and disassembly formatting. It decides ABI-vs-architectural register names, branch-immediate address formatting, and pretty printing for custom operand forms like reg lists and constant pools.
- Risks: output behavior depends on `PrintBranchImmAsAddress`, `ArchRegNames`, and `ABIRegNames`; tooling differences can come from printer state rather than decode differences. JAVA-mode register renaming for `R23-R25` is hardcoded.
- Study notes: `printRegisterList` reveals the packed encoding shape used by push/pop-style register masks.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYInstPrinter.h`
- Purpose: declaration of the CSKY instruction printer.
- Important symbols/configuration: exposes printing helpers for standard operands plus CSKY-specific forms like constpool, PSR flags, reg sequences/lists, and symbol operands.
- Dependencies: `MCInstPrinter` and generated target-desc headers.
- Integration role: public printer API used by asm/disassembly clients.
- Risks: declares `printSPAddr` but no implementation is visible in this subset, so its definition must live elsewhere or be generated.
- Study notes: good index of all custom print methods referenced from TableGen `PrintMethod` hooks.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCAsmInfo.cpp`
- Purpose: configures CSKY ELF asm syntax and prints target specifier expressions.
- Important symbols/configuration: `atSpecifiers` array, constructor setting ELF/dwarf/comment conventions, `getVariantKindName`, and `printSpecifierExpr`.
- Dependencies: `CSKYMCAsmInfo.h`, DWARF/MC asm interfaces.
- Integration role: controls textual assembly syntax for relocation modifiers like `@HI16`, `@GOT`, `@PLT`, `@TLSGD32`, and basic asm properties such as comment syntax and BSS handling.
- Risks: specifier naming must match parser/assembler expectations and relocation semantics. Some internal specifiers intentionally print identically, such as `S_GOT_IMM18_BY4` and `S_GOT`.
- Study notes: this file is the text-syntax view of the same specifier space used in MC lowering and ELF relocation writing.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCAsmInfo.h`
- Purpose: declaration of the CSKY MC asm-info class and the specifier enum namespace.
- Important symbols/configuration: `CSKYMCAsmInfo`, `printSpecifierExpr`, and `CSKY::Specifier` enum values like `S_ADDR`, `S_ADDR_HI16`, `S_GOT`, `S_PLT`, `S_TLSIE`, `S_TLSGD`, `S_TPOFF`.
- Dependencies: ELF asm-info base classes and MC expression/value types.
- Integration role: defines the specifier namespace shared by machine-inst lowering, asm printing, and ELF relocation selection.
- Risks: enum stability matters across multiple layers. Some values encode semantic distinctions not visible in printed syntax.
- Study notes: this header plus `CSKYBaseInfo.h` are the smallest shared contracts to learn first before reading the larger MC/backend files.
