## `sources/llvm-project/llvm/lib/Target/Mips/CMakeLists.txt`
- Top-level build wiring for the MIPS target backend. It declares the `Mips` component group, sets `Mips.td` as the TableGen root, and generates most backend artifacts (`*Gen*.inc`) for asm matching/writing, instruction info, DAG/GlobalISel, register banks, disassembly, calling convention, and Exegesis.
- `add_llvm_target(MipsCodeGen ...)` collects the full codegen implementation set, including MIPS16, microMIPS, SelectionDAG, GlobalISel, frame lowering, branch expansion, PIC/call passes, and target machine/object file glue.
- Link dependencies show the backend sits on LLVM `MC`, `CodeGen`, `SelectionDAG`, `GlobalISel`, `TargetParser`, etc., while also depending on sibling MIPS libraries `MipsDesc` and `MipsInfo`.
- Integration role: this is the build entry point that ensures generated decoder/printer/emitter tables stay in sync with `Mips.td`.
- Risk/study note: changes to fixup/decoder/register behavior often require matching TableGen changes here; missing a generated include target can create build-only or link-only failures.

## `sources/llvm-project/llvm/lib/Target/Mips/Disassembler/CMakeLists.txt`
- Builds the disassembler-side MC library `LLVMMipsDisassembler` from `MipsDisassembler.cpp`.
- Linked only against MC-layer pieces: `MCDisassembler`, `MC`, `MipsInfo`, `Support`, which confirms this code lives below codegen and above raw target metadata.
- Added to the `Mips` component so target registration can discover it through standard LLVM MC initialization.
- Study note: useful as the boundary showing disassembly is isolated from `MipsCodeGen`; runtime decoder logic is expected to be fully table/MC driven.

## `sources/llvm-project/llvm/lib/Target/Mips/Disassembler/MipsDisassembler.cpp`
- Implements the MC disassembler for MIPS, MIPS64, and microMIPS. `MipsDisassembler` derives from `MCDisassembler`, captures endianness plus `FeatureMicroMips`, and exposes feature queries (`hasMips32r6`, `isFP64`, `isGP64`, `hasCnMips`, etc.) used by decode helpers.
- Key integration points are `LLVMInitializeMipsDisassembler()` and `getInstruction()`. Registration binds big- and little-endian targets to separate constructors; `getInstruction()` performs staged decode-table selection based on ISA mode, instruction width, revision, FP/GPR width, and vendor extensions before falling back to failure.
- Most of the file is hand-written operand/instruction decoding glue used by `MipsGenDisassemblerTables.inc`: register-class decoders, memory operand decoders, branch/jump immediate decoders, microMIPS-specific scaled immediates, and opcode-rewriting helpers for ambiguous encodings (`DecodeDEXT`, `DecodeDINS`, grouped branch decoders, CRC operand fixups).
- Dependencies are entirely MC-layer: `MCDecoder`, `MCContext`, `MCRegisterInfo`, generated decoder tables, plus `MipsMCTargetDesc.h`/`MipsTargetInfo.h` for enums and target handles.
- Risks: this file hardcodes many ISA quirks and opcode reinterpretations, so TableGen-generated changes can silently desynchronize with handwritten helpers. Several `llvm_unreachable()` paths assume generated tables never dispatch illegal encodings. `DecodeFIXMEInstruction()` is an explicit placeholder that compiles the backend while guaranteeing decode failure for an unsupported encoding.
- Study note: `readInstruction32()` is especially important for microMIPS because little-endian byte ordering differs from standard MIPS.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/CMakeLists.txt`
- Defines `LLVMMipsDesc`, the MC/target-description library for MIPS.
- File list spans ABI description, asm backend, object writers/streamers, inst printer, asm info, code emitter, target registration, option records, and Windows COFF support.
- Link dependencies (`MC`, `CodeGenTypes`, `MipsInfo`, `TargetParser`) show this layer is the bridge between generated target metadata and object/assembly emission.
- Integration role: this is the core MC library consumed by assembler, disassembler, object writers, and parts of backend codegen.
- Study note: almost every file here feeds either target registration or relocation/object format correctness.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIFlagsSection.cpp`
- Implements value translation and emission for the MIPS ELF ABI flags section.
- `getFpABIValue()` maps internal `FpABIKind` states to `GNU_MIPS_ABI_FP_*` constants, with special handling for O32 + 64-bit FP mode and odd single-precision register usage.
- `getFpABIString()` only supports textual names for `XX`, `32`, and `64`; unsupported values intentionally trap via `llvm_unreachable()`.
- `operator<<(MCStreamer&, MipsABIFlagsSection&)` serializes the ELF ABI flags record field-by-field in ABI-defined order.
- Integration role: used when emitting ELF metadata that communicates ISA level, register sizes, ASE usage, and FP ABI to linkers/tools.
- Risk: the textual/string API is deliberately incomplete; callers must not request unsupported kinds like `SOFT`/`SINGLE` here.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIFlagsSection.h`
- Declares `MipsABIFlagsSection`, the in-memory model for `.MIPS.abiflags` data.
- Important fields: ISA level/revision, GPR/CPR sizes, ISA extension, ASE bitmask, `OddSPReg`, `Is32BitABI`, and protected `FpABI`. `FpABIKind` abstracts `.module`/ABI flag FP modes.
- Template helpers derive all fields from a predicate provider with methods like `hasMips64r6()`, `hasMSA()`, `isABI_O32()`, `useSoftFloat()`, `useOddSPReg()`. This keeps the class decoupled from any concrete subtarget class.
- Integration role: a pure metadata adapter between subtarget feature predicates and emitted ELF ABI flags.
- Risks: `setISALevelAndRevisionFromPredicates()` ends in `llvm_unreachable("Unknown ISA level!")`, so predicate libraries must always expose a recognizable base ISA. `getCPR1SizeValue()` deliberately forces `AFL_REG_32` for FPXX, which is subtle and easy to overlook in ABI debugging.
- Study note: `setAllFromPredicates()` is the main entrypoint; it captures the intended derivation order.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIInfo.cpp`
- Implements ABI selection and ABI-dependent register/opcode queries used across MC and codegen layers.
- Exposes two hidden command-line flags at file scope: `mips-jalr-reloc` and `mno-check-zero-division`. Their placement makes them visible to both asm parser and codegen libraries.
- `computeTargetABI()` resolves explicit `ABIName`, triple ABI hints, and pointer width defaults into `O32`, `N32`, or `N64`.
- Other helpers select argument registers, callee-allocated arg area size, stack/frame/global/null pointer registers, pointer-sized arithmetic opcodes, zero register, and EH data registers.
- Integration role: centralizes ABI policy so printer/emitter/backend code does not duplicate O32/N32/N64 conditionals.
- Risk: `computeTargetABI()` asserts on unknown non-empty ABI strings; bad option plumbing fails hard instead of degrading.
- Study note: `ArePtrs64bit()` and `AreGprs64bit()` are intentionally different; N32 has 32-bit pointers but 64-bit GPRs.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIInfo.h`
- Declares the lightweight `MipsABIInfo` value type and its public query surface.
- Core symbol is `enum class ABI { Unknown, O32, N32, N64 }`, with constructors/factories plus predicates `IsO32/IsN32/IsN64`.
- Integration role: this header is the stable ABI decision API consumed by asm info, backend creation, stack/register selection, and calling convention support.
- Risk/study note: ordering operator is relied on by generated subtarget logic to resolve conflicting ABI options, so enum ordering is semantically significant.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsAsmBackend.cpp`
- Implements the MIPS `MCAsmBackend`: fixup value adjustment, relocation forcing, fixup application, fixup-name parsing, fixup metadata tables, object-writer creation, and NOP emission.
- `adjustFixupValue()` is the core relocation encoding policy. It handles masking, HI/LO carry rules, branch scaling, PC-relative biasing, microMIPS branch encodings, range checking, and emits user-facing assembler errors via `MCContext::reportError`.
- `applyFixup()` combines relocation decisions with endianness-aware byte patching. It has special little-endian microMIPS byte-order handling (`needsMMLEByteOrder`, `calculateMMLEIndex`) because halfwords are stored differently from standard MIPS LE.
- `getFixupKind()` maps relocation names to `MCFixupKind`; `getFixupKindInfo()` provides bit offsets/sizes via parallel big-endian and little-endian tables that must stay synchronized with `MipsFixupKinds.h`.
- `createMipsAsmBackend()` chooses Windows COFF vs ELF backend and derives `IsN32` from `MipsABIInfo`.
- Risks: fixup tables are highly order-sensitive and ABI-sensitive; any mismatch with `MipsFixupKinds.h` or emitter fixup creation will corrupt object encoding. `writeNopData()` currently emits zeros unconditionally, with a FIXME noting 16-bit instruction mode is not specially handled.
- Study note: this file is the best place to trace how MC fixups become on-disk bitfields.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsAsmBackend.h`
- Declares `MipsAsmBackend`, a subclass of `MCAsmBackend` holding `Triple TheTriple` and `bool IsN32`.
- Public overrides are exactly the backend contract points used in the `.cpp`: object writer creation, fixup application, fixup-kind lookup/info, and nop-data emission.
- Integration role: this is the MC-layer object-format/relocation backend instantiated from target registration.
- Study note: the constructor encodes endianness directly from the triple; there is no separate runtime endianness toggle here.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsBaseInfo.h`
- Provides shared low-level MC definitions for MIPS: operand target flags, instruction format bits, operand type enums, and small register-conversion helpers.
- `namespace MipsII` defines `TOF` relocation/operand flags (`MO_GOT`, `MO_TLSGD`, `MO_HIGHER`, `MO_JALR`, `MO_DLLIMPORT`, etc.) and TSFlags layout (`FrmR`, `FrmI`, `IsCTI`, `HasForbiddenSlot`, `HasFCCRegOperand`).
- Helpers `getMSARegFromFReg()` and `getFloatRegFromFReg()` translate between FPU and MSA register namespaces.
- Integration role: shared semantic constants used by emitter, printer, and backend instruction metadata consumers.
- Risk/study note: TSFlags bit meanings are ABI-critical for generated instruction info; changing them requires synchronized TableGen usage.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFObjectWriter.cpp`
- Implements the MIPS ELF object writer, especially relocation type selection, relocation ordering, and “relocate with symbol vs section” policy.
- `getRelocType()` maps `MCFixup` kinds and `MCValue` specifiers to ELF relocation numbers, including compound relocations for 64-bit forms and TLS symbol typing (`STT_TLS`).
- `sortRelocs()` encodes a MIPS-specific ABI rule: on REL-style ABIs, HI16/GOT16-style relocations must be ordered near matching LO16 relocations so linkers can reconstruct split addends. The code stable-sorts by offset, then reorders via a list and matching heuristic.
- `needsRelocateWithSymbol()` is the section-vs-symbol decision table. It includes special handling for `STO_MIPS_MICROMIPS`, paired HI/LO relocations, and many conservative `true` returns for under-confirmed cases.
- Integration role: this is the ELF relocation semantics center for MIPS object emission.
- Risks: relocation matching rules are subtle and ABI historical rather than purely spec-driven; wrong ordering or symbol/section decisions produce linker-only failures. The file explicitly notes unsupported MIPS16 relocation paths.
- Study note: `getMatchingLoType()` and `sortRelocs()` are key for understanding why MIPS relocation streams are not just offset-sorted.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFStreamer.cpp`
- Defines `MipsELFStreamer`, a custom `MCELFStreamer` that tracks used registers and labels requiring microMIPS marking.
- Constructor creates a `MipsRegInfoRecord` and stores it in `MipsOptionRecords`; `emitInstruction()` forwards to base emission, records physical register usage from operands, then calls `createPendingLabelRelocs()`.
- `createPendingLabelRelocs()` marks pending labels with `ELF::STO_MIPS_MICROMIPS` when the target streamer says microMIPS is enabled. Labels are cleared on section switches and raw value/int emission to avoid mis-marking data labels.
- CFI label emission is overridden so frame labels are emitted but not accidentally recorded for microMIPS marking.
- Integration role: this class stitches together object emission, ELF symbol marking, and `.reginfo`/`.MIPS.options` tracking.
- Risk: correctness depends on the delayed-label queue being cleared at all non-instruction emission sites; missing one would incorrectly mark symbols as microMIPS code.
- Study note: this file is the control point for ELF symbol `st_other` microMIPS tagging.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFStreamer.h`
- Declares `MipsELFStreamer` and its extra state: `MipsOptionRecords`, `RegInfoRecord`, and pending `Labels`.
- Public overrides correspond to the specialized behaviors in the implementation: instruction emission, label tracking, section/value/int emission hooks, CFI hooks, option-record emission, and pending label processing.
- Integration role: interface for the custom ELF streamer registered in target initialization.
- Study note: comments clearly explain why each override exists, which makes this header useful for navigating the object-emission lifecycle.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsFixupKinds.h`
- Enumerates all MIPS target-specific `MCFixupKind` values.
- Coverage includes base data fixups, branch/jump fixups, HI/LO/HIGHER/HIGHEST, GOT/TLS families, GP-relative compound fixups, microMIPS PC-relative variants, subtraction fixups, and JALR relocations.
- Integration role: canonical enum shared by code emitter, asm backend, asm info specifier mapping, and object writer relocation selection.
- Risk: the order is contractually tied to `MCFixupKindInfo` tables in `MipsAsmBackend.cpp`; reordering or inserting without synchronized updates will break encoding.
- Study note: comments on each enumerator describe the intended ELF relocation mapping and are the quickest reference for relocation coverage.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsInstPrinter.cpp`
- Implements assembly printing from `MCInst` to textual MIPS syntax, including aliases and a few mode-dependent directives.
- `printInst()` wraps certain opcodes with `.set push/.set mips32r2/.set pop` for `RDHWR*`, and prints custom `save`/`restore` spellings for compressed forms before falling back to generated writer output and manual aliases.
- Alias logic covers common canonicalizations such as `beq $zero,$zero` -> `b`, `beqz`/`bnez`, `bal`, `jr`, `jalr`, `not`, and `move`.
- Operand printers handle branch target address formatting, jump immediates, memory syntax, FCC condition-code strings, save/restore operands, and register lists.
- Integration role: human-readable assembler/disassembler output sits on top of generated `MipsGenAsmWriter.inc` plus these handwritten special cases.
- Risks: aliases are semantics-preserving only under precise register patterns; changing operand order/decoding elsewhere can alter printed syntax unexpectedly. `printSHFMask()` is still unimplemented.
- Study note: this file pairs naturally with `MipsDisassembler.cpp`; together they define the decode-print user experience.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsInstPrinter.h`
- Declares `MipsInstPrinter` and the MIPS condition-code enums used by the printer side.
- Public API includes generated mnemonic access, full instruction printing, alias printing hooks, and custom alias operand printing.
- Private helpers mirror the implementation’s formatting responsibilities: operand classes, immediates, memory, FCC, aliases, save/restore, and register lists.
- Integration role: MC text emission interface registered in `MipsMCTargetDesc.cpp`.
- Study note: moving `FPBranchCode`/`CondCode` here avoids a circular dependency between codegen and asm-printer libraries.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCAsmInfo.cpp`
- Implements target-specific asm-info behavior for ELF and COFF, plus MIPS specifier-expression printing/evaluation.
- Constructors set endianness, pointer/stack slot size, internal/private symbol prefixes by ABI, directives (`.2byte`, `.4byte`, `.8byte`, `.space`), exception model, and debug/CFI behavior.
- `printImpl()` renders MIPS relocation specifiers like `%hi`, `%lo`, `%got_page`, `%call16`, `%pcrel_hi`, etc. `evaluate()` converts `MCSpecifierExpr` into `MCValue` specifiers and has a special case for `%hi/%lo(%neg(%gp_rel(X)))`.
- `Mips::createGpOff()` constructs the nested expression form used for GP-offset lowering; `isGpOff()` pattern-matches it back.
- Integration role: this is the textual and semantic bridge between assembler syntax and relocation-bearing `MCExpr` trees.
- Risks: specifier evaluation rejects subexpressions with `SubSym`; some expression shapes are intentionally unsupported. The special GP-offset nesting is subtle and shared with emitter/backend logic.
- Study note: good file for tracing how `%foo(sym)` syntax becomes fixups.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCAsmInfo.h`
- Declares ELF/COFF asm-info subclasses and the MIPS `Specifier` enum used inside `MCSpecifierExpr`.
- `Specifier` values cover call, GOT, TLS, GP-relative, HI/LO/HIGHER/HIGHEST, negation, and PC-relative forms, plus `S_Special` for internal handling.
- Integration role: shared header for parser/emitter/backend code that needs a typed relocation-specifier vocabulary.
- Study note: `Specifier` numbering starts at `FirstTargetFixupKind`, aligning this namespace with fixup-oriented infrastructure.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCCodeEmitter.cpp`
- Converts `MCInst` to encoded bytes and produces associated fixups. This is the front end of object emission before `MipsAsmBackend` patches/serializes relocations.
- `encodeInstruction()` performs late instruction rewriting before TableGen emission: large 64-bit shifts are lowered to `*32` opcodes, compact branches are register-swapped to satisfy encoding constraints, and microMIPS opcode remapping is attempted through generated mapping helpers.
- The file contains many operand encoders for branches, jumps, memory forms, scaled immediates, register lists, MOVEP encoding, `%specifier(expr)` fixup creation, and microMIPS-specific PC-relative offsets.
- `getExprOpValue()` is the major relocation bridge: it maps `MCSpecifierExpr` forms to `Mips::fixup_*` kinds, with mode-sensitive selection between standard MIPS and microMIPS fixups.
- Integration role: emits raw instruction words and fixup records consumed by asm backend/object writer.
- Risks: there is a tight contract with generated `MipsGenMCCodeEmitter.inc`, `MipsFixupKinds.h`, and `MipsAsmBackend.cpp`. Incorrect late-lowering or offset biasing will usually surface only as runtime misdecode or linker errors.
- Study note: `addFixup()` and the branch-target helpers are the shortest path to understanding MIPS PC-relative relocation conventions.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCCodeEmitter.h`
- Declares `MipsMCCodeEmitter`, its endianness/context state, and the large helper surface used by TableGen-generated encoder code.
- Public methods expose operand encoders for standard MIPS, microMIPS, branch/jump variants, memory encodings, register lists, special immediates, and expression/fixup lowering.
- Private helper `LowerCompactBranch()` documents that some branch legality is normalized just before encoding.
- Integration role: interface boundary between generated binary encoders and handwritten MIPS relocation/immediate logic.
- Study note: this header doubles as an index of all custom encoder methods referenced from TableGen.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCTargetDesc.cpp`
- Central MC target-registration file for MIPS.
- Initializes generated MC instruction/register/subtarget descriptors, CodeView register mappings, default CPU selection (`selectMipsCPU()`), MC asm info, subtarget info, inst printer, code emitter, asm backend, ELF/COFF streamers, target streamers, and instruction analysis.
- `MipsMCInstrAnalysis::evaluateBranch()` classifies final operands by operand type to compute absolute or PC-relative branch targets for tools.
- `LLVMInitializeMipsTargetMC()` registers all MC-layer factories for four targets: `mips`, `mipsel`, `mips64`, `mips64el`.
- Integration role: this is the assembly/disassembly/object-emission bootstrap for the target.
- Risks: factory registration must stay consistent across endian/word-size variants; a missing registration disables a whole MC feature path at runtime.
- Study note: if a MIPS MC feature is “not found,” this file is the first place to verify registration.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCTargetDesc.h`
- Public declaration header for MIPS MC target-description entrypoints.
- Declares factories for code emitters, asm backend, ELF/COFF object writers/streamers, and namespace `MIPS_MC` helpers such as `selectMipsCPU()` and CodeView register mapping.
- Includes generated register, instruction, and subtarget enums so downstream code can use `Mips::*` register/opcode/feature constants.
- Integration role: umbrella header tying together target factories and generated metadata.
- Study note: this is the main include surface for the MIPS MC layer.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsOptionRecord.cpp`
- Implements emission and update of MIPS option/register-info records used in ELF objects.
- `EmitMipsOptionRecord()` emits either `.MIPS.options` `ODK_REGINFO` for N64 or legacy `.reginfo` for other ELF ABIs, with correct section types, flags, alignment, and record layout.
- `SetPhysRegUsed()` walks subregisters and accumulates usage masks into GPR/COP0/COP1/COP2/COP3 bitmasks based on register-class membership; MSA registers are treated as COP1/FPU usage.
- Integration role: feeds object-level register usage metadata from streamed instructions, via `MipsELFStreamer`.
- Risks: mask computation depends on register-class coverage being complete and subregister-inclusive; any class changes can skew emitted `.reginfo`/`.MIPS.options`.
- Study note: useful for understanding how final object files communicate architectural resource usage beyond relocations.
