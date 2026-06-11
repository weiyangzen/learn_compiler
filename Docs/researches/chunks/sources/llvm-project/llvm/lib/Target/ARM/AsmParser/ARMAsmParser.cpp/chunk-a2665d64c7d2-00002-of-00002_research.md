## `sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp`

This chunk covers the later ARM assembler parser pipeline: operand/mnemonic normalization, semantic validation after TableGen matching, opcode rewriting/alias lowering, directive parsing, near-miss diagnostics, architecture-extension feature toggling, and target parser registration.

**Purpose and Integration Role**

The visible code sits between textual ARM/Thumb assembly and emitted `MCInst`s. It refines parsed operands before matching, validates constraints TableGen cannot express, rewrites pseudo/alias forms into real opcodes, advances IT/VPT block state, emits instructions/directives through `MCStreamer`/target streamer APIs, and registers `ARMAsmParser` for ARM/Thumb little/big endian targets.

**Important Symbols and Behavior**

- `validateInstruction(MCInst &, OperandVector &, unsigned)` enforces context-sensitive ARM rules: IT/VPT legality, register-list restrictions, writeback conflicts, branch ranges, Thumb immediate relocation requirements, CDE coprocessor configuration, MVE register overlap rules, hint/barrier predicability, and several ARM/Thumb unpredictable cases.
- `processInstruction(...)` rewrites matched instructions into preferred or real encodings. Examples include:
  - Thumb narrow/wide selection respecting `.w`.
  - `ldr =imm` constant-pool pseudo lowering to `MOV`/`MVN`/`MOVW` when possible, otherwise constant pool load.
  - NEON `VLD`/`VST` complex aliases expanded into concrete opcodes with computed register spacing.
  - push/pop and single-register load/store multiple aliases converted to load/store forms.
  - shift aliases lowered to `MOV`/shift opcodes.
  - IT/VPT state initialized on `ITasm`, `t2IT`, and MVE VPT opcodes.
- `MatchInstruction(...)` implements implicit IT block handling for Thumb2: it attempts match inside existing implicit IT, outside IT, then in a new implicit IT block.
- `matchAndEmitInstruction(...)` orchestrates matching, validation, repeated post-processing, IT/VPT advancement, pending conditional instruction buffering, and final `Out.emitInstruction`.
- Directive entrypoint `ParseDirective(...)` dispatches ARM-specific directives including mode changes, unwind directives, literal emission, target feature directives, `.inst`, `.ltorg`, `.thumb_set`, and COFF SEH directives.
- Directive helpers include `.thumb`, `.arm`, `.thumb_func`, `.syntax`, `.code`, `.req`/`.unreq`, `.arch`, `.cpu`, `.fpu`, EHABI unwind directives, `.inst[.n/.w]`, `.align`, and Windows ARM SEH directives.
- `FilterNearMisses`/`ReportNearMisses` convert matcher near misses into cleaner diagnostics, suppressing duplicates and feature-noise.
- `enableArchExtFeature` maps named architectural extensions to feature bitsets and applies/clears them transitively after checking base architecture compatibility.
- `validateTargetOperandClass` supplies custom operand matching for literal immediates, mod immediates, and ARMv8 `sp` acceptance in `rGPR`.
- `isMnemonicVPTPredicable` recognizes MVE vector-predicable mnemonics using special cases plus a prefix table.
- `LLVMInitializeARMAsmParser()` registers this parser for `ARMLE`, `ARMBE`, `ThumbLE`, and `ThumbBE`.

**Dependencies Visible in the Chunk**

The implementation depends heavily on LLVM MC layer types and ARM backend generated data: `MCInst`, `MCOperand`, `MCInstrDesc`, `MCStreamer`, `MCAsmParser`, `MCExpr` subclasses, `MCSubtargetInfo`, `FeatureBitset`, `MCSymbol`, `ARM::` opcode/register/feature enums, `ARM_AM`, `ARMCC`, `ARMVCC`, `ARMBuildAttrs`, `ARMGenAsmMatcher.inc`, and target streamer methods such as `emitCode16`, `emitArch`, `emitFPU`, `emitFnStart`, `emitInst`, and ARM Win CFI emitters.

**Risks and Maintenance Notes**

- Much logic is manually opcode-indexed and operand-indexed. Comments repeatedly note that some validation should ideally be TableGen-generated; operand-order mistakes are a major risk.
- `processInstruction` mutates `MCInst` in many branches and loops until stable, so a new transform can accidentally chain with existing rewrites.
- IT/VPT state must advance only after validation/processing; this ordering is intentionally preserved to avoid inconsistent legality checks.
- NEON VLD/VST alias lowering uses arithmetic on register enum values plus computed spacing. This assumes register numbering layouts remain compatible.
- Directive parsing mixes object-format-specific behavior: ELF-only target directives and COFF-only SEH directives are selected in `ParseDirective`.
- `enableArchExtFeature` has a local extension table with FIXME comments; drift from target parser/TableGen feature definitions is possible.
- Several diagnostics use source-level `Operands` indexes rather than `MCInst` indexes, so changes to operand construction can misplace errors.

**Study Notes**

Read this chunk as the ARM assembler’s “semantic repair and policy” layer: TableGen handles broad syntax matching, while this code handles architectural special cases, GNU compatibility aliases, preferred encodings, mode state, and user-facing diagnostics. The most important flows are `matchAndEmitInstruction -> MatchInstruction -> validateInstruction -> processInstruction -> emitInstruction`, and `ParseDirective -> parseDirective* -> target streamer`. For debugging assembly behavior, check whether a case is rejected in `validateInstruction`, rewritten in `processInstruction`, or filtered earlier by `checkTargetMatchPredicate` / generated matcher diagnostics.
