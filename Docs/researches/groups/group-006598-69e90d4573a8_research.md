## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetMachine.cpp`
- Purpose: owns SystemZ target-machine initialization, object-file selection, per-function subtarget creation, scheduler hooks, and the target-specific pass pipeline.
- Important symbols/config: `LLVMInitializeSystemZTarget()`, `createTLOF()`, `getEffectiveRelocModel()`, `getEffectiveSystemZCodeModel()`, `SystemZTargetMachine::{getSubtargetImpl,createMachineScheduler,createPostMachineScheduler}`, and `SystemZPassConfig`. Hidden CLI toggles `systemz-machine-combiner` and `generic-sched` alter pass/scheduler behavior.
- Dependencies/integration: ties together `SystemZSubtarget`, `SystemZMachineFunctionInfo`, `SystemZTargetObjectFile`, `SystemZTTIImpl`, target registration, and LLVM pass IDs such as `MachineCombinerID`, `IfConverterID`, `PostMachineSchedulerID`.
- Risks: duplicated `initializeSystemZShortenInstPass(PR)` call looks intentional or harmless but is worth checking; `SubtargetMap` keying is string-concatenation-based; function attributes mutate feature strings (`+soft-float`, `+backchain`) and rely on `resetTargetOptions(F)` side effects.
- Study notes: the pass order in `addPreEmitPass()` is the core backend policy; code-model comments explain why SystemZ defaults differ for JIT vs non-JIT and PIC vs non-PIC.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetMachine.h`
- Purpose: declares the `SystemZTargetMachine` specialization over `CodeGenTargetMachineImpl`.
- Important symbols/config: owns `TLOF` and `SubtargetMap`; deletes the parameterless `getSubtargetImpl()` to force per-function subtarget lookup.
- Dependencies/integration: exposes hooks consumed by generic codegen infrastructure: pass config creation, TTI creation, machine-function-info allocation, pre/post-RA scheduling, object-file lowering.
- Risks: mutable per-function subtarget cache means behavior depends on attribute-derived keys staying stable; post-RA scheduling is always enabled via `targetSchedulesPostRAScheduling()`.
- Study notes: this header is the narrow contract; most SystemZ policy lives in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetObjectFile.cpp`
- Purpose: provides the ELF debug-TLS symbol expression for SystemZ.
- Important symbols/config: `SystemZELFTargetObjectFile::getDebugThreadLocalSymbol()` returns `MCSymbolRefExpr` tagged with `SystemZ::S_DTPOFF`.
- Dependencies/integration: plugs into `TargetLoweringObjectFile` debug info emission for TLS locations.
- Risks: behavior is ELF-only; z/OS/GOFF uses different lowering selected elsewhere.
- Study notes: tiny file, but ABI-relevant because debug TLS references need the right target specifier.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetObjectFile.h`
- Purpose: declares the SystemZ ELF object-file lowering subclass.
- Important symbols/config: only override is `getDebugThreadLocalSymbol`.
- Dependencies/integration: inherits from `TargetLoweringObjectFileELF`, instantiated by `createTLOF()` in the target machine.
- Risks: no extra section-selection policy here, so most object-file behavior falls back to generic ELF lowering.
- Study notes: useful as the seam between SystemZ backend codegen and generic object emission.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetTransformInfo.cpp`
- Purpose: implements the SystemZ target cost model and optimization heuristics used by LLVM IR/vectorization/inlining passes.
- Important symbols/config: helpers like `isUsedAsMemCpySource`, `countNumMemAccesses`, `isFoldableRMW`, `isFoldableLoad`, plus many `SystemZTTIImpl` overrides for immediates, arithmetic, casts, memory ops, shuffles, reductions, unrolling, prefetching, and register properties.
- Dependencies/integration: depends heavily on `SystemZSubtarget`, `SystemZTargetLowering`, `SystemZInstrInfo`, generic `BasicTTIImpl`, and IR analyses like `Loop`, `ScalarEvolution`, and intrinsic inspection.
- Risks: heuristics are architecture-feature-sensitive and branch on many subtarget predicates (`hasVector*`, `hasMiscellaneousExtensions*`, `hasLoadStoreOnCond2`); mistakes here skew optimizer decisions rather than causing direct codegen failures, making regressions subtle.
- Study notes: this is the densest policy file in the subset. Focus first on immediate-cost rules, vector legalization assumptions, foldable load/store patterns, and the unroll/prefetch heuristics because they encode backend-specific performance beliefs.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetTransformInfo.h`
- Purpose: declares the `SystemZTTIImpl` interface and backend-specific cost-model surface.
- Important symbols/config: stores `ST`, `TLI`, `LIBCALL_COST = 30`, and the helper `isInt128InVR()`. Declares overrides for scalar/vector costs, memory costs, reductions, and unrolling/peeling preferences.
- Dependencies/integration: inherits from `BasicTTIImplBase<SystemZTTIImpl>` and is constructed from `SystemZTargetMachine` per function.
- Risks: large override surface means backend behavior can drift from generic TTI if declarations and implementations diverge.
- Study notes: the header gives a good map of which optimizer decisions SystemZ customizes.

## `sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/CMakeLists.txt`
- Purpose: builds the lightweight `LLVMSystemZInfo` component containing target registration info.
- Important symbols/config: single source `SystemZTargetInfo.cpp`; links `MC` and `Support`; added to component `SystemZ`.
- Dependencies/integration: this is the bottom layer used before full MC/codegen registration.
- Risks: minimal; build graph issues here would prevent target discovery.
- Study notes: useful to distinguish “target info” from full backend codegen libraries.

## `sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/SystemZTargetInfo.cpp`
- Purpose: registers the SystemZ target object with LLVM’s `TargetRegistry`.
- Important symbols/config: `getTheSystemZTarget()` singleton and `LLVMInitializeSystemZTargetInfo()` using `RegisterTarget<Triple::systemz, /*HasJIT=*/true>`.
- Dependencies/integration: consumed by higher-level target-machine/MC registration.
- Risks: `HasJIT=true` affects API-visible capability reporting.
- Study notes: this is the canonical entry point for SystemZ target discovery.

## `sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/SystemZTargetInfo.h`
- Purpose: declares the exported `getTheSystemZTarget()` accessor.
- Important symbols/config: forward declaration of `Target`.
- Dependencies/integration: included by registration and backend setup code.
- Risks: none beyond standard singleton target access.
- Study notes: tiny but required for separation between target info and implementation.

## `sources/llvm-project/llvm/lib/Target/Target.cpp`
- Purpose: implements common target-library initialization and the C API for `DataLayout`/target-data queries.
- Important symbols/config: `initializeTarget()`, `LLVMCreateTargetData`, `LLVMDisposeTargetData`, size/alignment/pointer-size query wrappers, and `LLVMAddTargetLibraryInfo`.
- Dependencies/integration: bridges C API types to C++ `DataLayout`, `TargetLibraryInfoImpl`, `Module`, and pass manager wrappers.
- Risks: raw `new`/`delete` ownership is manual; C API behavior here is ABI-sensitive and broadly used by bindings.
- Study notes: this is target-agnostic infrastructure, not per-architecture logic.

## `sources/llvm-project/llvm/lib/Target/TargetLoweringObjectFile.cpp`
- Purpose: provides generic object-file lowering behavior: initialization, section classification, symbol naming, EH/TLS references, profile/probe metadata emission, and constant/global section selection.
- Important symbols/config: `TargetLoweringObjectFile::Initialize`, `getKindForGlobal`, `SectionForGlobal`, `getSectionForConstant`, `getTTypeReference`, `getDebugThreadLocalSymbol`, and helpers like `isSuitableForBSS`, `IsNullTerminatedString`, `containsConstantPtrAuth`.
- Dependencies/integration: central dependency for all target object-file subclasses, interacting with `MCContext`, `MCSection`, `MachineModuleInfo`, `TargetMachine`, `GlobalObject`, and ELF/MachO/COFF-like section semantics.
- Risks: section classification mixes linker semantics, relocation model, TLS, COMDAT, and constant-merging rules; small changes can cause ABI/linker regressions. `Initialize` can run multiple times and explicitly resets state.
- Study notes: read this alongside target-specific `TargetObjectFile` subclasses to see what backends inherit vs override.

## `sources/llvm-project/llvm/lib/Target/TargetMachine.cpp`
- Purpose: implements generic `TargetMachine` behavior around code model, TLS model, symbol naming, DSO-local assumptions, streamer stubs, and target IR analysis.
- Important symbols/config: `NoKernelInfoEndLTO`, `isLargeGlobalValue`, `resetTargetOptions`, `getMaxCodeSize`, `shouldAssumeDSOLocal`, `getTLSModel`, `getTargetTransformInfo`, `getSymbol`, `parseBinutilsVersion`.
- Dependencies/integration: used by all backends; object-file lowering and IR/global metadata queries feed codegen and linking decisions.
- Risks: many decisions are object-format and relocation-model sensitive; `resetTargetOptions` mutates target-global state from function attributes and is explicitly marked as undesirable technical debt.
- Study notes: this file explains the generic contract that SystemZ/VE target machines extend.

## `sources/llvm-project/llvm/lib/Target/TargetMachineC.cpp`
- Purpose: implements the LLVM C API for target enumeration, target-machine creation/configuration, code emission, host CPU discovery, and adding TTI analysis passes.
- Important symbols/config: `LLVMTargetMachineOptions`, setters for CPU/features/ABI/reloc/code-model/opt-level, `LLVMCreateTargetMachineWithOptions`, `LLVMTargetMachineEmitToFile`, `LLVMGetHostCPUFeatures`, `LLVMAddAnalysisPasses`.
- Dependencies/integration: bridges C clients to `TargetRegistry`, `TargetMachine`, `DataLayout`, legacy pass manager, and file/memory-buffer emission paths.
- Risks: API surface is ABI-stable and widely consumed; option mapping errors propagate to all bindings. `LLVMTargetMachineEmit` mutates the module data layout before emission.
- Study notes: useful for understanding how external users instantiate backends without touching C++ APIs.

## `sources/llvm-project/llvm/lib/Target/VE/AsmParser/CMakeLists.txt`
- Purpose: builds the VE assembly parser component.
- Important symbols/config: source `VEAsmParser.cpp`; links `CodeGenTypes`, `MC`, `MCParser`, `Support`, `VEDesc`, `VEInfo`; added to component `VE`.
- Dependencies/integration: parser depends on both target-description and target-info layers.
- Risks: if link components drift from parser code needs, registration/build failures appear at component level.
- Study notes: indicates the parser lives in the MC layer, not full codegen.

## `sources/llvm-project/llvm/lib/Target/VE/AsmParser/VEAsmParser.cpp`
- Purpose: parses VE assembly syntax into `MCInst` plus target-specific operands, mnemonics, directives, and relocatable expressions.
- Important symbols/config: `VEAsmParser`, `VEOperand`, register remap tables (`I32Regs`, `F32Regs`, `F128Regs`, `VM512Regs`, `MISCRegs`), mnemonic splitters `parseCC`/`parseRD`/`splitMnemonic`, memory parsers `parseMEMOperand`/`parseMEMAsOperand`, relocation-aware `parseExpression`, and operand-class morphing in `validateTargetOperandClass`.
- Dependencies/integration: integrates generated matcher code (`VEGenAsmMatcher.inc`), `VEMCAsmInfo` specifiers, `TargetRegistry` parser registration, and VE condition/rounding-code helpers.
- Risks: operand parsing is complex and syntax-sensitive, especially memory forms and case-insensitive register handling. The parser uses lexer unlex/backtracking in a few places, so malformed-token edge cases are worth testing.
- Study notes: key file for VE textual ISA surface. Focus on how it normalizes overloaded register names and encodes special relocations like `@hi/@lo/...`.

## `sources/llvm-project/llvm/lib/Target/VE/CMakeLists.txt`
- Purpose: declares the VE backend component group, TableGen outputs, core `VECodeGen` target, and subdirectories.
- Important symbols/config: generates register/instruction/disassembler/emitter/asm-writer/asm-matcher/DAG-isel/subtarget/calling-conv artifacts; `VECodeGen` links Analysis/AsmPrinter/CodeGen/SelectionDAG/Target/etc.
- Dependencies/integration: build manifest for VE backend layering across codegen, MC, parser, disassembler, and target info.
- Risks: TableGen target names and source inventory are backend-critical; missing generated files break most VE subsystems.
- Study notes: use this as the top-level map of VE backend structure.

## `sources/llvm-project/llvm/lib/Target/VE/Disassembler/CMakeLists.txt`
- Purpose: builds the VE disassembler component.
- Important symbols/config: source `VEDisassembler.cpp`; links `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`, `VEInfo`.
- Dependencies/integration: disassembler depends on target-info and MC decoder infrastructure, but not full codegen.
- Risks: minimal build wiring file.
- Study notes: pairs naturally with `VEMCCodeEmitter.cpp` and `VEInstPrinter.cpp`.

## `sources/llvm-project/llvm/lib/Target/VE/Disassembler/VEDisassembler.cpp`
- Purpose: decodes VE binary instructions into `MCInst` objects.
- Important symbols/config: `VEDisassembler`, register decoder tables for each register class, decode helpers (`DecodeASX`, `DecodeAS`, `DecodeMem*`, `DecodeCAS*`, `DecodeBranchCondition*`, `DecodeCCOperand`, `DecodeRDOperand`), `readInstruction64`, and generated `DecoderTableVE64`.
- Dependencies/integration: registers with `TargetRegistry::RegisterMCDisassembler`; relies on `VEMCTargetDesc`, VE condition/rounding helpers, and TableGen decoder tables.
- Risks: decoder correctness is ABI/tooling-critical. Endianness handling is explicit; register-class decoders reject odd-numbered F128/VM512 encodings, so malformed encodings fail hard.
- Study notes: symmetric counterpart to emitter/parser. The address mode decoders make VE’s memory operand layout visible.

## `sources/llvm-project/llvm/lib/Target/VE/LVLGen.cpp`
- Purpose: machine-function pass that inserts `LVLr` instructions to load the active vector-length register before VE vector instructions.
- Important symbols/config: `LVLGen`, `getVLIndex()`, `getVL()`, `runOnMachineBasicBlock()`, `createLVLGenPass()`. Uses TSFlags macros `HAS_VLINDEX`/`GET_VLINDEX`.
- Dependencies/integration: depends on `VESubtarget`, `TargetInstrInfo`, `TargetRegisterInfo`, and machine-instruction register liveness/modification queries.
- Risks: reuse logic is local to a basic block and invalidates cached VL on define/modify/kill/call; conservative but could miss cross-block opportunities. Correct TSFlags metadata is essential.
- Study notes: this is a backend-specific late legalization pass for VE vector state management.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the VE MC target-description library.
- Important symbols/config: sources include assembler backend, ELF writer, inst printer, asm info, code emitter, target desc, and target streamer; links `CodeGenTypes`, `MC`, `Support`, `TargetParser`, `VEInfo`.
- Dependencies/integration: this is the core MC layer used by parser, disassembler, assembler, and object emission.
- Risks: broad dependency hub; mistakes here break most VE tooling paths.
- Study notes: use as the entry point for VE ABI/object-format tooling.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEAsmBackend.cpp`
- Purpose: applies VE fixups, exposes fixup metadata, writes NOP padding, and constructs the ELF object writer.
- Important symbols/config: `adjustFixupValue`, `getFixupKindNumBytes`, `VEAsmBackend::getFixupKindInfo`, `applyFixup`, `writeNopData`, `ELFVEAsmBackend::createObjectTargetWriter`.
- Dependencies/integration: consumes `VEFixupKinds`, `VEMCTargetDesc`, MC assembler backend APIs, and `createVEELFObjectWriter`.
- Risks: fixup application is relocation-critical. TLS-related fixups force `IsResolved = false`; endian-aware byte patching assumes little-endian VE encoding.
- Study notes: good place to trace how symbolic operands become concrete bytes plus relocations.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEELFObjectWriter.cpp`
- Purpose: maps VE fixups/specifiers to ELF relocation types and indicates when relocations must stay symbol-based.
- Important symbols/config: `VEELFObjectWriter::getRelocType`, `needsRelocateWithSymbol`, constructor sets `ELF::EM_VE` and addend relocations.
- Dependencies/integration: depends on `MCSpecifierExpr`, `VEMCAsmInfo` specifiers, VE fixup enums, and ELF relocation constants.
- Risks: highly ABI-sensitive. It mutates TLS symbol type to `STT_TLS` for certain specifiers and emits errors for unsupported PC-relative/data-width combinations.
- Study notes: this is the authoritative relocation mapping for VE ELF output.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEFixupKinds.h`
- Purpose: declares VE-specific fixup kinds used by assembler/emitter/object-writer code.
- Important symbols/config: `VE::Fixups` enum covers plain 32-bit refs, branch-relative, hi/lo, PC-relative hi/lo, GOT/GOTOFF/PLT, and TLS GD/TPOFF fixups.
- Dependencies/integration: referenced by asm info, code emitter, asm backend, and ELF object writer.
- Risks: enum ordering must stay consistent with fixup-info tables and relocation mappings.
- Study notes: concise index of VE relocation/fixup vocabulary.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEInstPrinter.cpp`
- Purpose: prints VE `MCInst` objects as assembly syntax, including aliases, operand formatting, memory-address syntaxes, condition codes, rounding modes, and special immediate encodings.
- Important symbols/config: `printRegName`, `printInst`, `printOperand`, `printMemASXOperand`, `printMemASOperandASX`, `printMemASOperandRRM`, `printMemASOperandHM`, `printMImmOperand`, `printCCOperand`, `printRDOperand`.
- Dependencies/integration: uses generated asm writer data, `VEInstPrinter::getRegisterName`, `MCAsmInfo::printExpr`, and VE condcode/RD helpers.
- Risks: formatting decisions must match parser expectations for round-trip assembly. Immediate printing truncates to signed 32-bit for plain immediates.
- Study notes: complementary to `VEAsmParser.cpp`; helpful for understanding canonical textual forms of VE address modes.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEInstPrinter.h`
- Purpose: declares the VE instruction printer interface.
- Important symbols/config: exposes autogenerated instruction/alias APIs plus VE-specific operand printers.
- Dependencies/integration: instantiated from `VEMCTargetDesc.cpp` for assembly output.
- Risks: declaration-only; mismatch with generated writer expectations would be the main failure mode.
- Study notes: quick index of VE printing helpers.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCAsmInfo.cpp`
- Purpose: defines VE ELF assembly properties, `@specifier` names, specifier-to-fixup mapping, and relocatable evaluation/printing for VE-specific expressions.
- Important symbols/config: `atSpecifiers[]`, `VE::getFixupKind()`, `VEELFMCAsmInfo` constructor, `printSpecifierExpr`, `evaluateAsRelocatableImpl`.
- Dependencies/integration: bridges textual `@hi/@lo/@got_*` syntax to MC specifier expressions and fixups; used by parser, emitter, and assembler printing.
- Risks: specifier tables and fixup mapping must stay aligned with parser and object-writer relocation handling.
- Study notes: this file defines the VE relocation syntax surface seen in assembly.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCAsmInfo.h`
- Purpose: declares VE ELF asm-info class, VE specifier enum, and `getFixupKind`.
- Important symbols/config: `VE::Specifier` includes `S_REFLONG`, `S_HI32`, `S_LO32`, PC-relative, GOT, GOTOFF, PLT, TLS GD, and TPOFF variants.
- Dependencies/integration: used across parser/emitter/object-writer code to tag symbolic expressions.
- Risks: specifier numeric stability matters because it sits on `MCSymbolRefExpr::FirstTargetSpecifier`.
- Study notes: compact ABI-facing declaration for VE relocation expression kinds.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCCodeEmitter.cpp`
- Purpose: encodes VE `MCInst` into little-endian 64-bit instruction words and records necessary fixups.
- Important symbols/config: `VEMCCodeEmitter`, `encodeInstruction`, `getMachineOpValue`, `getBranchTargetOpValue`, `getCCOpValue`, `getRDOpValue`, and local `addFixup`.
- Dependencies/integration: uses generated `VEGenMCCodeEmitter.inc`, `MCSpecifierExpr`, VE fixup mapping, and `VECondCodeToVal`/`VERDToVal`.
- Risks: encoding/fixup placement is binary-tooling critical. Non-absolute non-specifier expressions currently hit `llvm_unreachable`, so supported expression forms are intentionally narrow.
- Study notes: read with disassembler and asm backend for full encode/decode/relocation flow.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCTargetDesc.cpp`
- Purpose: registers all VE MC-layer factories: asm info, instr info, reg info, subtarget info, code emitter, asm backend, streamers, and instruction printer.
- Important symbols/config: `createVEMCAsmInfo`, `createVEMCInstrInfo`, `createVEMCRegisterInfo`, `createVEMCSubtargetInfo`, streamer/printer creators, and `LLVMInitializeVETargetMC()`.
- Dependencies/integration: central MC bootstrap for the VE target; includes generated register/instruction/subtarget descriptions.
- Risks: default CPU falls back to `"generic"`; DWARF CFA init is hard-coded from `VE::SX11`; registration omissions would break assembler/disassembler flows.
- Study notes: this is the VE MC entry point analogous to target-machine init on the codegen side.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCTargetDesc.h`
- Purpose: declares VE MC factory functions and exposes generated register/instruction/subtarget enums.
- Important symbols/config: factory prototypes for code emitter, asm backend, and ELF object writer; includes TableGen enum exports.
- Dependencies/integration: common header across VE MC components.
- Risks: generated include ordering matters because it provides public symbolic IDs used everywhere else.
- Study notes: this is the shared namespace surface for VE MC implementation files.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VETargetStreamer.cpp`
- Purpose: implements VE target-streamer classes for textual `.register` directives and ELF streamer specialization.
- Important symbols/config: `VETargetStreamer`, `VETargetAsmStreamer::{emitVERegisterIgnore,emitVERegisterScratch}`, `VETargetELFStreamer::getStreamer`.
- Dependencies/integration: textual streamer uses `VEInstPrinter::getRegisterName` and lowercases register names.
- Risks: ELF streamer methods are currently no-ops for the register directives, so only asm output reflects them.
- Study notes: small but useful for target-specific assembly directives outside ordinary instructions.

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VETargetStreamer.h`
- Purpose: declares the base VE target streamer plus asm and ELF specializations.
- Important symbols/config: virtual hooks `emitVERegisterIgnore` and `emitVERegisterScratch`.
- Dependencies/integration: used by MC streamer registration in `VEMCTargetDesc.cpp`.
- Risks: interface is minimal; unsupported backends silently no-op by default.
- Study notes: defines the target-specific directive extension points.

## `sources/llvm-project/llvm/lib/Target/VE/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMVEInfo` target-info component.
- Important symbols/config: single source `VETargetInfo.cpp`; links `MC` and `Support`; added to component `VE`.
- Dependencies/integration: lowest VE registration layer.
- Risks: minimal build-only file.
- Study notes: mirrors the SystemZ target-info layout.

## `sources/llvm-project/llvm/lib/Target/VE/TargetInfo/VETargetInfo.cpp`
- Purpose: registers the VE target with LLVM’s `TargetRegistry`.
- Important symbols/config: `getTheVETarget()` singleton and `LLVMInitializeVETargetInfo()` using `RegisterTarget<Triple::ve, /*HasJIT=*/false>`.
- Dependencies/integration: consumed by VE MC/codegen initialization.
- Risks: `HasJIT=false` is API-visible and constrains capability reporting.
- Study notes: canonical VE target discovery entry point.

## `sources/llvm-project/llvm/lib/Target/VE/TargetInfo/VETargetInfo.h`
- Purpose: declares the exported VE target accessor.
- Important symbols/config: `Target &getTheVETarget();`
- Dependencies/integration: shared by VE target-info, MC, parser, and disassembler registration code.
- Risks: none beyond standard target singleton plumbing.
- Study notes: tiny header completing the VE target-info layer.
