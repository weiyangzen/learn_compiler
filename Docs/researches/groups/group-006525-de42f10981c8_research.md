## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchBaseInfo.cpp`
- Purpose: implements LoongArch MC/backend helpers for ABI selection and a fixed base-pointer register choice.
- Important symbols: `checkABIStandardized`, `getTripleABI`, `computeTargetABI`, `getTargetABI`, `getBPReg`.
- Dependencies: `Triple` environment decoding, `FeatureBitset` feature gates (`FeatureBasicF`, `FeatureBasicD`), and `errs()` for user-visible warnings.
- Integration role: central ABI resolver used by streamers/backends to turn target triple, `-target-abi`, and enabled ISA features into one ABI enum; `getBPReg()` hardwires the realignment base pointer to `R31`.
- Risks: behavior is warning-heavy and fallback-driven; invalid ABI strings, feature/triple mismatches, or non-standardized ABIs silently continue after warnings. `llvm_unreachable` assumes enum coverage stays synchronized.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchBaseInfo.h`
- Purpose: shared MC/backend definitions for LoongArch operand flags, instruction TSFlags, and ABI helpers.
- Important symbols/configuration: `LoongArchII::{MO_*}` relocation/operand flags, `MO_DIRECT_FLAG_MASK`, `MO_RELAX`, AMO/AMCAS TSFlag masks, `LoongArchABI::ABI`.
- Dependencies: `MachineOperand`, MC instruction descriptors, generated target desc enums from `LoongArchMCTargetDesc.h`, `FeatureBitset`.
- Integration role: header contract between assembler/parser/codegen layers for target flags and ABI computation.
- Risks/study notes: comments explicitly require flag values to match TableGen (`LoongArchInstrFormats.td`); direct-flag vs bitmask split is easy to misuse if new flags are added.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFObjectWriter.cpp`
- Purpose: maps LoongArch fixups/specifiers to ELF relocation types during object emission.
- Important symbols: `LoongArchELFObjectWriter`, `needsRelocateWithSymbol`, `getRelocType`, `createLoongArchELFObjectWriter`.
- Dependencies: ELF relocation constants, MC fixup kinds from `LoongArchFixupKinds.h`, MC symbol typing (`MCSymbolELF::setType`).
- Integration role: last MC-stage bridge from fixups to concrete `R_LARCH_*` relocations; also marks TLS symbols as `STT_TLS`.
- Risks: only a small fixup subset is handled directly here; unsupported data relocations report errors, and new fixup kinds require synchronized updates.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFStreamer.cpp`
- Purpose: ELF-specific target streamer that computes ABI and writes LoongArch ELF header flags.
- Important symbols: `LoongArchTargetELFStreamer`, `finish`, local `LoongArchELFStreamer`, `createLoongArchELFStreamer`.
- Dependencies: `LoongArchAsmBackend` target options for ABI name, `LoongArchABI::computeTargetABI`, `ELFObjectWriter` e_flags constants.
- Integration role: binds subtarget features and assembler options into final ELF metadata such as `EF_LOONGARCH_OBJABI_V1` and float ABI flags.
- Risks/study notes: `.option` directive handlers are currently no-ops for ELF objects; ABI must be initialized before `finish()` or it hits `llvm_unreachable`.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFStreamer.h`
- Purpose: declares the ELF target streamer surface and factory.
- Important symbols: `LoongArchTargetELFStreamer`, `getStreamer`, override points for `.option push/pop/relax/norelax`, `finish`.
- Dependencies: base `LoongArchTargetStreamer`, `MCELFStreamer`.
- Integration role: narrow interface used by MC target registration and ELF emission path.
- Risks: semantics of option directives are split between asm streamer text emission and ELF object no-ops, so callers must not assume stateful relaxation behavior here.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchFixupKinds.h`
- Purpose: defines LoongArch target fixup enum values and their ordering contract.
- Important symbols/configuration: `fixup_loongarch_b16/b21/b26`, `abs_hi20`, `abs_lo12`, `abs64_lo20`, `abs64_hi12`, sentinel `fixup_loongarch_invalid`.
- Dependencies: `MCFixup::FirstTargetFixupKind`.
- Integration role: shared numbering between code emitter, asm backend, and ELF writer.
- Risks: header comment says order must exactly match `MCFixupKindInfo` in `LoongArchAsmBackend.cpp`; reordering breaks encoding/relocation behavior.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchInstPrinter.cpp`
- Purpose: prints `MCInst` as LoongArch assembly syntax.
- Important symbols: hidden CLI flags `loongarch-no-aliases`, `loongarch-numeric-reg`; `applyTargetSpecificCLOption`; `printInst`; `printOperand`; `getRegisterName`.
- Dependencies: auto-generated `LoongArchGenAsmWriter.inc`, `MCInstPrinter` base APIs, `MCAsmInfo::printExpr`.
- Integration role: shared printer for `llvm-mc`, `llc`, and `llvm-objdump`; supports GNU-style `-M no-aliases,numeric`.
- Risks/study notes: alias printing is conditional in multiple places (`PrintAliases`, global opts, `printAliasInstr`); numeric register mode is global static state.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchInstPrinter.h`
- Purpose: declares the LoongArch MC instruction printer API.
- Important symbols: `printInst`, `printRegName`, `printAtomicMemOp`, auto-generated mnemonic/alias hooks, static register-name accessors.
- Dependencies: generated target desc and `MCInstPrinter`.
- Integration role: interface consumed by target registration and asm/disassembly output.
- Risks: `printOperand` is private and intentionally narrow; custom alias operand printing depends on TableGen-generated methods staying consistent.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCAsmInfo.cpp`
- Purpose: defines LoongArch asm syntax properties and `%specifier(expr)` handling.
- Important symbols: `LoongArchMCExpr::create`, `getLoongArchSpecifierName`, `LoongArch::parseSpecifier`, `LoongArchMCAsmInfo::printSpecifierExpr`.
- Dependencies: large table of `ELF::R_LARCH_*` specifier names, `MCAsmInfoELF`, `Triple`.
- Integration role: assembler/parser-facing mapping between textual modifiers like `%abs_hi20` and internal relocation specifiers; also sets directives (`.word`, `.dword`, `.space`) and DWARF behavior.
- Risks: specifier mapping is duplicated in both parse and print directions; omissions or mismatches will make assembly round-tripping fail.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCAsmInfo.h`
- Purpose: declares LoongArch-specific `MCSpecifierExpr` wrapper and asm-info class.
- Important symbols: `LoongArchMCExpr` with `RelaxHint`, `LoongArchMCAsmInfo`, `LoongArch::parseSpecifier`.
- Dependencies: `MCAsmInfoELF`, `MCExpr`, `MCContext`.
- Integration role: lets parser/code emitter carry relocation specifier plus a relaxation hint through MC expressions.
- Risks/study notes: `Specifier` is a raw `uint16_t`; code relies on ELF relocation numbers fitting and being interpreted consistently downstream.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCCodeEmitter.cpp`
- Purpose: encodes LoongArch `MCInst` into bytes and emits associated fixups/relaxation metadata.
- Important symbols: `encodeInstruction`, `getBinaryCodeForInstr`, `getMachineOpValue`, `getExprOpValue`, `expandToVectorLDI`, `expandAddTPRel`, helper `addFixup`.
- Dependencies: generated emitter include, LoongArch fixup kinds, `LoongArchMCExpr`, ELF relocation constants, subtarget feature `FeatureRelax`.
- Integration role: core binary encoder for assembler/object emission; lowers pseudo MC instructions (`PseudoVREPLI_*`, `PseudoAddTPRel_*`) into real encodings and attaches relocations.
- Risks: expression handling is strict and assertion-heavy; many relocation specifiers bypass target fixup enums and use literal relocation kinds directly. Relaxation correctness depends on `RelaxHint` plus feature gating.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCTargetDesc.cpp`
- Purpose: registers all LoongArch MC-layer components with LLVM’s `TargetRegistry`.
- Important symbols: creators for register info, instr info, subtarget info, asm info, inst printer, object/asm streamers; `LoongArchMCInstrAnalysis`; `LLVMInitializeLoongArchTargetMC`.
- Dependencies: generated `Gen*` includes, `LoongArchELFStreamer`, `LoongArchMCAsmInfo`, backend factory functions, target info singletons.
- Integration role: assembly/disassembly/object-emission bootstrap for both `loongarch32` and `loongarch64`.
- Risks/study notes: custom `MCInstrAnalysis` tracks only limited register state (`PCADDU18I`); branch/call/return inference for `JIRL` is semantically important for disassembly and CFG tools.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCTargetDesc.h`
- Purpose: public MC target-desc declarations plus generated enum exports.
- Important symbols: factories `createLoongArchMCCodeEmitter`, `createLoongArchAsmBackend`, `createLoongArchELFObjectWriter`; generated register/instruction/subtarget enums.
- Dependencies: `MCTargetOptions`, generated `.inc` files.
- Integration role: umbrella include used across MC/backend code to access target enums and component factories.
- Risks: generated enum declarations are ABI-like glue; include-order mistakes or mismatched generated files would ripple widely.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMatInt.cpp`
- Purpose: synthesizes instruction sequences to materialize 64-bit immediates efficiently.
- Important symbols: `LoongArchMatInt::generateInstSeq`.
- Dependencies: LoongArch opcode enums and `SignExtend64` helpers.
- Integration role: helper for codegen/MC logic that needs canonical immediate materialization sequences.
- Risks/study notes: optimization phase mutates a previously built sequence to use `BSTRINS_D`; logic is compact but subtle, especially around sign-extension equivalence and `TmpVal1/TmpVal2` search.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMatInt.h`
- Purpose: declares the immediate-materialization helper API.
- Important symbols: `LoongArchMatInt::Inst`, `InstSeq`, `generateInstSeq`.
- Dependencies: `SmallVector`.
- Integration role: lightweight interface for consumers that only need opcode/immediate pairs, not full machine instructions.
- Risks: `Inst::Imm` packs two fields for `BSTRINS_D` (`MSB << 32 | LSB`), so consumers must special-case interpretation.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchTargetStreamer.cpp`
- Purpose: implements common LoongArch target streamer state and asm-text directive emission.
- Important symbols: `LoongArchTargetStreamer::setTargetABI`, default no-op directive methods, `LoongArchTargetAsmStreamer` overrides.
- Dependencies: `MCStreamer`, formatted output stream.
- Integration role: split between generic state holder (`TargetABI`) and textual `.option` directive printer for assembly output.
- Risks: object streamer and base streamer share method names but not behavior; only asm streamer visibly emits directives.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchTargetStreamer.h`
- Purpose: declares generic and asm-specific LoongArch target streamers.
- Important symbols: stored `TargetABI`, getter/setter, directive virtuals, `LoongArchTargetAsmStreamer`.
- Dependencies: `LoongArch.h` for ABI enum, MC streamer classes.
- Integration role: common abstraction used by asm and ELF streamer implementations.
- Risks: default `TargetABI` is `ABI_Unknown`; callers must initialize it before querying.

## `sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/CMakeLists.txt`
- Purpose: build rule for the `LLVMLoongArchInfo` component.
- Important configuration: compiles `LoongArchTargetInfo.cpp`; links `MC` and `Support`; adds to `LoongArch` component group.
- Integration role: target-info library is the minimal registration layer separate from MC/codegen.
- Study note: clean component split mirrors LLVM target structure: `TargetInfo` is intentionally lightweight.

## `sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/LoongArchTargetInfo.cpp`
- Purpose: defines target singletons and registers LoongArch targets with LLVM.
- Important symbols: `getTheLoongArch32Target`, `getTheLoongArch64Target`, `LLVMInitializeLoongArchTargetInfo`.
- Dependencies: `TargetRegistry`, `Triple`.
- Integration role: first registration point enabling target lookup by triple/name; notes JIT support difference (`loongarch64` true, `loongarch32` false).
- Risks: target names/architectures are stringly-typed registration surface used by tools and driver plumbing.

## `sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/LoongArchTargetInfo.h`
- Purpose: declares LoongArch target singleton accessors.
- Important symbols: `getTheLoongArch32Target`, `getTheLoongArch64Target`.
- Integration role: shared declaration consumed by MC and codegen registration code.
- Study note: intentionally minimal, keeping `TargetInfo` decoupled from implementation details.

## `sources/llvm-project/llvm/lib/Target/M68k/AsmParser/CMakeLists.txt`
- Purpose: build rule for the M68k asm parser component.
- Important configuration: library `LLVMM68kAsmParser`, source `M68kAsmParser.cpp`, links `CodeGenTypes`, `M68kCodeGen`, `M68kInfo`, `MC`, `MCParser`, `Support`.
- Integration role: wires parser into the `M68k` component graph.
- Study note: dependency on `M68kCodeGen` suggests matcher/parser code needs target instruction metadata beyond plain MC.

## `sources/llvm-project/llvm/lib/Target/M68k/AsmParser/M68kAsmParser.cpp`
- Purpose: parses M68k assembly into `MCInst` plus rich memory/register-mask operand forms.
- Important symbols: `M68kAsmParser`, `M68kMemOp`, `M68kOperand`, register parsing helpers, `parseMemOp`, `parseRegOrMoveMask`, `matchAndEmitInstruction`.
- Dependencies: TableGen matcher include, MC parser APIs, M68k register/instruction info, optional CLI flag `m68k-register-prefix-optional`.
- Integration role: front-end for textual asm; supports multiple addressing modes, register masks for `MOVEM`, immediate constraints (`TRAP`, `BKPT`), and target-specific operand validation.
- Risks/study notes: parser is permissive but complex around displacement/index syntax and register masks. Several TODOs remain, notably indexed mode size/scale parsing, so accepted syntax is narrower than architecture capability.

## `sources/llvm-project/llvm/lib/Target/M68k/CMakeLists.txt`
- Purpose: top-level build/config for the M68k target.
- Important configuration: defines `LLVM_TARGET_DEFINITIONS`, runs many `tablegen` steps (`GenInstrInfo`, `GenAsmMatcher`, `GenDisassembler`, GlobalISel files, etc.), builds `M68kCodeGen`, and adds `TargetInfo/MCTargetDesc/AsmParser/Disassembler` subdirs.
- Dependencies: extensive LLVM backend components including `GlobalISel`, `SelectionDAG`, `TargetParser`.
- Integration role: canonical build manifest for the whole M68k backend; reveals supported pipelines and generated artifacts.
- Risks: TableGen outputs are foundational; many source files in this subset depend on exact generated declarations and helper tables.

## `sources/llvm-project/llvm/lib/Target/M68k/Disassembler/CMakeLists.txt`
- Purpose: build rule for the M68k disassembler component.
- Important configuration: library `LLVMM68kDisassembler`, source `M68kDisassembler.cpp`, links `CodeGenTypes`, `M68kDesc`, `M68kInfo`, `MCDisassembler`, `Support`.
- Integration role: packages the decode side of the MC stack.
- Study note: dependency on `M68kDesc` shows decode tables and target enums live in the MCTargetDesc layer.

## `sources/llvm-project/llvm/lib/Target/M68k/Disassembler/M68kDisassembler.cpp`
- Purpose: decodes big-endian M68k instruction bytes into `MCInst`.
- Important symbols: `RegisterDecode`, per-class `Decode*RegisterClass`, `DecodeImm32`, `M68kDisassembler::getInstruction`, `LLVMInitializeM68kDisassembler`.
- Dependencies: generated `M68kGenDisassemblerTables.inc`, endian helpers, `InstrLenTable`, M68k MC code-emitter utilities.
- Integration role: reverse path for `llvm-objdump`/MC disassembly; reads 16-bit chunks, extends instruction bitwidth on demand, then uses generated decoder tables.
- Risks: decode uses a small initial 16-bit fetch and lazy `MakeUp`; malformed or truncated byte streams rely on table logic to fail correctly. Register decode limits are explicit and easy to desynchronize from register classes.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kCallLowering.cpp`
- Purpose: GlobalISel lowering for M68k formal args, returns, and calls.
- Important symbols: `M68kCallLowering`, `M68kOutgoingArgHandler`, `M68kIncomingValueHandler`, `CallReturnHandler`, `lowerReturn`, `lowerFormalArguments`, `lowerCall`, `enableBigEndian`.
- Dependencies: target calling-convention assignment from `M68kTargetLowering`, `MachineIRBuilder`, frame info, register info, `TargetInstrInfo`.
- Integration role: converts IR call ABI decisions into generic machine IR copies, loads/stores, call sequence pseudos, and target call opcodes (`CALLq`, `CALLj`, `CALLb`).
- Risks/study notes: opcode choice depends on PIC and callee form; stack address generation is explicit. Comment in header says return support was limited, but this file already handles return values, so study both to judge current backend maturity.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kCallLowering.h`
- Purpose: declares M68k GlobalISel call-lowering classes and incoming-value helper.
- Important symbols: `M68kCallLowering`, `M68kIncomingValueHandler`, overrides for `lowerReturn`, `lowerFormalArguments`, `lowerCall`, `enableBigEndian`.
- Dependencies: generic `CallLowering`, `CallingConvLower`.
- Integration role: public interface between target machine/subtarget setup and GlobalISel pipeline.
- Risks: `StackUsed` in `M68kIncomingValueHandler` is not initialized here, so correctness depends on base-class construction/use patterns elsewhere.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kInstructionSelector.cpp`
- Purpose: GlobalISel instruction selector wrapper around TableGen-generated matcher.
- Important symbols: `M68kInstructionSelector`, `select`, `selectImpl`, `createM68kInstructionSelector`.
- Dependencies: `M68kGenGlobalISel.inc`, register bank info, target machine, subtarget.
- Integration role: final GlobalISel pattern selection stage from generic MIR to target MIR.
- Risks/study notes: implementation is intentionally thin; any unsupported generic opcode falls through to generated matcher failure. Non-generic instructions are trusted as already legal/selected.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kLegalizerInfo.cpp`
- Purpose: defines GlobalISel legalization actions for a small M68k type/op set.
- Important symbols/configuration: legalization for `G_ADD/G_SUB/G_MUL/G_UDIV/G_AND`, `G_CONSTANT`, `G_FRAME_INDEX/G_GLOBAL_VALUE`, `G_STORE/G_LOAD`, `G_PTR_ADD`.
- Dependencies: `LegalizerInfo`, `LLT`, target opcode enums.
- Integration role: constrains M68k GISel to 8/16/32-bit scalars and 32-bit pointers with specific memory descriptors.
- Risks: very small legalization surface; many generic ops/types are unsupported and will require expansion elsewhere or fail.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kLegalizerInfo.h`
- Purpose: declares `M68kLegalizerInfo`.
- Important symbols: constructor taking `M68kSubtarget`.
- Integration role: lightweight header for subtarget/target machine setup.
- Study note: no extra helpers here; all target policy is in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kRegisterBankInfo.cpp`
- Purpose: maps generic MIR operands/instructions onto M68k register banks.
- Important symbols: local `PartialMappingIdx`, `PartMappings`, `ValueMappings`, `M68kRegisterBankInfo::getInstrMapping`.
- Dependencies: generated register bank base class, `TargetOpcode` generic ops.
- Integration role: GlobalISel bank-selection policy; effectively everything supported here goes to the single GPR bank.
- Risks/study notes: only one bank and a small opcode list are handled, reflecting an early-stage GISel implementation. Unsupported ops get invalid mappings.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kRegisterBankInfo.h`
- Purpose: declares generated bank structures and final `M68kRegisterBankInfo`.
- Important symbols: `M68kGenRegisterBankInfo`, override `getInstrMapping`.
- Dependencies: `M68kGenRegisterBank.inc`, `RegisterBankInfo`.
- Integration role: interface consumed by instruction selector, call lowering, and GISel pipeline setup.
- Study note: separation between generated declarations and hand-written policy mirrors other LLVM backends.

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kRegisterBanks.td`
- Purpose: TableGen definition of M68k GlobalISel register banks.
- Important configuration: single `GPRRegBank : RegisterBank<"AnyGPR", [XR32]>`.
- Integration role: source for generated bank declarations/implementations used by GISel.
- Risks: one-bank model simplifies early support but cannot naturally express FP/control-register banking.

## `sources/llvm-project/llvm/lib/Target/M68k/M68k.h`
- Purpose: top-level public backend entry points and pass factory declarations.
- Important symbols: pass creators (`createM68kISelDag`, `createM68kExpandPseudoPass`, `createM68kCollapseMOVEMPass`, etc.), `createM68kInstructionSelector`, pass initializers.
- Dependencies: forward declarations only.
- Integration role: common target-wide API surface used by pass pipeline setup and LLVM initialization.
- Study note: reveals major backend phases: DAG ISel, pseudo expansion, global base reg, MOVEM collapse, asm printer.

## `sources/llvm-project/llvm/lib/Target/M68k/M68k.td`
- Purpose: master TableGen target description for M68k.
- Important configuration: ISA/FPU subtarget features, reserved-register features, processor models, includes for schedule/registers/instructions/calling conv, asm parser/writer, target declaration.
- Dependencies: imported `.td` fragments and LLVM target base classes.
- Integration role: primary source that generates much of the backend’s enums, matchers, and metadata.
- Risks/study notes: feature hierarchy encodes ISA progression (`68000` through `68060`) and FPU dependencies; reserved-register features directly mutate subtarget state, which impacts register allocation/calling convention behavior.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kAsmPrinter.cpp`
- Purpose: lowers machine instructions to GAS-like M68k assembly text.
- Important symbols: `runOnMachineFunction`, `printOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `emitInstruction`.
- Dependencies: `M68kMCInstLower`, `M68kInstPrinter`, target-specific memory operand printer mixin, generated predicate verifier `M68k_MC::verifyInstructionPredicates`.
- Integration role: final text emission layer for compiler output and inline asm formatting.
- Risks: many operand kinds fall into `llvm_unreachable`; inline asm memory formatting depends on a synthetic addressing-mode immediate prepended by selection code.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kAsmPrinter.h`
- Purpose: declares the M68k asm printer class.
- Important symbols: `M68kAsmPrinter`, `MCInstLowering`, overrides for asm operand/memory operand printing and instruction emission.
- Dependencies: `AsmPrinter`, `M68kMemOperandPrinter`, target machine headers.
- Integration role: class definition used by pass registration and emission path.
- Study note: friendship with `M68kMemOperandPrinter` indicates shared formatting logic for addressing modes.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kCallingConv.h`
- Purpose: supplies custom calling-convention helper logic not expressible purely in TableGen.
- Important symbols: `M68kCCState`, `CC_M68k_Any_AssignToReg`.
- Dependencies: `CCState`, LLVM `Type`, generated register enums.
- Integration role: register assignment callback that chooses A-reg priority for pointer arguments and D-reg priority for others.
- Risks/study notes: pointer detection walks `ArgTypeList` with 64-bit values counting as two slots; the header comment admits pointer handling is incomplete.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kCallingConv.td`
- Purpose: TableGen calling-convention definitions for M68k args, returns, and CSR sets.
- Important configuration: `RetCC_M68k_{C,Fast}`, `CC_M68k_{Common,Fast,C}`, root `CC_M68k`, `CSR_NoRegs`, `CSR_STD`.
- Dependencies: `M68kSubtarget` via `CCIfSubtarget`, custom assigner `CC_M68k_Any_AssignToReg`.
- Integration role: declarative ABI policy consumed by DAG and GlobalISel lowering.
- Risks: comments contain TODO/FIXME around SysV conformance, `sret`, and nest handling, so ABI support should be treated as provisional.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kCollapseMOVEMPass.cpp`
- Purpose: machine pass that collapses sequential `MOVEM` loads/stores into one wider `MOVEM`.
- Important symbols: `MOVEMState`, `ProcessMI`, `Finish`, `runOnMachineFunction`, `createM68kCollapseMOVEMPass`.
- Dependencies: frame/register info to constrain base registers to stack/base/frame pointer family, machine instruction builders.
- Integration role: late code-size/quality optimization after pseudo expansion and frame setup.
- Risks/study notes: only contiguous ascending/descending masks and offsets are merged; any duplicate register, mixed order, or non-supported base register aborts combining.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kExpandPseudo.cpp`
- Purpose: expands M68k pseudo instructions into real machine instructions late in the pipeline.
- Important symbols: `ExpandMI`, `ExpandMBB`, support for `MOVI*`, `MOVSX/ZX*`, `MOVM*_P`, `TCRETURN*`, `RET`.
- Dependencies: `M68kInstrInfo` helper expanders, frame lowering for stack adjustments, machine function info for tail-call return deltas.
- Integration role: required bridge from pseudo-rich codegen output to encodable machine instructions before MC lowering.
- Risks: switch is large and manual; missing a pseudo causes hard failure later. Tail-call/return expansion mixes control flow and stack fixups, so ABI/frame bugs surface here.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kFrameLowering.cpp`
- Purpose: implements prologue/epilogue emission, call-frame pseudo elimination, stack reference calculation, and callee-save spill/restore for M68k.
- Important symbols: `hasFPImpl`, `hasReservedCallFrame`, `getFrameIndexReference`, `emitPrologue`, `emitEpilogue`, `emitSPUpdate`, `mergeSPUpdates`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`.
- Dependencies: `M68kInstrInfo`, `M68kRegisterInfo`, `M68kMachineFunctionInfo`, DWARF CFI builders, stack alignment helpers.
- Integration role: central ABI/frame-layout implementation affecting generated code, unwind info, tail calls, dynamic allocas, and base/frame pointer usage.
- Risks/study notes: this is one of the most stateful files in the subset. Tail-call return-area handling, stack realignment, and combined `MOVEM` callee-save logic are subtle and cross-cut many passes.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kFrameLowering.h`
- Purpose: declares the M68k frame-lowering interface and helper methods.
- Important symbols: overrides for prologue/epilogue, frame index resolution, callee-save handling, stack adjustment/CFI helpers.
- Dependencies: `TargetFrameLowering`, M68k forward declarations.
- Integration role: contract used by register info, target machine, and frame-elimination code.
- Study note: helper API shows key backend concerns explicitly: stack realignment, merged SP updates, and custom CFI emission.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kISelDAGToDAG.cpp`
- Purpose: SelectionDAG instruction selector and address-mode matcher for M68k.
- Important symbols: `M68kISelAddressMode`, `isSafeStoreLoad`, `M68kDAGToDAGISel`, `matchAddress*`, `matchWrapper`, `SelectARI/ARID/ARII/AL/PCD/PCI`, `SelectInlineAsmMemoryOperand`.
- Dependencies: DAG ISel infrastructure, target machine/subtarget, M68k-specific ISD nodes and symbol flags.
- Integration role: converts legalized DAG into target nodes, especially complex memory addressing and PIC/GOT/PC-relative forms.
- Risks/study notes: several selectors are still unimplemented (`ARIPI`, `ARIPD`, load folding TODOs). Address matching has strict displacement-size assumptions and many context-dependent fallbacks, so it is a likely source of selection corner cases.
