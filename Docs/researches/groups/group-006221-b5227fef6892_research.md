## `sources/llvm-project/llvm/include/llvm/MC/MCInst.h`
- Purpose and key symbols: defines the core MC instruction model: `MCOperand` as a tagged union (`kRegister`, `kImmediate`, `kSFPImmediate`, `kDFPImmediate`, `kExpr`, `kInst`) and `MCInst` as opcode/flags/location plus `SmallVector<MCOperand, 6>`. Construction is mostly via static factories like `createReg`, `createImm`, `createExpr`; printing/debug hooks are ABI-visible.
- Integration, risks, study notes: sits at the center of MC parsing/printing/encoding and depends on `MCRegister`, `MCExpr`, `MCContext`, `SMLoc`, `raw_ostream`; storage is non-owning for `MCExpr*`/`MCInst*`, indexing is unchecked except via `assert`, and all setters assume the current kind is already correct, so misuse becomes debug-only failure.

## `sources/llvm-project/llvm/include/llvm/MC/MCInstBuilder.h`
- Purpose and key symbols: lightweight fluent builder around an owned `MCInst`; methods like `addReg`, `addImm`, `addExpr`, `setLoc` append pre-tagged `MCOperand`s and return `*this`.
- Integration, risks, study notes: convenience layer for tests, emitters, and target code that wants terse instruction construction; the implicit `operator MCInst&()` is ergonomic but easy to misuse if a temporary builder’s reference escapes.

## `sources/llvm-project/llvm/include/llvm/MC/MCInstPrinter.h`
- Purpose and key symbols: abstract target assembly printer with formatting controls (`UseMarkup`, `UseColor`, `PrintAliases`, `PrintImmHex`, `PrintHexStyle`, `PrintBranchImmAsAddress`, `SymbolizeOperands`), RAII helper `WithMarkup`, and required virtuals `getMnemonic`/`printInst`. Also defines alias-matching table shapes: `PatternsForOpcode`, `AliasPattern`, `AliasPatternCond`, `AliasMatchingData`.
- Integration, risks, study notes: depends on `MCAsmInfo`, `MCInstrInfo`, `MCRegisterInfo`, optional `MCInstrAnalysis`, and `MCSubtargetInfo`; this is the bridge from `MCInst` to target syntax and tablegen-generated alias logic. Study the alias condition kinds and printer state flags together, because formatting behavior and mnemonic selection are both driven here.

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrAnalysis.h`
- Purpose and key symbols: target hook class for instruction semantics at MC level; default predicates (`isBranch`, `isCall`, `isReturn`, `isBarrier`, etc.) forward to `MCInstrInfo`/`MCInstrDesc`, while overridable methods cover stateful multi-instruction analysis, branch target evaluation, memory operand address evaluation, dependency-breaking idioms, and PLT scanning.
- Integration, risks, study notes: used by disassemblers/objdump-style tools and printers that need semantic interpretation beyond raw opcodes; comments explicitly call out stateful analyses like RISC-V `auipc/jalr` and AArch64 `adrp/ldr`, so consumers must call `updateState`/`resetState` correctly or results can silently degrade.

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrDesc.h`
- Purpose and key symbols: table-driven instruction metadata. `MCOperandInfo` describes operand class/type/constraints/flags; `MCInstrDesc` describes opcode shape, defs, implicit uses/defs, scheduling class, size, generic/target flags, and many semantic predicates (`isPseudo`, `isBranch`, `mayLoad`, `isConvergent`, `isAuthenticated`, etc.).
- Integration, risks, study notes: this is the semantic backbone consumed by parsers, analyzers, schedulers, and rewriters. The layout is tightly coupled to tablegen-generated contiguous tables: `operands()` and implicit reg access use pointer arithmetic relative to `this`, so correctness depends on generated binary layout, not ordinary container ownership.

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrInfo.h`
- Purpose and key symbols: top-level instruction-set descriptor holding the opcode table, instruction name pool, deprecation metadata, and optional hwmode-dependent register-class tables. `InitMCInstrInfo` wires raw table pointers; `get` returns `MCInstrDesc`, `getName` resolves opcode names, `getDeprecatedInfo` is ABI-visible.
- Integration, risks, study notes: consumers treat this as the stable lookup service for opcode metadata. Notable implementation detail: descriptors are indexed “backwards” from `LastDesc`, so the table layout contract with generated code is non-obvious and worth remembering when tracing memory or debugging corrupted metadata.

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrItineraries.h`
- Purpose and key symbols: legacy/supplemental scheduling model based on execution stages and operand cycles. `InstrStage` models FU occupancy and overlap, `InstrItinerary` indexes stage/operand tables, and `InstrItineraryData` computes stage latency, operand cycle, forwarding, operand latency, and micro-op counts.
- Integration, risks, study notes: used as scheduling fallback when a full `MCSchedModel` is absent and still relevant to latency queries. The APIs return `std::optional` for missing data, so callers need to distinguish “unknown” from actual cycle counts instead of assuming zero.

## `sources/llvm-project/llvm/include/llvm/MC/MCLFI.h`
- Purpose and key symbols: declares two LFI-specific MC entry points, `initializeLFIMCStreamer` and `emitLFINoteSection`, with `MCStreamer`, `MCContext`, and `Triple` inputs.
- Integration, risks, study notes: this is a thin format/target hook surface for LFI support. The visible file notably has no header guard, so inclusion discipline or external protection matters.

## `sources/llvm-project/llvm/include/llvm/MC/MCLFIRewriter.h`
- Purpose and key symbols: abstract instruction rewriter for LFI-style transformations. Holds `MCContext`, owned `MCInstrInfo`/`MCRegisterInfo`, enable/disable state, convenience predicates (`isCall`, `mayLoad`, `mayModifyRegister`, etc.), diagnostics helpers, and pure virtual `rewriteInst`.
- Integration, risks, study notes: designed to sit between parsed/emitted `MCInst`s and an output `MCStreamer`; `onLabel` supports label-aware optimizations such as guard elimination. Register/instruction queries are metadata-driven, so target correctness depends on the supplied `MCInstrInfo`/`MCRegisterInfo` being accurate for the rewritten stream.

## `sources/llvm-project/llvm/include/llvm/MC/MCLabel.h`
- Purpose and key symbols: tiny value type for directional local labels, storing just an `Instance` counter; `MCContext` is the friend responsible for creation/uniquing.
- Integration, risks, study notes: used in assembler-local label management, not as a general symbol abstraction. Copy and assignment are deleted, reinforcing the “MCContext owns identity” model.

## `sources/llvm-project/llvm/include/llvm/MC/MCLinkerOptimizationHint.h`
- Purpose and key symbols: Mach-O linker-optimization-hint support. Defines `MCLOHType`, text/name/id conversion helpers, arity helper `MCLOHIdToNbArgs`, and storage/emission classes `MCLOHDirective` and `MCLOHContainer`.
- Integration, risks, study notes: explicitly Mach-O-only; `MachObjectWriter` consumes the container. The emit-size cache in `MCLOHContainer` is lazy and resettable, so mutation after size computation must go through the provided lifecycle.

## `sources/llvm-project/llvm/include/llvm/MC/MCMachObjectWriter.h`
- Purpose and key symbols: Mach-O object writer stack. `MCMachObjectTargetWriter` is the target-specific relocation hook layer; `MachObjectWriter` owns relocation tables, indirect symbol tracking, LOH data, string table, symbol tables, version/load-command state, and exposes many write/compute/bind helpers.
- Integration, risks, study notes: this is the main Mach-O emission backend behind `MCObjectStreamer`. Key study areas are deferred relocation recording, symbol table construction, section address computation, and version/build load commands; the class holds a large amount of mutable cross-phase state, so ordering of `reset`, layout binding, relocation recording, and `writeObject` is critical.

## `sources/llvm-project/llvm/include/llvm/MC/MCObjectFileInfo.h`
- Purpose and key symbols: per-target registry of canonical sections and object-format capabilities. It stores pointers for text/data/BSS, DWARF/Fission, TLS, compact unwind, SFrame, pseudo probes, Mach-O/COFF/ELF/XCOFF/GOFF/Wasm/SPIR-V/DXContainer-specific sections, plus object-format init routines.
- Integration, risks, study notes: almost every assembler/object emission path queries this class for “where should this go?”. The main risk is sheer surface area: section selection is format- and target-dependent, and many sections are lazily or optionally populated, so callers must tolerate null where a format lacks that concept.

## `sources/llvm-project/llvm/include/llvm/MC/MCObjectStreamer.h`
- Purpose and key symbols: object-file-oriented `MCStreamer` implementation. It owns `MCAssembler`, fragment allocation/storage, pending conditional assignments, emits instructions/data/fixups/labels/CFI/CodeView/DWARF/addrsig, and requires the integrated assembler.
- Integration, risks, study notes: central glue between parsed/emitted MC directives and the backend object writer. The fragment APIs (`ensureHeadroom`, `appendContents`, `addFixup`, special fragments) imply strict append/fixup ordering; incorrect fragment management can misassociate fixups or break relaxation-sensitive instructions.

## `sources/llvm-project/llvm/include/llvm/MC/MCObjectWriter.h`
- Purpose and key symbols: format-independent object writer base plus `MCObjectTargetWriter`. Tracks assembler attachment, file-name metadata, compiler version, addrsig symbols, subsection-via-symbols, call-graph profile entries, and exposes hooks for post-layout binding, relocation recording, symbol-difference resolution, and final `writeObject`.
- Integration, risks, study notes: this is the abstraction layer implemented by Mach-O/SPIR-V/etc. writers and consumed by `MCObjectStreamer`/`MCAssembler`. Many behaviors are conservative by design (`isSymbolRefDifferenceFullyResolved*`), so backends can legally say “not resolved” more often than necessary.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/AsmCond.h`
- Purpose and key symbols: minimal state record for conditional assembly; `ConditionalAssemblyType` plus flags `CondMet` and `Ignore`.
- Integration, risks, study notes: parser-side bookkeeping for `.if`/`.elseif`/`.else`/`.endif`. The struct is intentionally dumb; correctness lives in parser logic that updates these flags consistently.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/AsmLexer.h`
- Purpose and key symbols: lexer for assembly syntax with token buffering (`CurTok`), source cursor state, error state, and many syntax-mode toggles for MASM/Motorola/HLASM behaviors. Supports peeking, `LexUntilEndOfStatement`, comment callbacks via `AsmCommentConsumer`, and `setBuffer`.
- Integration, risks, study notes: feeds `MCAsmParser` and target/object parser extensions. The mode flags materially change tokenization rules, so parser behavior depends on configuring the lexer before consuming tokens; `setBuffer` requires NUL-terminated input, which is an important contract for embedders.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParser.h`
- Purpose and key symbols: abstract assembler parser interface. Owns `MCContext`, `MCStreamer`, `SourceMgr`, `MCAsmInfo`, `AsmLexer`, pending-error queue, parser flags, target parser hookup, rich token/expression parsing APIs, inline-asm/sema hooks, directive registration, and factory functions for GAS-like and MASM-like parsers.
- Integration, risks, study notes: this is the target-independent control plane; target/object extensions plug into it, and concrete parsers implement the syntax details. Pending errors and `addErrorSuffix` mean diagnostics may be staged and rewritten, so debug traces should account for delayed emission.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParserExtension.h`
- Purpose and key symbols: extension/proxy layer for object-format and target parser add-ons. Provides `Initialize`, parser proxy helpers, static directive-dispatch template, utility hooks like `parseDirectiveCGProfile`, and factories such as `createDarwinAsmParser`, `createELFAsmParser`, and `createLFIAsmParser`.
- Integration, risks, study notes: extensions register extra directives against the shared `MCAsmParser` rather than replacing it. The wrapper is thin by design, so bugs usually come from extension/parser coordination rather than local state here.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParserUtils.h`
- Purpose and key symbols: declares `MCParserUtils::parseAssignmentExpression`, a helper for parsing symbol assignment expressions and returning both `MCSymbol*` and `MCExpr*`.
- Integration, risks, study notes: very small but important shared utility for assignment-like directives/statements. The visible contract distinguishes redefinition allowance, which is likely central to assembler compatibility rules.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCParsedAsmOperand.h`
- Purpose and key symbols: abstract parsed-operand interface between target parsers and instruction matchers. Carries MS inline-asm metadata (`MCOperandNum`, `Constraint`) and requires subclasses to report token/imm/reg/mem kind, register value, locations, and debug printing.
- Integration, risks, study notes: target parsers own concrete subclasses; matchers and diagnostics consume only this interface. MS inline-asm-specific helpers (`needAddressOf`, `isOffsetOfLocal`) show that parsed operands may encode semantic lowering hints, not just syntax.

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCTargetAsmParser.h`
- Purpose and key symbols: target-specific parser/matcher base. It tracks available features and `MCSubtargetInfo`, defines operand-rewrite machinery (`AsmRewrite`, `IntelExpr`), parse tri-state (`ParseStatus`), diagnostics ranking (`DiagnosticPredicate`, `NearMissInfo`), and pure virtual hooks for register parsing, instruction parsing, directive parsing, and match/emission.
- Integration, risks, study notes: this is the main target hook surface above the generic parser. The presence of near-miss machinery and custom operand validation shows that tablegen matching is not enough on its own; targets often need extra predicates, rewrite support, and delayed instruction flushing.

## `sources/llvm-project/llvm/include/llvm/MC/MCPseudoProbe.h`
- Purpose and key symbols: full pseudo-probe encode/decode framework for AutoFDO. Defines probe descriptors (`MCPseudoProbe`, `MCDecodedPseudoProbe`, `MCPseudoProbeFuncDesc`), inline-context trees, per-section/probe tables, address-to-probe maps, and `MCPseudoProbeDecoder` for rebuilding probe and inline-context data from emitted sections.
- Integration, risks, study notes: spans both emission (`MCObjectStreamer`) and analysis/disassembly use cases. The code relies heavily on pointer-stable tree storage, GUID-based function identity, and address-delta encoding; study the tree shapes (`MCPseudoProbeInlineTree` vs `MCDecodedPseudoProbeInlineTree`) and the comments on encoding format first.

## `sources/llvm-project/llvm/include/llvm/MC/MCRegister.h`
- Purpose and key symbols: compact wrapper for physical register IDs, with explicit numeric ranges for physical regs, stack slots, and virtual regs, plus `DenseMapInfo`/hash support. `MCPhysReg` is a 16-bit alias for physical register tables.
- Integration, risks, study notes: this is the foundational scalar register type used across MC. `MCRegister::from` only accepts `NoRegister` or physical-register values, so generic “all register namespaces” values are not interchangeable with this API despite the comments describing the broader numbering space.

## `sources/llvm-project/llvm/include/llvm/MC/MCRegisterInfo.h`
- Purpose and key symbols: table-driven register-file metadata access. It stores register descriptors/classes, subreg indices, regunit tables, DWARF/SEH/CodeView mappings, encodings, alias cache, and exposes iterators/ranges over subregs, superregs, regunits, regunit roots, and aliases.
- Integration, risks, study notes: this is the main physical-register query service used by printers, analyzers, schedulers, and rewriters. Many relations are encoded as differential lists and raw tables initialized by generated code, so understanding iterator decoding (`DiffListIterator`, `MCRegUnitIterator`) is key when debugging alias/subregister behavior.

## `sources/llvm-project/llvm/include/llvm/MC/MCSFrame.h`
- Purpose and key symbols: declares `MCSFrameEmitter`, which emits SFrame unwind data from CFI-derived frame info and provides `encodeFuncOffset`.
- Integration, risks, study notes: sits alongside DWARF-frame machinery but targets a different unwind encoding format. The file is intentionally narrow; details live in implementation and in the `MCObjectStreamer` paths that trigger SFrame emission.

## `sources/llvm-project/llvm/include/llvm/MC/MCSPIRVObjectWriter.h`
- Purpose and key symbols: SPIR-V object-writer backend. `MCSPIRVObjectTargetWriter` identifies the object format; `SPIRVObjectWriter` owns a little-endian writer, version/bound metadata, and emits the SPIR-V header/object stream. Factory: `createSPIRVObjectWriter`.
- Integration, risks, study notes: SPIR-V is much simpler here than Mach-O: no relocation/state-heavy API is exposed in this header. Version fields (`Major`, `Minor`, `Bound`) are the main visible configuration surface.

## `sources/llvm-project/llvm/include/llvm/MC/MCSPIRVStreamer.h`
- Purpose and key symbols: SPIR-V-specific `MCObjectStreamer` subclass that mostly disables unsupported generic object-streamer features via stub overrides like `emitSymbolAttribute` and `emitCommonSymbol`.
- Integration, risks, study notes: this is a deliberately restricted streamer adapting the generic object pipeline to SPIR-V’s needs. The explicit no-op overrides are a cue that generic assembler/object features should not be assumed available for this format.

## `sources/llvm-project/llvm/include/llvm/MC/MCSchedule.h`
- Purpose and key symbols: modern scheduling/resource model. Defines processor resources (`MCProcResourceDesc`), write/read latency/resource entries, scheduling-class descriptors (`MCSchedClassDesc`), optional register-file cost modeling, and `MCSchedModel` with issue width, buffering, latency heuristics, resource tables, variant sched-class handling, and itinerary fallback.
- Integration, risks, study notes: consumed by schedulers and analysis tools for latency/throughput/resource reasoning, and can fall back to itinerary data when no full model exists. The comments are unusually important here: they explain the abstract “issue point” model and buffered vs unbuffered resources, which is necessary context before reading any target’s generated scheduling tables.
