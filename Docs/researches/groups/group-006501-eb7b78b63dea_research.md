## `sources/llvm-project/llvm/lib/Target/Hexagon/AsmParser/HexagonAsmParser.cpp`
- Purpose: Hexagon-specific `MCTargetAsmParser` that tokenizes/parses assembly, matches instructions via TableGen-generated matcher code, builds `MCInst` packets (`Hexagon::BUNDLE`), validates them, and emits object-streamer directives and attributes.
- Important symbols/configuration: file-scope CLI knobs control diagnostics and behavior (`mwarn-missing-parenthesis`, `merror-missing-parenthesis`, signed/unsigned mismatch warnings, noncontiguous-register warnings/errors, `hexagon-add-build-attributes`). `HexagonAsmParser` owns packet state via `MCB` and `InBrackets`. `HexagonOperand` models token/register/immediate operands and exposes a large set of matcher predicates (`iss*Imm`, `isu*Imm`, `isa30_2Imm`, etc.) used by `HexagonGenAsmMatcher.inc`.
- Dependencies: tightly coupled to `HexagonMCInstrInfo`, `HexagonMCExpr`, `HexagonMCChecker`, `HexagonMCELFStreamer`, `HexagonTargetStreamer`, and the generated assembler matcher/register matcher include. It also depends on generic MC parser infrastructure (`MCAsmParser`, `AsmLexer`, `MCExpr`, `MCStreamer`).
- Integration role: handles Hexagon packet syntax `{ ... }`, bundle options like `:endloop0` and `:mem_noshuf`, target directives (`.falign`, `.comm`/`.lcomm`, `.subsection`, `.attribute`), feature-gated register acceptance, and a large post-match rewrite stage in `processInstruction` that canonicalizes aliases/pseudos into encodable instructions or GP-relative constant loads.
- Risks: parsing relies on custom token lookahead/unlex and heuristic label detection, so grammar edge cases are concentrated here. Object-output handling uses `hasRawTextSupport()` to distinguish streamer kinds and then `static_cast`s to ELF-specific streamers. Multiple opcode rewrite paths here overlap with asm printer/disassembler remapping and can drift. `tryParseRegister`’s colon/dot/noncontiguous handling is subtle and easy to regress.
- Study notes: start with `matchAndEmitInstruction`, `parseInstruction`, and `processInstruction`; then trace how `HexagonOperand::CheckImmRange` feeds matcher constraints. The generated `HexagonGenAsmMatcher.inc` is essential context for why so many `is*Imm` helpers exist.

## `sources/llvm-project/llvm/lib/Target/Hexagon/BitTracker.cpp`
- Purpose: target-independent SSA bit-propagation engine implementation. It tracks each virtual-register bit as constant `0/1`, reference-to-another-bit, or top/bottom-equivalent lattice values, then propagates through CFG and uses.
- Important symbols/configuration: pretty-printers for `BitValue`/`RegisterCell`; `RegisterCell` operations (`meet`, `insert`, `extract`, `rol`, `fill`, `cat`, `cl`, `ct`, `regify`); `MachineEvaluator` helpers (`eIMM`, `eADD`, `eSUB`, shifts, logical ops, extend/extract/insert helpers); worklist engine methods (`visitPHI`, `visitNonBranch`, `visitBranchesFrom`, `runEdgeQueue`, `runUseQueue`, `run`).
- Dependencies: uses `MachineFunction`, `MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, and evaluator callbacks supplied by a target-specific subclass. The generic default evaluator only handles `REG_SEQUENCE` and `COPY`.
- Integration role: this is the reusable engine underneath Hexagon bit-level analyses/optimizations. It records executable CFG edges and executable instructions separately, processes PHIs with lattice meet, reevaluates dependent uses when cells change, and supports branch-sensitive propagation through target-provided branch evaluation.
- Risks: semantics are dense and correctness depends on the `MachineEvaluator` honoring ref/self conventions. `toInt` iterates bits in a way that appears opposite to the documented “bit 0 is LSB” convention, so consumers should verify expectations carefully. `fill(B,E,...)` behaves like a half-open range, unlike `BitMask`’s inclusive semantics; that mismatch is easy to misuse. Queue processing uses early `return` in some duplicate/revisited cases, which is subtle but intentional-looking.
- Study notes: read this together with `BitTracker.h`. The algorithm is easiest to follow by tracing one PHI update (`visitPHI`) and one non-PHI reevaluation (`visitNonBranch`) while watching how `RegisterCell::meet` bottoms bits to self-refs.

## `sources/llvm-project/llvm/lib/Target/Hexagon/BitTracker.h`
- Purpose: public API and core data model for the bit tracker.
- Important symbols/configuration: `BitRef` identifies `(register, bit)`; `RegisterRef` wraps `(Register, subreg)`; `BitValue` defines the lattice (`Top`, `Zero`, `One`, `Ref`) with “bottom” encoded as self-reference; `BitMask` represents bit ranges; `RegisterCell` is the per-register bit vector; `MachineEvaluator` is the target hook point for register-class tracking, subregister masks, non-branch evaluation, and branch evaluation.
- Dependencies: generic LLVM CodeGen types, `SmallVector`, `SetVector`, `DenseSet`, queues, and STL maps/sets. No Hexagon-specific headers appear here.
- Integration role: provides the contract Hexagon-specific passes can use: build a `MachineEvaluator`, run `BitTracker`, query `get`, mutate with `put`/`subst`, or incrementally `visit` modified instructions.
- Risks: the lattice semantics are non-obvious, especially the overloaded use of `Reg == 0` for anonymous/self-like refs. `MachineEvaluator::mask` and `composeWithSubRegIndex` are only partially implemented by default, so subregister-aware users must override them. The API assumes whole-register defs in several places (`putCell`, `visitNonBranch`).
- Study notes: the comments are unusually important; they define the correctness model. `BitValue::meet`, `RegisterCell::self/top/ref`, and the virtual `MachineEvaluator` methods are the minimum concepts to internalize before reading the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/CMakeLists.txt`
- Purpose: build definition for the Hexagon backend.
- Important symbols/configuration: `set(LLVM_TARGET_DEFINITIONS Hexagon.td)` drives all TableGen outputs. This file generates matcher/writer/calling-conv/DAG-isel/packetizer/disassembler/instr-info/emitter/register-info/SDNode/subtarget `.inc` files and exposes `HexagonCommonTableGen`.
- Dependencies: `HexagonCodeGen` is assembled from a large backend source list and links against LLVM analysis/codegen/core/MC/selection DAG support plus Hexagon-specific components (`HexagonAsmParser`, `HexagonDesc`, `HexagonInfo`).
- Integration role: top-level aggregation point for Hexagon codegen plus subdirectories `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo`.
- Risks: most Hexagon source files depend on generated headers from `Hexagon.td`, so feature or instruction-description edits fan out widely. Link-component coupling is explicit here; adding/removing backend functionality often requires touching this list.
- Study notes: use this as the source inventory and generated-file map. It also shows that `BitTracker.cpp` is part of `HexagonCodeGen`, even though the implementation itself is target-independent.

## `sources/llvm-project/llvm/lib/Target/Hexagon/Disassembler/CMakeLists.txt`
- Purpose: build definition for the standalone Hexagon disassembler component.
- Important symbols/configuration: defines `LLVMHexagonDisassembler` from `HexagonDisassembler.cpp`.
- Dependencies: links `HexagonDesc`, `HexagonInfo`, `MC`, `MCDisassembler`, and `Support`.
- Integration role: packages the MC-level decoder as the Hexagon disassembly library and adds it to the overall `Hexagon` component.
- Risks: minimal here; any decode-table or MC dependency changes must stay aligned with the linked Hexagon descriptor/info libraries.
- Study notes: this file is mainly useful for dependency boundaries: the disassembler is MC-layer code, not CodeGen-layer code.

## `sources/llvm-project/llvm/lib/Target/Hexagon/Disassembler/HexagonDisassembler.cpp`
- Purpose: MC disassembler for Hexagon packets and standalone instructions, including duplex decoding, constant extenders, new-value consumer resolution, and packet validation.
- Important symbols/configuration: `HexagonDisassembler` stores `MCII`, `CurrentBundle`, `CurrentExtender`, and `CurrentInstruction`. Core methods are `makeBundle`, `getInstruction`, `getInstructionBundle`, `getSingleInstruction`, `remapInstruction`, and `onSymbolStart`. Many static decoder helpers map encoded register/immediate fields into MC operands.
- Dependencies: uses `HexagonMCInstrInfo`, `HexagonMCChecker`, generated decoder tables from `HexagonDepDecoders.inc` and `HexagonGenDisassemblerTables.inc`, and generic `MCDisassembler` infrastructure.
- Integration role: registered in `LLVMInitializeHexagonDisassembler()`. It decodes packets as validated `Hexagon::BUNDLE`s, exposes either whole-bundle or one-instruction-at-a-time APIs, resets bundle state at symbol boundaries, and converts some raw encodings into nicer mapped opcodes (`allocframe`, `return`, `deallocframe` forms).
- Risks: statefulness matters. `getInstruction` depends on cached bundle state across calls, and `onSymbolStart` exists specifically to avoid bad cross-label packet assembly. Decoder tables and manual register tables are hard-coded and must stay synchronized with TableGen and target register definitions. New-value lookback logic is subtle and architecture-specific.
- Study notes: the three key flows are packet assembly (`makeBundle`), duplex/non-duplex decode in `getSingleInstruction`, and new-value operand repair after decode. Compare `remapInstruction` here with opcode remapping in the parser and asm printer.

## `sources/llvm-project/llvm/lib/Target/Hexagon/Hexagon.h`
- Purpose: top-level public interface for Hexagon backend passes and pass initialization hooks.
- Important symbols/configuration: extern pass IDs (`HexagonCopyHoistingID`, `HexagonExpandCondsetsID`, etc.), `initializeHexagon*Pass` declarations, and factories like `createHexagonPacketizer`, `createHexagonISelDag`, `createHexagonTargetTransformInfoPass`, and many Hexagon-specific `FunctionPass` creators.
- Dependencies: LLVM pass infrastructure (`PassRegistry`, `Pass`, `FunctionPass`, `ImmutablePass`) and `CodeGenOptLevel`.
- Integration role: central declaration point used by target machine/pipeline setup and any client code instantiating Hexagon-specific passes.
- Risks: this is a manual declaration inventory; it can drift from actual implementations or pass-registration names if not kept synchronized.
- Study notes: treat it as a pass catalog. It shows the optimization/late-lowering surface area of the backend without exposing implementations.

## `sources/llvm-project/llvm/lib/Target/Hexagon/Hexagon.td`
- Purpose: master TableGen description of the Hexagon target: features, predicates, instruction mappings, included target description fragments, processor models, parser/writer declarations, and the final `Target` definition.
- Important symbols/configuration: subtarget features for architecture versions, HVX variants/lengths, audio/ZReg/qfloat/IEEE FP, packet/new-value/memops/small-data/mem_noshuf/cabac, and tinycore. Predicates couple codegen conditions with assembler predicates. `InstrMapping` definitions encode relationships for predication, `.new` forms, new-value stores, address-mode conversions, reg-vs-imm forms, and pseudo/real mappings. Processor models enumerate `generic`, `hexagonv5` through `hexagonv81`, plus tinycore variants.
- Dependencies: includes a large chain of Hexagon `.td` fragments for schedules, registers, operands, instruction formats, mappings, intrinsics, patterns, and calling conventions. The CMake file turns this into many generated `.inc` files consumed across parser/disassembler/codegen.
- Integration role: authoritative source for TableGen-generated matcher tables, instruction info, disassembler tables, register info, assembler parser configuration, and processor feature sets.
- Risks: high fan-out. Small field or predicate changes can alter matching, encoding, scheduling, and feature gating simultaneously. Mapping definitions rely on stable field naming across instruction records. Processor feature lists are hand-maintained and easy to misconfigure.
- Study notes: for architecture/feature questions, start here. For parser/disassembler behavior, pay attention to `HexagonAsmParser`, `HexagonAsmParserVariant`, `HexagonAsmWriter`, and feature predicates like `HasMemNoShuf`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonAsmPrinter.cpp`
- Purpose: lowers Hexagon `MachineInstr`/bundles to MC and assembly output, emits ELF target attributes, and implements Hexagon-specific XRay sled lowering.
- Important symbols/configuration: `printOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `smallData`, `ScaleVectorOffset`, `HexagonProcessInstruction`, `emitInstruction`, `emitStartOfAsmFile`, `emitEndOfAsmFile`, `emitAttributes`, `LowerPATCHABLE_*`, and `EmitSled`.
- Dependencies: `AsmPrinter`, `HexagonInstPrinter`, `HexagonMCExpr`, `HexagonMCInstrInfo`, `HexagonTargetStreamer`, register/subtarget info, and `HexagonLowerToMC`.
- Integration role: the backend’s final textual/object emission stage. It canonicalizes bundles before emission, rewrites certain pseudos/aliases to raw encodings, materializes `CONST32/CONST64` via small-data sections for object output, scales vector offsets, preserves labels for address-taken fallthrough blocks, and emits XRay sled packets with explicit control-flow and save/restore sequences.
- Risks: large manual rewrite table overlaps semantically with parser/disassembler remapping and can drift. Section switching in `smallData` is stateful and ELF-specific. XRay event lowering explicitly notes a register-move aliasing hazard when source/destination argument registers conflict, and fixed sled sizing is a correctness requirement for runtime patching.
- Study notes: `emitInstruction` shows the normal packet path; `HexagonProcessInstruction` is the opcode-rewrite hub. Compare constant materialization here with `processInstruction` in the asm parser.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonAsmPrinter.h`
- Purpose: declaration of the Hexagon asm printer pass.
- Important symbols/configuration: `HexagonAsmPrinter` subclasses `AsmPrinter`, caches `Subtarget`, overrides `runOnMachineFunction`, `isBlockOnlyReachableByFallthrough`, `emitInstruction`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `emitStartOfAsmFile`, and `emitEndOfAsmFile`, and declares Hexagon/XRay-specific lowering helpers.
- Dependencies: `HexagonSubtarget`, `AsmPrinter`, `MachineFunction`, and `MCStreamer`.
- Integration role: pass interface consumed by LLVM pass registration and by the implementation in `HexagonAsmPrinter.cpp`.
- Risks: implementation depends on `Subtarget` being set per function in `runOnMachineFunction`; callers should not assume the object is reusable without that lifecycle. The header exposes a fairly broad helper surface, so implementation changes can ripple.
- Study notes: small but useful as the contract summary for the asm-printer implementation, especially the XRay-specific entry points and the per-function `Subtarget` setup.
