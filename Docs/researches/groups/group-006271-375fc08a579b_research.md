## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DebugLocStream.h`

- Purpose: declares an in-memory builder for `.debug_loc` data, storing all location-list bytes in one buffer plus per-list/per-entry metadata so later emission can slice the unified stream back into DWARF lists and entries.
- Important symbols:
  - `DebugLocStream::List`: binds a `DwarfCompileUnit*`, optional emitted `Label`, and starting `EntryOffset`.
  - `DebugLocStream::Entry`: records `[Begin, End)` symbols plus byte/comment offsets into the shared buffers.
  - `DWARFBytes`, `Comments`, `GenerateComments`: backing storage for raw encoded bytes and optional verbose asm comments.
  - `startList/finalizeList`, `startEntry/finalizeEntry`: lifecycle primitives; empty lists/entries are dropped on finalize.
  - `ListBuilder` and `EntryBuilder`: RAII wrappers so callers bracket list/entry construction with stack lifetime.
- Dependencies: `ByteStreamer.h` for `BufferByteStreamer`, LLVM ADT containers (`ArrayRef`, `SmallVector`), and forward-declared `AsmPrinter`, `DbgVariable`, `DwarfCompileUnit`, `MCSymbol`.
- Integration role: this is a staging layer between debug-location construction and final asm emission; clients write bytes through `getStreamer()`, then associate finalized lists with CUs/variables and emitted temp symbols.
- Risks:
  - `getIndex` uses pointer arithmetic over `SmallVector` storage and assumes callers only pass references originating from the current containers.
  - Correctness depends on RAII finalization; abandoning a builder early would otherwise leave offset bookkeeping inconsistent.
  - Header comments explicitly note design debt: temporary symbols and deferred output may be unnecessary.
- Study notes: offsets are delta-decoded by looking at the next list/entry boundary, so list/entry ordering is the format; `TagOffset` exists on `ListBuilder` but its semantics are defined elsewhere.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCFIException.cpp`

- Purpose: implements CFI-based DWARF exception/unwind emission for `AsmPrinter`, especially personality and LSDA directives tied to `.cfi_*` output.
- Important symbols/configuration:
  - `addPersonality`: deduplicates used personality functions in `Personalities`.
  - `beginFunction`: computes `shouldEmitPersonality`, `forceEmitPersonality`, `shouldEmitLSDA`, and `shouldEmitCFI` from landing pads, function attrs, target encodings, and CFI section policy.
  - `beginBasicBlockSection`: emits `.cfi_sections` once, starts a CFI proc, and emits personality/LSDA directives for the current section.
  - `endModule`: emits indirect-reference table entries only when the target personality encoding has `DW_EH_PE_indirect`.
  - `endFunction`: only emits the exception table when personality data is actually needed.
- Dependencies: `DwarfException.h`/`EHStreamer` state, `AsmPrinter`, `MachineFunction`, `MCStreamer`, `TargetLoweringObjectFile`, `TargetOptions`, and DWARF encoding constants.
- Integration role: this is the CFI/EH path used after instruction lowering; it translates per-function EH requirements into assembler directives and deferred module-level personality references.
- Risks:
  - SjLj intentionally bypasses most of this path (`usesCFIForEH()` guard).
  - Personality discovery requires the function personality to strip to a `GlobalValue`; non-`GlobalValue` personalities are ignored here.
  - CFI section emission is sticky via `hasEmittedCFISections`; section policy changes later in the module would not be revisited.
- Study notes: the file is basic-block-section aware, so each section gets its own `emitCFIStartProc`/`emitCFIEndProc`; SFrame and forced `.debug_frame` emission are threaded through `emitCFISections`.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCompileUnit.cpp`

- Purpose: core implementation of compile-unit-level DWARF DIE construction, covering source files, ranges, variable locations, lexical scopes, call-site info, imported entities, split DWARF, and target-specific location encodings.
- Important symbols/configuration:
  - CLI flags: `add-linkage-names-to-declaration-call-origins` and `emit-func-debug-line-table-offsets`.
  - `GetCompileUnitType`: chooses `DW_TAG_skeleton_unit` vs `DW_TAG_compile_unit` based on DWARF version and `UnitKind`.
  - `addLabelAddress`: chooses between direct `DW_FORM_addr`, address-pool forms (`addrx`, `GNU_addr_index`), `DW_FORM_LLVM_addrx_offset`, or expression-based addr+offset.
  - `getOrCreateGlobalVariableDIE` and `addLocationAttribute`: build global variable DIEs and lower constants, TLS, Wasm globals, RWPI indirection, and accelerator-table entries.
  - `updateSubprogramScopeDIE` / `attachRangesOrLowHighPC` / `addScopeRangeList`: decide low/high PC vs range lists, frame-base encoding, and line-sequence references.
  - `applyConcreteDbgVariableAttributes` overloads: lower `Loc::Single`, `Loc::Multi`, `Loc::MMI`, `Loc::EntryValue`, including `DW_AT_LLVM_tag_offset`.
  - `emitImplicitPointerLocation`: lowers `DW_OP_LLVM_implicit_pointer` to artificial `DW_TAG_dwarf_procedure` DIEs plus `DW_OP_implicit_pointer` or GNU analogs.
  - `sortLocalVars`: stable topological ordering so variables referenced by array/count helper expressions are emitted before dependents.
  - `constructCallSiteEntryDIE` / `constructCallSiteParmEntryDIEs`: emit DWARF5 or GNU-call-site DIEs for direct and indirect calls.
- Dependencies: `DwarfUnit`, `DwarfDebug`, `DwarfExpression`, `AddressPool`, `AsmPrinter`, `MachineFunction`/`MachineInstr`, frame-lowering and register-info hooks, `MCStreamer`/`MCSymbol`, `MCSymbolWasm`, IR debug metadata, and target object-file lowering.
- Integration role: this is the main bridge from LLVM debug metadata plus machine-level location/range facts into the CU-specific DIE tree and associated range/location/address tables consumed later by the DWARF streamer.
- Risks:
  - Several target-specific paths are acknowledged as fragile or incomplete: Wasm TLS/global-index assumptions, split-DWARF TLS limitations, and emulated TLS TODOs.
  - Some encodings assume 4- or 8-byte pointers only; unsupported sizes assert.
  - Variadic location-expression lowering rejects integer/FP payloads wider than 64 bits and can silently skip emission on unsupported shapes.
  - `sortLocalVars` asserts on dependency cycles in variable helper expressions.
  - Range emission for basic-block sections explicitly assumes block order is frozen.
- Study notes:
  - `includeMinimalInlineScopes()` means line-tables-only or split-dwarf non-skeleton units suppress richer scope/detail emission.
  - GNU analog helpers (`getDwarf5OrGNU*`) are used when emitting DWARF4-style data for non-LLDB consumers.
  - `createBaseTypeDIEs()` inserts referenced base types at the front of the CU to keep fixed-size ULEB references usable inside location expressions.
  - `getOrCreateContextDIE()` has special handling for local scopes and lexical blocks; it may fall back to a nearest available parent DIE rather than constructing a fresh block.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCompileUnit.h`

- Purpose: declares `DwarfCompileUnit`, the concrete `DwarfUnit` subclass that owns compile-unit-specific DWARF state and the public API used by `DwarfDebug`/`AsmPrinter` to build CU DIEs.
- Important symbols/configuration:
  - State caches: `GlobalNames`, `GlobalTypes`, `CURanges`, `DeferredLocalDecls`, `LexicalBlockDIEs`, `AbstractLocalScopeDIEs`, `InlinedLocalScopeDIEs`, `AbstractEntities`.
  - Split-DWARF state: `Skeleton`, `DWOId`, and helper selectors `getAbstractScopeDIEs()`, `getAbstractEntities()`, `getFinalizedAbstractSubprograms()` that switch between per-CU and shared storage.
  - Implicit-pointer support cache: `ImplicitPointerDIEs`, keyed by `(DIType*, int64_t)` for artificial DIE reuse.
  - Public construction/emission API: source IDs, ranges, subprogram scopes, variable/label DIEs, call-site DIEs, imported entities, headers, addr-base, and global pubname/pubtype tracking.
  - Private lowering helpers: overload set `applyConcreteDbgVariableAttributes`, `emitImplicitPointerLocation`, `addWasmRelocBaseGlobal`, `addLocationWithExpr`.
- Dependencies: `DwarfDebug`, `DwarfUnit`, DWARF enums, lexical-scope and debug-entity machinery, LLVM ADTs, `MachineLocation`, and IR debug metadata classes.
- Integration role: this header defines the contract the rest of the asm-printer DWARF pipeline uses to populate one compile unit, including both high-level DIE creation and low-level location/range/address attachment.
- Risks:
  - The class is heavily stateful; correctness depends on consistent ordering of construction/finalization across multiple caches and scope maps.
  - Split-DWARF sharing behavior is conditional (`shareAcrossDWOCUs()`), so misuse can create subtle cross-CU ownership/look-up differences.
  - `BaseTypeRef` and implicit-pointer caches rely on later population/finalization, not immediate completeness.
- Study notes: the header cleanly exposes the feature surface that the `.cpp` implements; for reading flow, the most central entry points are `constructSubprogramScopeDIE`, `createAndAddScopeChildren`, `getOrCreateGlobalVariableDIE`, and `finishEntityDefinition`.
