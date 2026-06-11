## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfFile.h`
- Purpose: top-level container for DWARF emission state shared across compile/type units: unit list, abbrev set, string pool, range lists, lexical-scope variable/label maps, and cross-CU DIE caches.
- Important symbols: `RangeSpan`/`RangeSpanList` model `.debug_ranges`/rnglists contributions; `CUs` owns `DwarfCompileUnit`s; `StrPool` centralizes string deduplication; `AbstractLocalScopeDIEs`, `AbstractEntities`, `FinalizedAbstractSubprograms` manage abstract/inlined debug entities; `DITypeNodeToDieMap` enables type DIE sharing across CUs.
- Dependencies/configuration: tightly coupled to `AsmPrinter`, `DwarfCompileUnit`, `DwarfUnit`, `DIE`, `LexicalScope`, metadata nodes, and MC symbols/sections. DWARF v5 support shows up in `StringOffsetsStartSym` and `RnglistsTableBaseSym`.
- Integration role: acts as the AsmPrinter-side session object for DWARF generation, providing APIs to add units, compute DIE sizes/offsets, emit abbrevs/units/strings, and collect scope-local debug entities before unit emission.
- Risks/study notes: many maps use raw pointers as identities, so lifetime assumptions matter; cross-CU DIE sharing is centralized here, so version/split-DWARF policy bugs likely surface through this layer; header only exposes ownership/state layout, not emission policy details.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfStringPool.cpp`
- Purpose: implements DWARF string interning plus emission of `.debug_str` and optional string-offset tables.
- Important symbols: `getEntryImpl` interns strings, assigns byte offsets, optionally creates per-string temp symbols; `getIndexedEntry` assigns stable strx indices; `emitStringOffsetsTableHeader` writes DWARF v5 contribution header; `emit` sorts by offset and emits strings plus indexed offsets.
- Dependencies/configuration: behavior depends on `AsmPrinter::doesDwarfUseRelocationsAcrossSections()`, DWARF offset byte size, DWARF version, and streamer section switching. Uses `DwarfStringPoolEntry` fields `Offset`, `Index`, and `Symbol`.
- Integration role: supports `DwarfUnit::addString` and `DwarfFile::emitStrings`; indexed emission is the backend support for `DW_FORM_strx*` / GNU split-DWARF string indices.
- Risks/study notes: correctness depends on `NumBytes` and `NumIndexedStrings` monotonicity; `UseRelativeOffsets` changes emission semantics materially; assertions enforce symbol-creation policy consistency between pool config and entries.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfStringPool.h`
- Purpose: declares the DWARF string pool abstraction used by AsmPrinter DWARF emission.
- Important symbols: `Pool` is a `StringMap<EntryTy, BumpPtrAllocator &>`; `EntryRef`/`EntryTy` come from `DwarfStringPoolEntry.h`; public API is `getEntry`, `getIndexedEntry`, `emitStringOffsetsTableHeader`, and `emit`.
- Dependencies/configuration: relies on external `AsmPrinter`, `MCSection`, `MCSymbol`, and allocator lifetime supplied by caller. `LLVM_ABI_FOR_TEST` marks several methods as test-visible ABI.
- Integration role: reusable component embedded in `DwarfFile`, separating string dedup/indexing from higher-level DIE construction.
- Risks/study notes: pool state is mutable and order-independent until final emission sort; indexed and non-indexed lookups share storage, so a previously plain entry can later gain an index.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfUnit.cpp`
- Purpose: main implementation of DWARF DIE construction and attribute encoding for compile/type units, including type graphs, subprograms, constants, source locations, blocks/expressions, and unit headers.
- Important symbols: `DIEDwarfExpression` adapts `DwarfExpression` output into `DIELoc`; `DwarfUnit::add*` helpers encode attributes/forms; `getOrCreateTypeDIE`, `createTypeDIE`, `constructTypeDIE` families build metadata-driven DIE trees; `applySubprogramAttributes` and `applySubprogramDefinitionAttributes` encode subprogram declarations/definitions; `emitCommonHeader` / `DwarfTypeUnit::emitHeader` serialize unit headers.
- Dependencies/configuration: heavily driven by `DwarfDebug` policy knobs such as DWARF version, split DWARF, strict DWARF, address pool usage, segmented string offsets, accelerator tables, Apple extensions, and type units. Depends on metadata classes (`DIType`, `DISubprogram`, `DINamespace`, etc.), MC symbols/sections, and target data layout/endianness.
- Integration role: this is the core “metadata -> DIE/value graph” layer that `DwarfCompileUnit`/`DwarfFile` later size and emit. It also mediates cross-CU sharing through `DwarfFile`, line table source IDs, address/string pools, and accelerator table hooks.
- Risks/study notes: version-specific conditionals are pervasive and easy to regress; several encodings are backend-policy-sensitive (`ref4` vs `ref_addr`, `strp` vs `strx*`, addr pool ops, bitfield encodings, DWARF2/3/5 differences). Large APInt values spill into block forms, and metadata operands may produce DIE refs, expressions, or constants depending on dynamic type, so callers must preserve those invariants.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfUnit.h`
- Purpose: declares the abstract base for a DWARF unit plus the concrete `DwarfTypeUnit`.
- Important symbols: core state includes `UniqueID`, `CUNode`, `DIEValueAllocator`, `Asm`, `DD`, `DU`, per-unit DIE maps, and deferred `DIEBlock`/`DIELoc` ownership. Public helpers expose all major attribute-construction APIs; pure virtuals include `addGlobalName`, `addGlobalTypeImpl`, `getOrCreateSourceID`, `emitHeader`, `finishNonUnitTypeDIE`, `isDwoUnit`, and `getCU`.
- Dependencies/configuration: pulls in `DwarfDebug.h`, `AsmPrinter.h`, `DIE.h`, `DebugInfoMetadata.h`, and target-machine config. `addAttribute` filters attributes in strict-DWARF mode using `dwarf::AttributeVersion`.
- Integration role: defines the contract between general DIE-building logic and concrete compile/type-unit specializations. `DwarfTypeUnit` adds type-signature/header details and split-line-table handling.
- Risks/study notes: ownership is manual for some DIE-side allocations (`DIEBlocks`, `DIELocs`); unit subclasses must honor several subtle contracts around source IDs, cross-unit references, and “finished type” handling.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/EHStreamer.cpp`
- Purpose: generic exception-table emitter for DWARF-style LSDA consumers, covering action tables, call-site tables, and type/filter tables across Itanium, SjLj, Wasm, and AIX-adjacent paths.
- Important symbols: `sharedTypeIDs` enables action-table dedup; `computeActionsTable` builds chained `ActionEntry`s and `FirstActions`; `computePadMap` maps EH labels to landing-pad ranges; `computeCallSiteTable` derives `CallSiteEntry`/`CallSiteRange` sequences from machine code and landing-pad metadata; `emitExceptionTable` serializes LSDA headers, call-site tables, actions, and type infos.
- Dependencies/configuration: depends on `MachineFunction` landing-pad metadata, `MCAsmInfo` EH mode, `TargetLoweringObjectFile` encodings, LEB128 support, PIC mode, basic-block sections, and `AsmPrinter` emission helpers.
- Integration role: common backend utility used by target-specific EH handlers (`WasmException`, `WinException` inheritance for some paths) to emit language/ABI-neutral LSDA structure while letting subclasses override pieces like call-site computation or type-info emission.
- Risks/study notes: there are multiple ABI-specific header layouts and offset calculations, including a fallback path when assemblers cannot encode `uleb128(label2-label1)`; off-by-one/size bugs here would corrupt unwind metadata rather than fail loudly. Basic-block-sections support is partial and explicitly blocked on some assembler capability combinations.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/EHStreamer.h`
- Purpose: declares the generic EH streaming framework shared by multiple exception-handling emitters.
- Important symbols: internal structs `PadRange`, `ActionEntry`, `CallSiteEntry`, and `CallSiteRange` define the logical LSDA model; protected APIs include `computeActionsTable`, `computePadMap`, `computeCallSiteTable`, `emitExceptionTable`, and `emitTypeInfos`.
- Dependencies/configuration: extends `AsmPrinterHandler`; depends on `LandingPadInfo`, `MachineInstr`, `MachineModuleInfo`, and `MCSymbol`.
- Integration role: provides a reusable base for target-specific EH emitters to plug into `AsmPrinter` lifecycle and either reuse or override call-site/type-info behavior.
- Risks/study notes: nullability in `CallSiteEntry` is semantically meaningful (`BeginLabel`/`EndLabel` can mean function bounds; `LPad == nullptr` means cleanup-only/no landing pad), so subclass overrides must preserve those conventions.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/ErlangGCPrinter.cpp`
- Purpose: emits Erlang/OTP-specific GC metadata into a custom ELF `.note.gc` section.
- Important symbols: `ErlangGCPrinter::finishAssembly` iterates `GCModuleInfo`, filters by GC strategy name, and emits a compact frametable layout: safepoint count, safepoint PCs, frame size in words, stack arity, live-root count, and live-root stack offsets.
- Dependencies/configuration: depends on `GCMetadata`, `GCMetadataPrinter`, `BuiltinGCs`, `AsmPrinter`, ELF section creation, and module pointer size. Calling convention assumptions are embedded in `RegisteredArgs = 5` for 32-bit and `6` for 64-bit.
- Integration role: backend plugin registered under `"erlang"` so GC-aware codegen can dump runtime-readable metadata during assembly finalization.
- Risks/study notes: emitted format is target-word-size-sensitive and assumes stable Erlang runtime expectations; stack arity logic is ABI-specific and not abstracted; only the first safepoint’s live-set metadata is used for per-function stack invariants.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/OcamlGCPrinter.cpp`
- Purpose: emits OCaml 3.10-compatible frametable and companion module boundary symbols.
- Important symbols: `EmitCamlGlobal` manufactures `caml<Module>__<id>` symbols with mangling/prefix handling; `beginAssembly` emits `code_begin`/`data_begin`; `finishAssembly` emits `code_end`, `data_end`, a zero word, and `frametable` containing descriptor count and per-safepoint descriptors.
- Dependencies/configuration: uses `GCMetadata`, `Mangler`, target data layout pointer size, text/data sections, and hard limits enforced via `report_fatal_error` on 16-bit-sized fields (`NumDescriptors`, `FrameSize`, live root counts, stack offsets).
- Integration role: registered under `"ocaml"`; bridges LLVM GC metadata into the exact layout the OCaml runtime expects.
- Risks/study notes: format is intentionally narrow and aborts on oversized functions; module identifier parsing stops at the first `.` and uppercases the first module letter, so symbol naming behavior is tied to module-ID conventions.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/PseudoProbePrinter.cpp`
- Purpose: emits pseudo-probe records used for profile-guided sampling/inlining correlation.
- Important symbols: `emitPseudoProbe` reconstructs inline ancestry from `DILocation::getInlinedAt()`, canonicalizes coroutine-split names, memoizes GUID computation in `NameGuidMap`, optionally carries FS discriminators for block probes, and calls `MCStreamer::emitPseudoProbe`.
- Dependencies/configuration: depends on debug locations, `FunctionSamples::getCanonicalCoroFnName`, `PseudoProbeDwarfDiscriminator`, `EnableFSDiscriminator`, and streamer support for pseudo probes. Debug-only verification scans `llvm.pseudo_probe_desc` metadata.
- Integration role: AsmPrinter-side lowering path from IR/MIR pseudo-probe annotations into final asm/object pseudo-probe records, including inline stack encoding.
- Risks/study notes: inline stack GUID correctness depends on linkage names and coroutine canonicalization; in `#ifndef NDEBUG`, metadata descriptor mismatches only warn, so release builds skip this safety net.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/PseudoProbePrinter.h`
- Purpose: declares the lightweight pseudo-probe emission helper.
- Important symbols: state is just `Asm`, `NameGuidMap`, and debug-only `DescGuidSet`; public API is `emitPseudoProbe`.
- Dependencies/configuration: only forward-declares `AsmPrinter` and `DILocation`; uses `DenseMap`, and `DenseSet` in debug builds.
- Integration role: isolates pseudo-probe-specific caching and descriptor validation from the larger `AsmPrinter`.
- Risks/study notes: GUID cache keys are `StringRef`s, so referenced names must remain valid for the handler lifetime; header intentionally keeps the API minimal.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WasmException.cpp`
- Purpose: adapts generic EH streaming to WebAssembly EH semantics and emits required ELF symbol size metadata for LSDA data.
- Important symbols: `endFunction` checks whether any landing pad has a Wasm landing-pad index, emits the exception table, then emits an end label and `emitELFSize` for the LSDA symbol; overridden `computeCallSiteTable` treats call-site entries as landing-pad-indexed handlers rather than potentially-throwing call ranges.
- Dependencies/configuration: depends on `MachineFunction::hasWasmLandingPadIndex/getWasmLandingPadIndex`, generic `EHStreamer::emitExceptionTable`, and Wasm EH lowering guarantees from `WasmEHPrepare`.
- Integration role: specialized EH streamer for Wasm, where unwinding is VM-driven and LSDA lookup is keyed by landing pads/catches instead of native call-site PCs.
- Risks/study notes: table ordering must match `WasmEHPrepare`’s assigned indices exactly; single `catch (...)` pads are intentionally skipped, so “no LSDA” can be valid even with EH constructs present.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WasmException.h`
- Purpose: declares the Wasm-specific EH streamer subclass.
- Important symbols: overrides only lifecycle methods plus `computeCallSiteTable`; `endModule` and `beginFunction` are no-ops.
- Dependencies/configuration: inherits everything else from `EHStreamer`.
- Integration role: thin specialization layer that reuses generic LSDA emission while substituting Wasm’s landing-pad indexing model.
- Risks/study notes: because most behavior is inherited, regressions in generic EHStreamer can affect Wasm unless its custom table-shape assumptions are revalidated.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinCFGuard.cpp`
- Purpose: emits Windows Control Flow Guard metadata sections for indirect-call targets, imported indirect-call targets, and longjmp continuation targets.
- Important symbols: `endFunction` accumulates per-function `LongjmpTargets`; `isPossibleIndirectCallTarget` recursively inspects uses of functions/aliases/constants to conservatively detect address escapes; `lookupImpSymbol` finds `__imp_` companions; `endModule` emits `.gfids`, `.giats`, and `.gljmp` COFF symbol-index sections.
- Dependencies/configuration: depends on `MachineFunction` longjmp target tracking, COFF object-file sections from `MCObjectFileInfo`, `AsmPrinter` symbol lookup, DLL import storage class, aliases, and special-case handling for ARM64EC exit thunks / `llvm.arm64ec.symbolmap`.
- Integration role: module-finalization pass in AsmPrinter that packages CFG-relevant metadata for the PE/COFF toolchain and loader/runtime enforcement.
- Risks/study notes: the indirect-target analysis is intentionally conservative and can over-approximate; alias/import handling is subtle, especially where MSVC behavior differs. Section contents are symbol indices, not raw addresses.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinCFGuard.h`
- Purpose: declares the Windows CFG metadata emitter.
- Important symbols: state is `Asm`, collected `LongjmpTargets`, and helper `lookupImpSymbol`; lifecycle hooks are `endModule` and `endFunction`.
- Dependencies/configuration: inherits from `AsmPrinterHandler`; COFF-specific behavior is hidden in the implementation.
- Integration role: separate AsmPrinter handler for CFG metadata so it can collect per-function info and emit once at module end.
- Risks/study notes: header is intentionally small; almost all policy is implementation-side, especially the escape analysis and section emission rules.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinException.cpp`
- Purpose: emits Windows exception/unwind metadata across multiple personalities and ABIs: SEH, C++ EH, CLR EH, funclets, and fallback Itanium-style LSDA where needed.
- Important symbols: lifecycle methods `beginFunction`, `endFunction`, `beginFunclet`, `endFunclet`, `markFunctionEnd`; helpers like `emitCSpecificHandlerTable`, `emitCXXFrameHandler3Table`, `emitExceptHandlerTable`, `emitCLRExceptionTable`, `computeIP2StateTable`, and `emitEHRegistrationOffsetLabel`; local `InvokeStateChangeIterator` reconstructs EH-state transitions from EH labels and calls.
- Dependencies/configuration: driven by target triple (`x86`, AArch64, Thumb), `usesWindowsCFI`, object-file personality/LSDA encodings, `WinEHFuncInfo`, frame-lowering APIs, COFF image-relative relocations, funclet structure, and module flags such as `ehcontguard` / `eh-asynch`.
- Integration role: target-specific `EHStreamer` subclass for Windows that combines unwind directives (`.seh_*`/WinCFI) with language-specific xdata/LSDA generation, plus module-level safeSEH and ehcont metadata emission.
- Risks/study notes: this file carries many ABI contracts and multiple table formats. State numbering, funclet boundaries, and label-relative offsets must align with earlier WinEH preparation passes. There are architecture-specific branches, partial NYI notes (`CLR` filters), and duplication-sensitive logic for nested funclets/clauses.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinException.h`
- Purpose: declares the Windows exception-handling emitter built on `EHStreamer`.
- Important symbols: per-function flags `shouldEmitPersonality`, `shouldEmitLSDA`, `shouldEmitMoves`; target-mode flags `useImageRel32`, `isAArch64`, `isThumb`; funclet state `CurrentFuncletEntry`/`CurrentFuncletTextSection`; module-level `EHContTargets`; numerous private helpers for Windows-specific table construction and offset encoding.
- Dependencies/configuration: depends on `WinEHFuncInfo`, `MachineFunction`, `MCExpr`, `MCSection`, and inherited `EHStreamer` interfaces.
- Integration role: central declaration point for Windows EH behavior spanning both assembly-time unwind directives and xdata/LSDA payload generation.
- Risks/study notes: public surface is mostly lifecycle hooks, but private helper count signals high internal complexity; subclass users must respect funclet sequencing (`beginFunclet`/`endFunclet`) and the distinction between CFI-based and non-CFI Windows EH.
