## `sources/llvm-project/llvm/lib/Target/BPF/BTFDebug.cpp`
Purpose: full BPF BTF/.BTF.ext generator, spanning type lowering, string-table management, func/line/field-reloc emission, and CORE patching. Key symbols: the `BTFType*` hierarchy, `BTFDebug::visitTypeEntry` recursion, `processGlobals`, `processDISubprogram`, `genBTFTypeTags`, `emitBTFSection`, `emitBTFExtSection`, and `InstLower`; it depends on LLVM DI metadata, MC streaming, ELF sections, and BPF CORE attrs. Integration role: this is the backend bridge from LLVM debug/IR metadata to loadable kernel-facing BTF and reloc records. Risks/study: forward-decl fixups are name-based, patch-immediate parsing is encoded in global names/attrs, file loading disables sandboxing for source capture, and many correctness paths hinge on `completeType` ordering plus BTF width/range assumptions.

## `sources/llvm-project/llvm/lib/Target/BPF/BTFDebug.h`
Purpose: declares the BTF type model and `BTFDebug` state machine used by the BPF backend. Important symbols/configuration: `BTFTypeBase` plus concrete subclasses for ints, enums, arrays, structs, funcs, vars, datasecs, tags, the `BTFStringTable`, and `BTFDebug` maps such as `DIToIdMap`, `FuncInfoTable`, `FieldRelocTable`, `PatchImms`, and `FixupDerivedTypes`. Integration role: defines ownership and cross-reference APIs (`addType`, `getTypeId`, `beginInstruction`, `endModule`) consumed by asm printing/lowering. Risks/study: state is highly mutation-heavy and completion-order-sensitive; study `visit*` entrypoints and the per-kind `completeType`/`emitType` contract first.

## `sources/llvm-project/llvm/lib/Target/BPF/CMakeLists.txt`
Purpose: builds the BPF target codegen component and its generated tables. Important configuration: extensive `tablegen(...)` for asm/disasm/isel/register/global-isel outputs, `add_llvm_target(BPFCodeGen ...)`, and link dependencies on `AsmPrinter`, `MC`, `SelectionDAG`, `GlobalISel`, `BPFDesc`, and `BPFInfo`. Integration role: wires `BTFDebug.cpp` and all BPF backend pieces into LLVM’s `BPF` component, then adds `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo` subdirs. Study note: this file is the map of which BPF sources are in the codegen library versus MC/Info libraries.

## `sources/llvm-project/llvm/lib/Target/BPF/Disassembler/BPFDisassembler.cpp`
Purpose: MC-layer disassembler for 64-bit BPF instructions. Key symbols: `BPFDisassembler`, register decoder tables for `R*`/`W*`, `readInstruction64`, and the generated `DecoderTableBPF64`/`DecoderTableBPFALU3264`; it depends on `BPFMCTargetDesc`, `MCDecoder`, and subtarget feature bits. Integration role: selects the right decode table, handles endianness, and expands `LD_imm64`/`LD_pseudo` to 16-byte instructions. Risks/study: BPF byte layout and big-endian nibble handling are subtle, and feature-gated ALU32 decoding changes the selected matcher.

## `sources/llvm-project/llvm/lib/Target/BPF/Disassembler/CMakeLists.txt`
Purpose: builds the standalone BPF disassembler library. Important configuration: one-source `LLVMBPFDisassembler` component linked against `MCDisassembler`, `MC`, `BPFInfo`, and `Support`. Integration role: keeps disassembly separate from codegen/MC-desc pieces.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFCallLowering.cpp`
Purpose: minimal GlobalISel call-lowering stub for BPF. Important symbols: `lowerReturn` emits `BPF::RET` only for no-value returns, `lowerFormalArguments` succeeds only with no vregs, and `lowerCall` always fails. Integration role: advertises that BPF GlobalISel support exists but is largely unimplemented. Risk/study: any nontrivial call/arg/return path must fall back elsewhere or remain unsupported.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFCallLowering.h`
Purpose: declaration of the GlobalISel call-lowering hook object. Important symbols: `BPFCallLowering` inherits `CallLowering` and overrides return, formal-arg, and call lowering. Integration role: thin interface layer tying BPF target lowering into GlobalISel.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFInstructionSelector.cpp`
Purpose: GlobalISel instruction selector wrapper around TableGen-generated match code. Important symbols: `BPFInstructionSelector`, generated predicate/temporary blocks from `BPFGenGlobalISel.inc`, and `selectImpl`; dependencies are `BPFInstrInfo`, `BPFRegisterBankInfo`, `BPFSubtarget`, and `InstructionSelector`. Integration role: if an instruction is still generic, it delegates to generated selection logic; already-selected opcodes pass through. Risk/study: there is no notable handwritten fallback or legalization-aware custom matching here.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFLegalizerInfo.cpp`
Purpose: skeletal GlobalISel legalizer setup. Important symbol: constructor only calls `getLegacyLegalizerInfo().computeTables()`. Integration role: the class exists so the target can plug into GlobalISel, but no BPF-specific legalization actions are described here. Risk: functionality depends on defaults/generated state, so unsupported generic ops are likely common.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFLegalizerInfo.h`
Purpose: declares the BPF `LegalizerInfo` subclass. Integration role: placeholder interface for future/legalizer configuration. Study note: the absence of additional members mirrors how incomplete the `.cpp` implementation is.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBankInfo.cpp`
Purpose: constructs BPF register-bank info from generated TableGen support. Important symbol: `BPFRegisterBankInfo` just initializes `BPFGenRegisterBankInfo`. Integration role: supplies register-bank metadata to GlobalISel. Risk/study: real bank behavior is mostly hidden in generated code and the `.td` bank definitions.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBankInfo.h`
Purpose: declarations for generated and final BPF register-bank classes. Important symbols: `BPFGenRegisterBankInfo` from `BPFGenRegisterBank.inc` and final `BPFRegisterBankInfo`. Integration role: exposes the bank-info object used by the selector and other GlobalISel passes.

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBanks.td`
Purpose: declarative GlobalISel bank description for BPF. Important configuration: a single `GPRRegBank` over register class `GPR`. Integration role: indicates BPF currently models one general-purpose bank, matching the backend’s simplicity. Risk/study: no bank partitioning means fewer selection distinctions but also fewer opportunities for richer lowering.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFAsmBackend.cpp`
Purpose: assembler backend for BPF fixup application, nop emission, and object-writer creation. Key symbols: `BPFAsmBackend::applyFixup`, `getFixupKindInfo`, `writeNopData`, and factory functions for little/big endian. Integration role: converts MC fixups into final encoded branch/call/immediate fields and defines an 8-byte nop encoding. Risks/study: `(Value - 8) / 8` scaling is central to BPF PC-relative semantics, and endian-specific immediate placement is easy to get wrong.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFELFObjectWriter.cpp`
Purpose: maps BPF MC fixups to ELF relocation types. Important symbols: `BPFELFObjectWriter::getRelocType` and special handling for `FK_SecRel_8`, `FK_Data_4`, and `FK_Data_8`; it depends on ELF flags/section classification. Integration role: especially important for `.BTF` and `.BTF.ext`, where `R_BPF_64_NODYLD32` suppresses RuntimeDyld relocation while preserving linker adjustment. Risk/study: relocation choice depends on symbol temp-ness and section flags, so producer-side symbol classification matters.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFInstPrinter.cpp`
Purpose: prints BPF `MCInst` objects as assembly. Important symbols: `printOperand`, `printMemOperand`, `printImm64Operand`, and `printBrTargetOperand`, plus generated writer code from `BPFGenAsmWriter.inc`. Integration role: formats registers, signed immediates, memory syntax, and branch displacements for assembler/disassembler output. Risk/study: branch printing deliberately narrows some immediates to 16/32 bits based on opcode.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFInstPrinter.h`
Purpose: declaration of the BPF assembly printer interface. Important symbols: print helpers, generated `getMnemonic`, and static `getRegisterName`. Integration role: thin MC-layer API used by target registration.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCAsmInfo.h`
Purpose: BPF ELF asm-properties definition. Important configuration: endianness switch for `bpfeb`, `.L` internal/private label prefixes, ELF BSS handling, debug-info support, Dwarf CFI, 8-byte instruction alignment, and `CodePointerSize = 8`; `getStackSection` returns `nullptr`. Integration role: informs assembler/ELF/DWARF emission for BPF objects. Risk/study: the comment around `CodePointerSize` shows DWARF layout is sensitive to this value.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCCodeEmitter.cpp`
Purpose: encodes BPF `MCInst` objects into machine bytes and records fixups. Key symbols: `getMachineOpValue`, `getMemoryOpValue`, `encodeInstruction`, endian-aware `SwapBits`, and generated `getBinaryCodeForInstr`; dependencies are MC fixups, register encodings, and TableGen emitter output. Integration role: handles special 16-byte `LD_imm64`/`LD_pseudo` layout and emits relocations for calls, labels, and section-relative immediates. Risks/study: big-endian encoding is nontrivial, non-`LD_imm64` immediates only warn on overflow, and expr operands are assumed to be symbol refs.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCFixups.h`
Purpose: defines BPF-specific MC fixup kinds. Important symbol: `BPF::FK_BPF_PCRel_4` for long/32-bit PC-relative branches. Integration role: shared enum consumed by the code emitter and asm backend. Risk/study: the include guard name is a copy-paste mismatch (`SYSTEMZMCFIXUPS_H`), harmless if unique but a maintenance smell.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCTargetDesc.cpp`
Purpose: registers all BPF MC-layer components and provides branch analysis. Key symbols: creators for asm info/instr info/reg info/subtarget info/streamer/printer, `BPFMCInstrAnalysis::evaluateBranch`, and `LLVMInitializeBPFTargetMC`. Integration role: this is the MC wiring hub for `bpf`, `bpfel`, and `bpfeb`, including host-endian dispatch for the generic `bpf` target. Risks/study: generic-target behavior depends on host endianness, and branch-target computation assumes fixed-size 8-byte instruction units.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCTargetDesc.h`
Purpose: shared declarations for BPF MC factories and generated enums. Important content: factory prototypes for code emitters, asm backends, ELF writer, plus generated register/instruction/subtarget enums from TableGen. Integration role: central include for most BPF MC/disasm/codegen pieces.

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/CMakeLists.txt`
Purpose: builds the BPF MC description library. Important configuration: sources are target-desc, asm backend, inst printer, code emitter, and ELF writer; links `MC`, `BPFInfo`, `Support`, and `TargetParser`. Integration role: separates MC description from higher-level codegen.

## `sources/llvm-project/llvm/lib/Target/BPF/TargetInfo/BPFTargetInfo.cpp`
Purpose: declares the three BPF `Target` singletons and registers them with LLVM. Important symbols: `getTheBPFleTarget`, `getTheBPFbeTarget`, `getTheBPFTarget`, and `LLVMInitializeBPFTargetInfo`. Integration role: creates the entry points other MC/codegen layers register against. Study note: the generic `bpf` target is registered as “host endian,” while `bpfel`/`bpfeb` are explicit and JIT-enabled.

## `sources/llvm-project/llvm/lib/Target/BPF/TargetInfo/BPFTargetInfo.h`
Purpose: header declaring the BPF target accessors. Integration role: minimal cross-library API for the BPF target singletons.

## `sources/llvm-project/llvm/lib/Target/BPF/TargetInfo/CMakeLists.txt`
Purpose: builds the BPF target-info library. Important configuration: one source, linked to `MC` and `Support`, added to component `BPF`. Integration role: lowest-level target registration piece.

## `sources/llvm-project/llvm/lib/Target/CMakeLists.txt`
Purpose: top-level build orchestration for LLVM targets. Important configuration: appends common tablegen flags/deps, builds `LLVMTarget`, sets hidden visibility rules for non-shared builds, and iterates `LLVM_TARGETS_TO_BUILD` with `add_subdirectory(${t})`. Integration role: every per-target `CMakeLists.txt` here, including BPF and CSKY, plugs into this loop. Risk/study: comments note ordering constraints around target libraries and component name mapping.

## `sources/llvm-project/llvm/lib/Target/CSKY/AsmParser/CMakeLists.txt`
Purpose: builds the CSKY assembler parser component. Important configuration: `LLVMCSKYAsmParser` from `CSKYAsmParser.cpp`, linked against `CSKYDesc`, `CSKYInfo`, `MC`, `MCParser`, `Support`, and `TargetParser`. Integration role: assembler-side front end for CSKY textual assembly.

## `sources/llvm-project/llvm/lib/Target/CSKY/AsmParser/CSKYAsmParser.cpp`
Purpose: large handwritten CSKY assembly parser, operand model, matcher diagnostics, pseudo-instruction rewriting, attribute parsing, and optional compressed-instruction emission. Key symbols: `CSKYAsmParser`, `CSKYOperand`, `matchAndEmitInstruction`, `processLRW`/`processJSRI`/`processJMPI`, operand-specific parsers, `validateTargetOperandClass`, and `.csky_attribute` handling; it depends heavily on generated matcher/compress code and `CSKYTargetStreamer`. Integration role: translates source asm into `MCInst`, injects constant-pool indirections for pseudo branches/loads, and enforces many ISA-specific operand constraints. Risks/study: this file is mutation-heavy, mixes parsing with lowering, and has many manual range/feature rules; study `CSKYOperand` predicates and `processInstruction` rewrites first.

## `sources/llvm-project/llvm/lib/Target/CSKY/CMakeLists.txt`
Purpose: builds the CSKY target and generates its tables. Important configuration: numerous `tablegen(...)` outputs for matcher/writer/compress/disassembler/emitter/pseudo-lowering/register/subtarget data, plus `add_llvm_target(CSKYCodeGen ...)` and MC subdirectories. Integration role: equivalent to the BPF target build map, showing CSKY’s split across codegen/asmparser/disassembler/MC/targetinfo.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKY.h`
Purpose: top-level backend declarations for CSKY passes. Important symbols: creation/initialization hooks for DAG isel and constant-island passes. Integration role: shared include for CSKY-specific pass registration.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKY.td`
Purpose: the main TableGen description of the CSKY target. Important content: a very large feature/predicate matrix, processor-model hierarchy, inclusion of register/calling-conv/instr descriptions, parser/writer defs, and final `Target` definition. Integration role: drives most generated assembler, instruction, register, subtarget, and scheduling artifacts used elsewhere in this subset. Risks/study: feature composition is extensive and layered, so predicate drift or CPU-feature conflicts are a real maintenance risk; study the processor-model class inheritance and feature bundles before reading generated code.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYAsmPrinter.cpp`
Purpose: CSKY machine-to-assembly printer with custom constant-pool/TLS lowering, attribute emission, pseudo expansion, and compressed-instruction output. Key symbols: `EmitToStreamer`, `expandTLSLA`, `emitCustomConstantPool`, `emitMachineConstantPoolValue`, `emitInstruction`, and `emitAttributes`; it depends on `CSKYMCInstLower`, `CSKYTargetStreamer`, and generated compression/pseudo-lowering code. Integration role: backend endpoint from `MachineInstr` to textual/object emission, including custom constant-pool serialization and ELF attribute sections. Risks/study: constant-pool state is tracked manually, some operand printing assumes simple forms, and TLS/PC-relative constant-pool expressions are easy to misread.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYAsmPrinter.h`
Purpose: declaration of the CSKY asm-printer implementation. Important symbols/state: `MCInstLowering`, `Subtarget`, `TII`, `InConstantPool`, `MCP`, and overrides for emission and inline-asm operand printing. Integration role: interface for the printer logic in the `.cpp`, with explicit suppression of generic `emitConstantPool()`.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYCallingConv.h`
Purpose: handwritten calling-convention helpers for 64-bit values under the CSKY ABIv2 soft-float ABI. Important symbols: `CC_CSKY_ABIV2_SOFT_64` and `Ret_CSKY_ABIV2_SOFT_64`, which allocate paired GPRs or spill to stack with 8-byte slots aligned to 4. Integration role: complements the declarative `.td` calling-convention rules for cases TableGen alone does not express. Risks/study: partial register-pair allocation logic and stack padding behavior are manual, so mismatches with return/argument lowering are worth checking.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYCallingConv.td`
Purpose: declarative CSKY callee-saved sets and ABIv2 soft/hard-float calling conventions. Important configuration: `CSR_*` register masks plus `CC_CSKY_ABIV2_SOFT`, `RetCC_CSKY_ABIV2_SOFT`, `CC_CSKY_ABIV2_FP`, and `RetCC_CSKY_ABIV2_FP`, including custom hooks for soft `f64`. Integration role: feeds generated calling-convention logic used by CSKY lowering and frame/register preservation. Risks/study: ABI behavior is split between this file and `CSKYCallingConv.h`, so both must be read together for 64-bit and FP cases.
