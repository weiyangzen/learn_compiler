## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrFormats.td`
Defines reusable TableGen encoding primitives for M68k effective-address forms and the base `MxInst`/`MxPseudo` instruction classes. Key symbols are `MxEncAddrMode_*`, `MxEncBriefExt`, `MxEncSize*`, and the `EA`/`Supplement` DAG split, which lets concrete instructions compose opcode words plus extension words. It underpins assembler/disassembler/code-emitter generation for many address modes, but only a subset is implemented here; comments explicitly note unresolved disassembly/generalization questions, so mode coverage and symmetry are study risks.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.cpp`
Implements core `TargetInstrInfo` behavior: branch analysis/insertion/removal, pseudo expansion, physical-register copies, stack slot load/store selection, and PIC global-base setup. Important routines are `AnalyzeBranchImpl`, `ExpandMOVI`, `ExpandMOVSZX_*`, `ExpandMOVEM`, `copyPhysReg`, and the `M68kGlobalBaseReg` pass that materializes `LEA32q _GLOBAL_OFFSET_TABLE_@GOTPCREL`. Dependencies span generated opcodes, `M68kRegisterInfo`, `M68kMachineFunctionInfo`, MC target flags, and LLVM machine IR utilities; risks include many `assert`/`unreachable` paths, regex-based operand legality checks tied to opcode names, and several TODO/FIXME comments around sizes, CCR handling, and code-size accounting.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.h`
Declares the M68k instruction-info interface plus target-local helpers for condition codes and opcode classification. The `M68k::CondCode` enum, `GetOppositeBranchCondition`, `GetCondBranchFromCond`, `GetCondFromBranchOpc`, `IsCMP`, and `IsSETCC` must stay synchronized with TableGen definitions; `M68kInstrInfo` then exposes expansion hooks and stack/branch APIs used by the backend. Integration risk is duplication: condition mappings exist here and partially again in `.cpp`, so drift would directly break CFG analysis and branch synthesis.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.td`
This is the central TableGen description for M68k SelectionDAG nodes, operand classes, addressing modes, predicates, pattern fragments, and type bundles, then includes instruction-family files. Important configuration pieces are `MxSDT_*` profiles, `MxCall`/`MxRet`/`MxSetCC` nodes, `MxOpClass`/`MxMemOp`/`MxRegOp`, PIC/code-model predicates, complex patterns like `MxCP_ARID`, and the `MxType*` fixtures that factor operand/pattern families by width and addressing mode. It integrates instruction selection, asm parsing/printing, and code emission; study focus should be how naming conventions (`d/j/p/f/b/q/k/i`) flow from here into generated opcode names and operand printers, because many downstream utilities assume those names structurally.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrShiftRotate.td`
Defines register/immediate shift and rotate instructions with a compact encoding template. `MxSREncoding`, `MxSR_DD`, `MxSR_DI`, and `MxSROp` generate `SHL/LSR/ASR/ROL/ROR` variants for 8/16/32-bit data-register destinations, with CCR defs and two-address constraints. It depends on `MxType*d` bundles and generic ISD nodes (`shl`, `srl`, `sra`, `rotl`, `rotr`); the visible risk is incomplete ISA coverage (`SWAP`, `ROXL`, `ROXR` still absent) and immediate validation restricted to `1..8` via fragments elsewhere.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMCInstLower.cpp`
Lowers machine instructions to `MCInst`, translating LLVM machine operands into MC registers/immediates/expressions and attaching M68k relocation specifiers. Key logic is `GetSymbolFromOperand`, `LowerSymbolOperand`, `LowerOperand`, and the tail-jump rewrite from `TAILJMPj/q` to concrete `JMP32j`/`BRA8`. It depends on `M68kAsmPrinter`, `M68kBaseInfo` target flags/specifiers, mangling, and ELF-local symbol preference; the main risk is relocation incompleteness or misuse of target flags, which would surface late in MC/object emission.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMCInstLower.h`
Declares the `M68kMCInstLower` adapter used by the asm printer path. It stores `MCContext`, `MachineFunction`, `TargetMachine`, `MCAsmInfo`, and `M68kAsmPrinter` references, exposing symbol and operand lowering helpers plus `Lower`. It is thin, but its API boundary is important because all backend-to-MC lowering flows through these methods.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMachineFunction.cpp`
Only supplies the vtable anchor and `clone` implementation for `M68kMachineFunctionInfo`. The clone simply delegates to `DestMF.cloneInfo`, so backend-specific per-function state is expected to be trivially copyable. Minimal logic here means real semantics live in the header and in users such as frame lowering and global-base handling.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMachineFunction.h`
Defines M68k-specific `MachineFunctionInfo` state for frame layout, tail calls, PIC, varargs, musttail forwarding, and calling-convention bookkeeping. Important fields are `RestoreBasePointerOffset`, `CalleeSavedFrameSize`, `BytesToPopOnReturn`, `ReturnAddrIndex`, `TailCallReturnAddrDelta`, `GlobalBaseReg`, `VarArgsFrameIndex`, `HasPushSequences`, `SRetReturnReg`, `ForwardedMustTailRegParms`, and `ArgumentStackSize`. Integration role is as shared mutable state across lowering/frame/call passes; risk comes from sparse implementation in this subset (`setRestoreBasePointer` is declared but not shown), so some invariants must be verified elsewhere.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.cpp`
Implements physical-register policy: callee-saved masks, tail-call-legal classes, mega-register discovery, reserved registers, frame-index elimination, base-pointer decisions, and frame-register selection. Key routines are `getMatchingMegaReg`, `getMaximalPhysRegClass`, `getSpillRegisterOrder`, `getReservedRegs`, `eliminateFrameIndex`, `hasBasePointer`, and `canRealignStack`; constructor hardwires `SP`, `A6` as FP, `A5` as GOT base, `A4` as extra base pointer. Dependencies include generated register info, `M68kFrameLowering`, `M68kMachineFunctionInfo`, and command-line option `m68k-use-base-pointer`; risks are comments/FIXMEs around return-address register setup, a hardcoded `AfterFPPop = false`, and reliance on spill ordering matching `SPILL` classes.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.h`
Declares the register-info API and exposes helper accessors for stack/base/global-base registers and integer reg classes. The notable contract is cross-class copy support (`getCrossCopyRegClass` maps CCR to `DR16`), plus helpers used heavily by `InstrInfo` (`getMatchingMegaReg`, `getMaximalPhysRegClass`, spill order). Study note: this interface is broader than pure allocation metadata; it also encodes several target-specific legality assumptions consumed during pseudo expansion.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.td`
TableGen register file definition for integer, FP, pseudo, tail-call, and spill-order classes. Important symbols are subregister indices `MxSubRegIndex8Lo/16Lo`, register multiclasses for `D0-D7`, `A0-A7/SP`, pseudo `CCR/SR/PC`, allocatable classes (`DR*`, `AR*`, `XR*`, `FP*`), tail-call-limited classes (`*_TC`), and spill-order classes `SPILL`/`SPILL_R`. It drives generated encoding values, asm names, register-class legality, and mask-printing order; risk is that many hand-written helpers in C++ depend on these exact class memberships and ordering.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSchedule.td`
Provides a minimal generic scheduler model. `M68kSchedModel` sets `LoadLatency = 4`, `HighLatency = 16`, disables post-RA scheduling, and marks the model incomplete; `GenericM68kModel` instantiates it. This is integration scaffolding rather than tuned performance data, so scheduling quality is intentionally conservative.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSelectionDAGInfo.cpp`
Wraps generated SDNode metadata and customizes DAG verification. `verifyTargetNode` explicitly suppresses validation failures for `M68kISD::ADD`, `SUBX`, and `SETCC` because their actual operand/result CCR typing does not match generated expectations. That workaround is an important risk signal: target node typing is knowingly inconsistent, so future DAG work should inspect why CCR is modeled as `i8` but sometimes realized differently.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSelectionDAGInfo.h`
Declares `M68kSelectionDAGInfo`, inheriting from `SelectionDAGGenTargetInfo` and exposing only construction/destruction plus `verifyTargetNode`. Its main role is to host generated SDNode enums and the verification override used by the subtarget. The narrow surface suggests most SelectionDAG semantics are in TableGen and lowering, not here.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSubtarget.cpp`
Constructs per-subtarget state and classifies relocation/code-model behavior. Key pieces are CPU selection defaulting to `M68000`, creation of SelectionDAG/GlobalISel components, `initializeSubtargetDependencies`, and the family of `classify*Reference` methods plus `getJumpTableEncoding`. Integration role is central: relocation flags chosen here flow into lowering, MC lowering, object writing, and PIC global-base setup; risks are policy-heavy comments with partial implementation, assumptions about old-vs-new ISA displacement reach, and some extern globals (`FixGlobalBaseReg`) not shown in this subset.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSubtarget.h`
Declares subtarget feature queries, relocation classifiers, jump-table policy, and accessors for all major target components. Important state includes `SubtargetKind`, optional `FPUKind`, `UserReservedRegister`, itinerary data, stack alignment, and the owned `InstrInfo`, `FrameLowering`, `TLInfo`, SelectionDAG, and GlobalISel components. Study note: many backend decisions branch on `atLeastM68020()` and PIC/code-model state, so this header is the high-level policy surface for the target.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kTargetMachine.cpp`
Registers the target, initializes passes, owns subtarget caching, and defines the codegen pipeline. Important parts are `LLVMInitializeM68kTarget`, effective reloc/code-model helpers, per-function subtarget selection from function attributes, `createMachineFunctionInfo`, and `M68kPassConfig` which inserts ISel, global-base setup, pseudo expansion, and MOVEM collapsing. Dependencies include both SelectionDAG and GlobalISel pipelines; notable risk is dual-path maintenance and explicit `llvm_unreachable` for kernel code model.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kTargetMachine.h`
Declares `M68kTargetMachine` with owned object-file lowering, default subtarget, and a mutable per-function subtarget cache. It exposes `createPassConfig`, `createMachineFunctionInfo`, and `getObjFileLowering`, binding target-wide configuration into LLVM’s generic codegen pipeline. The architecture is standard LLVM, but note that both a default `Subtarget` and `SubtargetMap` coexist.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kTargetObjectFile.cpp`
Initializes ELF object-file lowering specifics for M68k. Beyond base ELF init, it stores a typed backpointer to `M68kTargetMachine` and creates `.sdata` and `.sbss` sections; `SSThreshold` is declared as a hidden option but not used in the visible code. That unused threshold is the obvious study risk: small-section policy likely remains incomplete in this subset.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kTargetObjectFile.h`
Declares `M68kELFTargetObjectFile`, adding cached pointers for the target machine and small-data/BSS sections. Only `Initialize` is exposed, so section placement policy is intentionally concentrated there. Thin surface; substantive behavior depends on later overrides not shown here.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/CMakeLists.txt`
Build manifest for `LLVMM68kDesc`, the MC-layer component. It compiles assembler backend, ELF writer, inst printer, asm info, code emitter, and target-desc registration, linking against `MC`, `MCDisassembler`, `Support`, `TargetParser`, and `M68kInfo`. Integration note: absence of a disassembler source here matches the partial MC support visible elsewhere.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kAsmBackend.cpp`
Implements the assembler backend for fixup application, relaxation, NOP emission, and ELF object-writer creation. Core logic includes CPU-gated `Allows32BitBranch`, `applyFixup` big-endian writes, `getRelaxedOpcodeBranch`, `fixupNeedsRelaxationAdvanced`, `relaxInstruction`, and `writeNopData` emitting `0x4E71`. Risks: relaxation currently only handles branches, CPU matching omits `m68060`, and unresolved comments note future memory-addressing relaxations.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kBaseInfo.h`
Houses cross-layer M68k MC/backend definitions: generated operand metadata includes, memory operand slot enums, `MemAddrModeKind`, word-swapping helper, bead encodings, target operand flags, and utility predicates like `isAddressRegister`, `hasMultiMIOperands`, and `getMaskedSpillRegister`. This file is a key glue point between TableGen-generated descriptors, the code emitter, printers, and lowering. High coupling is the main risk: any enum/order drift here can break operand decoding, register-mask printing, or relocation interpretation across multiple layers.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kELFObjectWriter.cpp`
Maps MC fixups plus M68k symbol specifiers to ELF relocation types. `getType` currently recognizes only generic data fixups (`FK_Data_1/2/4`), then `getRelocType` selects TLS, GOT/GOTOFF/GOTPCREL, PLT, PC-relative, or absolute relocations and marks TLS symbols with `STT_TLS`. Integration is straightforward with `M68kMCInstLower`/`M68kMCCodeEmitter`; risk is explicit incompleteness (`llvm_unreachable("Unimplemented")`) for unsupported fixup/specifier combinations.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kFixupKinds.h`
Defines a tiny utility `getFixupKindLog2Size` for `FK_Data_1/2/4`. It is used by the assembler backend and code emitter to size fixup fields and determine relaxation thresholds. Very small file, but its hardcoded scope means only generic data fixups are expected in the visible M68k MC path.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kInstPrinter.cpp`
Prints `MCInst` back to Motorola-style assembly syntax. Important methods are `printInst`, `printOperand`, `printImmediate`, `printMoveMask`, `printDisp`, and `printAbsMem`; it also relies on generated aliases and `M68kMemOperandPrinter` helpers. Risks include explicit syntax-compatibility caveats versus GNU tools, missing support for all Motorola variants, and `printMoveMask`’s dependence on spill register ordering from base info.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kInstPrinter.h`
Declares the inst printer and specializes the shared memory-operand printer for each addressing form/size. The large set of `printARI*`/`printPC*` wrappers is mostly dispatch glue connecting generated operand print methods to shared formatting helpers. Study note: operand naming and ordering from TableGen must match these wrappers exactly, or asm printing breaks silently.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCAsmInfo.cpp`
Defines ELF asm-info defaults: 32-bit pointers, 4-byte callee-save slots, big-endian assembly, DWARF CFI exceptions, Motorola integer syntax, `;` comments, and `@` specifier strings such as `GOTOFF`, `GOTPCREL`, and TLS modifiers. It is the assembler-facing formatting/ABI configuration layer. No complex logic, but it controls emitted syntax and relocation spelling.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCAsmInfo.h`
Declares `M68kELFMCAsmInfo` and the MC-level `M68k::Specifier` enum used by lowering/object writing. This enum is a core ABI contract: `M68kMCInstLower` produces it, `MCAsmInfo` prints it, and `M68kELFObjectWriter` interprets it. Any mismatch across those users is high-risk.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCCodeEmitter.cpp`
Encodes `MCInst` into big-endian machine code and fixups. Important pieces are templated `encodeRelocImm`/`encodePCRelImm` with word-swapping for split 32-bit immediates, `encodeFPSYSSelect`, `encodeInverseMoveMask`, `getMachineOpValue`, and `encodeInstruction` writing 16-bit chunks from generated `getBinaryCodeForInstr`. This is the critical ABI/binary-emission layer; risks are nuanced PC-relative offset handling for sub-word fields, dependence on generated emitter tables, and fatal rejection of unsupported expressions outside relocatable/immediate contexts.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCCodeEmitter.h`
Minimal declaration surface for MC encoding helpers, currently just `M68k::getMCInstrBeads`. It exists to expose generated/MC-emitter utilities without pulling in the full emitter implementation. Study note: “beads” correspond to encoding metadata also referenced in base info comments.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCTargetDesc.cpp`
Registers all M68k MC-layer services: instr/register/subtarget info, asm info, code emitter, inst printer, relocation info, and asm backend. Key functions are the various `createM68kMC*` builders plus `LLVMInitializeM68kTargetMC`; it also seeds initial CFI state for SP and PC. Risk areas are the stubbed `ParseM68kTriple` and the assumption-heavy CFI setup, both of which may affect toolchain interoperability.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCTargetDesc.h`
Public MC target-description header declaring factory functions and pulling in generated enums/helper decls for registers, instructions, and subtarget features. It is the include nexus for MC clients, asm backend, and target registration. Thin but fundamental: most symbolic opcode/register names enter C++ via this header.

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMemOperandPrinter.h`
Shared template for formatting memory operands in both `AsmPrinter` and `MCInstPrinter`. It centralizes textual layouts for `(An)`, `(An)+`, `-(An)`, displacement/indexed address modes, and PC-relative forms using operand-slot enums from `M68kBaseInfo.h`. This reduces duplication, but hard-codes operand ordering assumptions that must stay aligned with `MIOperandInfo` definitions.

## `sources/llvm-project/llvm/lib/Target/M68k/TargetInfo/CMakeLists.txt`
Build manifest for the lightweight `LLVMM68kInfo` component. It only compiles `M68kTargetInfo.cpp` and links `MC` and `Support`, reflecting LLVM’s split between target registration info and the heavier codegen/MC-desc libraries. Useful orientation: this is the earliest registration layer.

## `sources/llvm-project/llvm/lib/Target/M68k/TargetInfo/M68kTargetInfo.cpp`
Defines the singleton target object and registers the `m68k` target triple with LLVM. `getTheM68kTarget` and `LLVMInitializeM68kTargetInfo` are the only visible symbols. This is boilerplate, but it is the root entry point required before any other M68k component can be discovered.

## `sources/llvm-project/llvm/lib/Target/M68k/TargetInfo/M68kTargetInfo.h`
Forward declaration header for `getTheM68kTarget()`. It is intentionally tiny and decoupled from heavier target headers. No special risks beyond being part of the registration chain.

## `sources/llvm-project/llvm/lib/Target/MSP430/AsmParser/CMakeLists.txt`
Build manifest for `LLVMMSP430AsmParser`. It compiles only `MSP430AsmParser.cpp` and links parser/MC plus MSP430 desc/info libraries, showing the target has a dedicated integrated assembler path. Inclusion in this subset gives a useful contrast with M68k, which does not show an asm parser here.

## `sources/llvm-project/llvm/lib/Target/MSP430/AsmParser/MSP430AsmParser.cpp`
Implements a full target asm parser: register parsing, mnemonic matching, jump-condition pseudo-mnemonics, directives, operand classification, and some operand-class repair (`GR16` to `GR8`). Important symbols are `MSP430AsmParser`, nested `MSP430Operand`, `parseJccInstruction`, `ParseOperand`, `.refsym` handling, and matcher glue from `MSP430GenAsmMatcher.inc`. Integration role is front-end assembly ingestion; risks include many target-specific syntax quirks, silent destination-side emulation of `@rd` as `0(rd)`, and constant-generator special cases that must stay aligned with encoding/printing/disassembly logic.

## `sources/llvm-project/llvm/lib/Target/MSP430/CMakeLists.txt`
Top-level MSP430 target build script. It sets `LLVM_TARGET_DEFINITIONS`, generates all standard TableGen outputs, builds `MSP430CodeGen`, and adds MC target-desc, target-info, asm parser, and disassembler subdirectories. This file shows MSP430 has a fuller vertical slice wired up than the visible M68k subset.

## `sources/llvm-project/llvm/lib/Target/MSP430/Disassembler/CMakeLists.txt`
Build manifest for `LLVMMSP430Disassembler`. It compiles `MSP430Disassembler.cpp` with `MCDisassembler`, `MC`, `MSP430Info`, and `Support`. The presence of a separate library mirrors LLVM’s standard disassembler architecture.

## `sources/llvm-project/llvm/lib/Target/MSP430/Disassembler/MSP430Disassembler.cpp`
Implements byte-stream to `MCInst` decoding for MSP430 instruction formats I/II/CJ. Key logic includes register decoder tables, `DecodeCGImm`, `DecodeMemOperand`, address-mode classifiers (`DecodeSrcAddrMode*`, `DecodeDstAddrMode`), decoder-table selection, and format-specific `getInstruction*` methods. It depends on generated disassembler tables and MSP430 addressing-mode semantics; risks include manual word-count assembly, special-case constant-generator decoding, and format rejection paths that only skip one word on failure.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/CMakeLists.txt`
Build manifest for `LLVMMSP430Desc`, compiling assembler backend, ELF writer/streamer, inst printer, asm info, code emitter, and target-desc registration. It links only `MC`, `MSP430Info`, and `Support`. This is the MSP430 MC-layer equivalent of `LLVMM68kDesc`.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430AsmBackend.cpp`
Assembler backend for MSP430 fixups and NOP emission. Important pieces are fixup-kind metadata in `getFixupKindInfo`, `adjustFixupValue` for 10-bit PC-relative jumps, `applyFixup`, and `writeNopData` emitting the canonical `mov #0, r3` nop. Study risk is concentrated in fixup math: PC-relative jumps are word-based and PC-biased, so off-by-one/alignment errors would directly corrupt assembled branches.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430ELFObjectWriter.cpp`
Maps MSP430 fixup kinds to ELF relocation types. `getRelocType` handles generic data fixups and all MSP430 target fixups including PC-relative, relaxable, byte-addressed, and symbol-difference forms. It is straightforward but critical ABI plumbing between assembly emission and the linker.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430ELFStreamer.cpp`
Defines an ELF target streamer that emits `.MSP430.attributes` according to the MSP430 EABI. It writes format version, vendor string, ISA, code model, and data model based on subtarget feature `FeatureX`, and installs itself only for ELF triples. This is metadata/ABI integration rather than instruction handling; risk is standards drift if attribute constants or lengths change.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430FixupKinds.h`
Enumerates MSP430-specific fixup kinds and documents that their order must match backend metadata tables. The set covers absolute, PC-relative, byte-oriented, relaxable, and symbol-difference relocations. High coupling to `MSP430AsmBackend.cpp`/ELF writer means ordering mistakes are particularly dangerous.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430InstPrinter.cpp`
Prints MSP430 `MCInst` objects to assembly, including PC-relative branch syntax, memory operands, indirect/post-increment forms, and condition-code suffixes. Key methods are `printPCRelImmOperand`, `printSrcMemOperand`, `printIndRegOperand`, `printPostIndRegOperand`, and `printCCOperand`; a subtle rule is the special `&` prefix when the base register is `SR` for absolute addressing. Integration risk is syntax fidelity: comments note msp430-as can silently miscompile if displacement expressions are printed with the wrong prefixing.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430InstPrinter.h`
Declares the MSP430 inst printer and its custom operand-print helpers. Compared with M68k, it is simpler and does not use a shared memory-printer template. It mainly exposes the printing surface needed by generated asm-writer code.


