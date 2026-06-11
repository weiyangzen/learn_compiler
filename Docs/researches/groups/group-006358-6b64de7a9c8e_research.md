## `sources/llvm-project/llvm/lib/MC/MCObjectFileInfo.cpp`
Purpose: centralizes per-object-format section layout for LLVM MC. `MCObjectFileInfo::initMCObjectFileInfo` dispatches on `MCContext::ObjectFileType` and populates canonical section pointers, unwind/debug encodings, and format-specific metadata sections used later by streamers, assemblers, and writers.

Important symbols/configuration:
- `useCompactUnwind(const Triple&)` encodes Darwin-only compact unwind policy, with arch/OS gating for `aarch64`, watch ABI, simulators, macOS >= 10.6, and XROS.
- Format initializers `initMachOMCObjectFileInfo`, `initELFMCObjectFileInfo`, `initGOFFMCObjectFileInfo`, `initCOFFMCObjectFileInfo`, `initSPIRVMCObjectFileInfo`, `initWasmMCObjectFileInfo`, `initXCOFFMCObjectFileInfo`, `initDXContainerObjectFileInfo` assign `TextSection`, `DataSection`, debug sections, unwind sections, TLS sections, and assorted special-purpose sections.
- `FDECFIEncoding` is object/arch dependent. ELF logic is especially ABI-sensitive: MIPS PIC special case, large code model handling for `ppc64/aarch64/x86_64`, `bpf` absolute sdata8, `hexagon` PC-relative vs absolute, `xtensa` sdata4.
- ELF also sets `SFrameABIArch`, `.eh_frame` type/flags, `.sframe`, `.llvm.callgraph`, `.stack_sizes`, `.llvm_stats`, pseudo probe sections, and many DWARF5 / DWO / DWP sections.
- Mach-O logic sets `SupportsCompactUnwindWithoutEHFrame`, `OmitDwarfIfHaveCompactUnwind`, `CompactUnwindDwarfEHFrameOnly`, and maps PPC “coal” sections differently from other arches.
- Helper accessors `getDwarfComdatSection`, `getCallGraphSection`, `getStackSizesSection`, `getBBAddrMapSection`, `getKCFITrapSection`, `getPseudoProbeSection`, `getPseudoProbeDescSection`, `getPCSection` synthesize per-function/per-group sections, mostly with ELF `SHF_LINK_ORDER` or COFF associative COMDAT behavior.

Dependencies/integration:
- Heavy dependence on `MCContext` section factories such as `getELFSection`, `getMachOSection`, `getCOFFSection`, etc.; this file does not emit content, it defines where later components emit.
- Consumes target facts from `Triple`, `MCAsmInfo`, `MCContext` unwind/debug options, and binary-format constants from `ELF.h`, `COFF.h`, `GOFF.h`, `Wasm.h`, `SFrame.h`.
- Integration role is cross-cutting: every later MC emission path relies on these cached section objects and policy bits being correct.

Risks:
- Many ABI quirks are encoded as hardcoded conditionals; adding a new arch/OS/object format requires touching multiple branches and defaulting incorrectly can silently misplace debug/unwind data.
- Several comments flag known compromises: ELF LSDA is emitted read-only despite relocatable pointers; GOFF initializer is called twice and works around reused context state.
- COMDAT/group naming for pseudo probe descriptors intentionally encodes function hash to avoid ODR collisions; any naming mismatch would affect linker deduplication behavior.

Study notes:
- Read this as the MC layer’s “section ABI table”.
- The most important conceptual split is between “default section pointers” set at init time and “derived associated sections” created later from a specific text section via link-order/COMDAT helpers.
- ELF and Mach-O contain most policy complexity; SPIR-V and DXContainer are intentionally minimal.

## `sources/llvm-project/llvm/lib/MC/MCObjectStreamer.cpp`
Purpose: object-file-producing `MCStreamer` implementation. It owns `MCAssembler`, manages fragment allocation/lifetime, converts directives/instructions into `MCFragment`s, records fixups/relaxation state, and triggers final emission of DWARF, pseudo probes, and object writer output.

Important symbols/configuration:
- Constructor builds `MCAssembler` from backend/object-writer/emitter, enables auto padding from backend, and propagates `MCRelaxAll`.
- Fragment storage is performance-oriented: `FragBlockSize`, `NewFragHeadroom`, `allocFragSpace`, `newFragment`, `ensureHeadroom`, `addSpecialFragment` maintain bump-like storage and preserve `FragSpace` connectivity invariants.
- `appendContents`, `addFixup`, `emitValueImpl`, `emitBytes`, alignment/fill/nop emitters are the basic raw-data paths.
- `absoluteSymbolDiff` is a key optimization: if two symbols are in the same non-relaxable fragment fixed area, symbol subtraction is materialized immediately instead of building `MCExpr` trees or relocations.
- Instruction emission splits into `emitInstToData` vs `emitInstToFragment`. Relaxation and linker-relaxable fixups drive fragment kind changes, new-fragment boundaries, and section linker-relaxable markers.
- `changeSection` manages subsection-specific fragment lists and begin symbols; the code carefully preserves fragment/allocator invariants while switching.
- Debug/unwind emission hooks include `emitCFI*`, `emitFrames`, DWARF line ops, `emitSFrameCalculateFuncOffset`, and CodeView directive handlers.
- `finishImpl` finalizes path remapping, optional assembly-generated DWARF, line tables, pseudo probes, and then calls `MCAssembler::Finish()`.

Dependencies/integration:
- Sits between parser/MCStreamer front-end calls and `MCAssembler`/`MCObjectWriter` back-end materialization.
- Depends on `MCAsmBackend` for relaxation policy, compact unwind encoding generation, and relocation kind lookup.
- Uses `MCDwarf*`, `MCSFrameEmitter`, `MCCodeView`, and `MCPseudoProbeTable` to serialize debug/profiling metadata into sections selected earlier by `MCObjectFileInfo`.

Risks:
- Fragment-boundary correctness is subtle. Multiple methods rely on invariant preservation between `CurFrag`, `FragSpace`, and subsection tail lists; bugs here likely manifest as corrupt layouts or use-after-placement issues.
- `absoluteSymbolDiff` deliberately bails on variable symbols, linker-relaxable fragments, and variable tails; incorrect widening of that optimization would produce wrong constants after relaxation.
- `emitInstToData` forbids appending data after linker-relaxable instructions by forcing a new fragment; missing this boundary would break label-difference resolution.
- Section switching with nonzero subsections mutates per-section fragment lists and begin-symbol placement; this is sensitive to reentrancy and ordering.

Study notes:
- Treat `MCFragment` as the unit of deferred layout/relocation state.
- The class has two core jobs: fast-path immediate bytes when safe, and otherwise preserve enough structured state for assembler relaxation/layout.
- For learning, follow one path end-to-end: parser directive/instruction -> streamer method -> fragment mutation -> assembler finish.

## `sources/llvm-project/llvm/lib/MC/MCObjectWriter.cpp`
Purpose: base implementation for object writers and target writers. It holds common per-output-file bookkeeping and defines default symbol-difference resolution behavior used during relocation/layout decisions.

Important symbols/configuration:
- `MCObjectWriter::reset` clears `FileNames`, addrsig symbol tracking, `EmitAddrsigSection`, `SubsectionsViaSymbols`, and `CGProfile`.
- `recordRelocation(...)` is a no-op default hook; target writers are expected to override as needed.
- `isSymbolRefDifferenceFullyResolved` and `isSymbolRefDifferenceFullyResolvedImpl` implement the default policy that `A - B` is absolute when both symbols are in the same section. The comment explicitly scopes this to ELF and COFF.
- `addFileName` stores the filename plus current assembler symbol count, so file entries are correlated with assembly progress.
- `MCObjectTargetWriter::reportError` forwards diagnostics through `MCContext`.

Dependencies/integration:
- Tied directly to `MCAssembler` via `Asm`; most state derives from current assembly session.
- Used by concrete object writers to decide whether relocations are needed and to accumulate per-file metadata such as `.file` entries and addrsig info.

Risks:
- The default same-section symbol-difference rule is intentionally simplistic; targets with stricter semantics must override or risk silently misclassifying relocatable expressions as absolute.
- Because `recordRelocation` is empty here, a concrete writer that forgets to override relocation handling will compile but emit incomplete relocation behavior.

Study notes:
- This file is small but policy-critical: it defines the baseline “can I fold this expression now?” rule for object emission.
- The fields reset here match feature hooks exposed by `MCObjectStreamer` (`emitFileDirective`, `emitAddrsig`, profile data).

## `sources/llvm-project/llvm/lib/MC/MCParser/AsmLexer.cpp`
Purpose: target-configurable lexer for assembly source. It tokenizes identifiers, integers, floats, strings, comments, separators, and target-specific lexical variants for MASM, Motorola syntax, and HLASM.

Important symbols/configuration:
- `AsmToken` exposes location helpers (`getLoc`, `getEndLoc`, `getLocRange`) and `dump` for debugging.
- `AsmLexer` constructor derives policy from `MCAsmInfo`: `AllowAtInIdentifier`, `LexMotorolaIntegers`, plus many later branches on `MAI` methods (`shouldAllowAdditionalComments`, `isHLASM`, `doesAllowDollarAtStartOfIdentifier`, etc.).
- `setBuffer` requires a null-terminated buffer and optionally sets a starting pointer and EOF statement behavior.
- Error handling is centralized in `ReturnError`, which also returns an `AsmToken::Error`.
- Numeric lexing is the densest logic:
  - `LexFloatLiteral` and `LexHexFloatLiteral` parse decimal and hex floats.
  - `LexDigit` handles MASM radix suffixes, MASM default-radix mode, Motorola `$` hex and `%` binary, HLASM decimal behavior, standard `0b`, `0x`, octal/hex ambiguity, ignored integer suffixes, and promotion to `BigNum` when outside signed 64-bit.
  - Helpers `SkipIgnoredIntegerSuffix`, `doHexLookAhead`, `findLastDigit`, `intToken`, `radixName` support this state machine.
- `LexIdentifier`, `LexSlash`, `LexLineComment`, `LexSingleQuote`, `LexQuote`, `LexUntilEndOfStatement`, `LexUntilEndOfLine` cover syntax variants and comment-consumer callbacks.
- `peekTokens` snapshots lexer state with `SaveAndRestore`, allowing lookahead for `#` hash-directive disambiguation in `LexToken`.
- `LexToken` is the master dispatcher; it manages start-of-line/start-of-statement state, multi-character operators, whitespace skipping, comment/separator handling, EOF behavior, and per-character dispatch.

Dependencies/integration:
- Driven almost entirely by `MCAsmInfo`; the same lexer binary adapts to multiple assembler syntaxes through target flags.
- Emits `SMLoc`/`SMRange` anchored tokens used by parser and diagnostics.
- Comment callbacks and hash-directive detection suggest integration with higher-level parsers/preprocessor-like handling rather than pure token streaming.

Risks:
- Lexer correctness is highly stateful: `IsAtStartOfLine`, `IsAtStartOfStatement`, `SkipSpace`, `IsPeeking`, and `CurPtr` all affect classification. Small regressions can change comment vs directive vs identifier parsing.
- Numeric parsing has many dialect-specific ambiguities, especially MASM suffixes/default radix and `0b` vs backward-label syntax. The code explicitly preserves older parser compatibility in a few places.
- Null-terminated buffer requirement is strict; callers violating it risk out-of-bounds reads because many loops dereference `*CurPtr` directly.

Study notes:
- Read `LexToken` first for control flow, then `LexDigit` for the most target-specific complexity.
- The lexer is not “generic assembly”; it is a policy engine parameterized by `MCAsmInfo`.
- `peekTokens` plus `SaveAndRestore` is the main mechanism for context-sensitive tokenization without permanently consuming input.
