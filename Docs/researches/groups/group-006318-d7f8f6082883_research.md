## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFLinker.cpp`
- Core of the classic DWARF linker: selects which DIEs survive, resolves cross-DIE/CU references, clones kept DIEs, rewrites line/range/location data, emits accelerator inputs, patches frame info, and orchestrates per-object linking.
- Important symbols: `resolveDIEReference`, `analyzeContextInfo`, `lookForDIEsToKeep`, `shouldKeep*DIE`, `DIECloner::{cloneAttribute, cloneDIE, cloneExpression}`, `generateUnitRanges`, `generateUnitLocations`, `generateLineTableForUnit`, `patchFrameInfoForObject`, `link`, `cloneModuleUnit`.
- Configuration pivots heavily on `Options`: `Update` switches from relinking to mostly copying/preserving tables, `NoODR` disables canonical DeclContext-based uniquing, `Threads` enables split analyze/clone pipelines, `AccelTables` controls emitted name/type indices, `ParseableSwiftInterfaces` enables Swift imported-module tracking, and `Statistics` prints debug_info size deltas.
- Key dependencies are `CompileUnit`, `DeclContextTree`, `DwarfStreamer`, DWARF parsing classes (`DWARFContext`, `DWARFDie`, `DWARFExpression`, line/macro/range APIs), and relocation/address mapping via `AddressesMap`.
- Integration role: this is the classic implementation’s control plane and transformation engine; other files mainly provide state containers (`CompileUnit`), ODR context construction, or emission services consumed here.
- Risks: many mode-specific branches (`Update` vs normal, DWARF v4/v5, module vs non-module) make offset/patch correctness fragile; forward references rely on deferred fixups; `DW_AT_LLVM_stmt_sequence` rewriting is subtle; unsupported forms/opcodes are silently dropped with warnings; concurrency correctness depends on the `ModulesEndOffset` snapshot and ordered analyze/clone handoff.
- Study notes: the code avoids recursion with explicit worklists; ODR pruning is driven by `DeclContext` identity plus canonical DIE offsets; address-index forms (`addrx`, `constx`, `rnglistx`, `loclistx`) are often rewritten into relocated concrete forms because the classic linker does not preserve a general input `.debug_addr` model outside specific DWARF5 output paths.

## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFLinkerCompileUnit.cpp`
- Implements classic `CompileUnit` bookkeeping: cached CU metadata, keep-state mass marking, range/label tracking, deferred reference fixups, and accumulator storage for accelerator and patchable attributes.
- Important symbols: `CompileUnit::DIEInfo::dump`, `getLanguage`, `getSysRoot`, `markEverythingAsKept`, `computeNextUnitOffset`, `noteForwardReference`, `fixupForwardReferences`, `addFunctionRange`, `noteRangeAttribute`, `noteLocationAttribute`, `noteStmtSeqListAttribute`.
- `markEverythingAsKept` is the update-mode fallback: it keeps all non-pruned DIEs and heuristically marks variable/constant DIEs as live by scanning `DW_AT_location` expressions for address-like ops.
- Integration role: this file backs the per-CU mutable state that `DWARFLinker.cpp` populates during analysis and consumes during cloning/emission.
- Risks: `InDebugMap` inference is intentionally approximate, forward-reference patching assumes canonical offsets or cloned DIE offsets are available by final emission, and low/high PC tracking is derived incrementally from added function ranges.

## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFLinkerDeclContext.cpp`
- Builds and deduplicates classic ODR `DeclContext` nodes used to decide canonical DIE ownership across compile units and imported modules.
- Important symbols: `makeSimpleTemplateNameWithParams`, `DeclContext::setLastSeenDIE`, `DeclContextTree::getChildDeclContext`, `DeclContextTree::getResolvedPath`.
- Uniquing keys combine parent qualified-name hash, tag, name-or-linkage name, and in some cases file/line/byte-size; typedefs add referenced-type-chain data to avoid collapsing same-named typedefs that target different underlying types.
- Integration role: `analyzeContextInfo` in `DWARFLinker.cpp` calls `getChildDeclContext` to populate each DIE’s `Ctxt`, which later drives ODR pruning and canonical reference rewrites.
- Risks: comments explicitly note incomplete modeling of overloaded functions and several dsymutil-compatibility compromises; artificial entities are excluded from uniquing; ambiguous repeated non-namespace contexts inside one CU invalidate uniquing by nulling `Ctxt`.
- Study notes: template reconstruction exists specifically for `-gsimple-template-names`; anonymous namespaces are given a compatibility placeholder name; file-path resolution is cached because line-table path canonicalization is expensive.

## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFStreamer.cpp`
- MC/AsmPrinter-backed emission layer for the classic linker; turns already-cloned DIEs and patch data into actual DWARF sections in assembly or object output form.
- Important symbols: `createStreamer`, `init`, `emitCompileUnitHeader`, `emitDIE`, `emitStrings`, `emitStringOffsets`, `emitLineTableForUnit`, `emitDwarfDebugRangeListFragment`, `emitDwarfDebugLocListFragment`, `emitDwarfDebugAddrs*`, `emitPub*ForUnit`, `emitDebugNames`, `emitMacroTables`, `emitCIE`, `emitFDE`.
- Build/runtime configuration comes from target `Triple` and `OutputFileType`; `init` wires up target-specific `MC*` objects, `AsmPrinter`, and section handles, then maintains explicit section-size counters used by later patching.
- Integration role: `DWARFLinker.cpp` delegates all physical section emission here after analysis/cloning has decided contents and offsets.
- Risks: section-size counters must stay perfectly synchronized with emitted bytes; some features are partial or unsupported (`opcode_operands_table`, `DW_MACRO_*_import`, `strx` macro forms converted to `strp`, type-unit `.debug_names` unsupported); line-table emission is largely hand-rolled for dsymutil compatibility.
- Study notes: DWARF v5 range/location lists use base-address plus offset-pair encodings with `DebugDieValuePool`; line-table prologue emission handles both v2-v4 and v5 formats, including directory/file tables and optional checksum/inline-source payloads.

## `sources/llvm-project/llvm/lib/DWARFLinker/DWARFLinkerBase.cpp`
- Small shared utility that maps textual debug section names to `DebugSectionKind`.
- Important symbol: `parseDebugTableName`.
- It strips leading `.`/`_` prefixes before matching, so both Mach-O and ELF-style spellings can normalize to the same enum.
- Integration role: common helper for DWARF linker code that needs section-kind classification without duplicating a string map.
- Risk is low but behavior is intentionally whitelist-only: unknown or future section names return `std::nullopt`.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/AcceleratorRecordsSaver.cpp`
- Parallel-linker helper that records accelerator-table entries after a DIE has been cloned, for both normal compile units and artificial type units.
- Important symbols: local `hashFullyQualifiedName`, `save`, `saveObjC`, `getDefiningParentOutOffset`, `saveNameRecord`, `saveNamespaceRecord`, `saveObjCNameRecord`, `saveTypeRecord`.
- Logic mirrors classic behavior: names/types/namespaces/ObjC selectors are derived from `AttributesInfo` plus recursive reference chasing through `DW_AT_specification` / `DW_AT_abstract_origin`; type records compute a fully qualified-name hash.
- Integration role: bridges cloned parallel-linker DIEs into later accelerator-table emission by storing normalized records on `OutUnit`.
- Risks: parent offset derivation only uses the immediate non-declaration parent and intentionally does not search higher surviving ancestors; artificial type-unit parent handling is still TODO and uses placeholder offsets (`0xbaddef`); records depend on prior attribute extraction populating `AttrInfo` correctly.
- Study notes: `finiteLoop` is used when chasing references to guard against malformed cycles, and ObjC selector splitting reuses shared DWARFLinker utilities for selector/class/method variants.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/AcceleratorRecordsSaver.h`
- Declares the parallel accelerator-record collection helper and documents its split handling for output compile units versus artificial type units.
- Important pieces: overloaded constructors taking `CompileUnit*` or `TypeUnit*`, `save`, the protected `save*Record` helpers, and `getDefiningParentOutOffset`.
- `OutUnit` is stored as `CompileUnit::OutputUnitVariantPtr`, so callers can use one interface across both output-unit kinds.
- Integration role: this is the narrow API surface used by the parallel cloning path to accumulate accelerator metadata without directly coupling cloning code to unit-internal storage details.
- Risk/study note: the header’s comment on `getDefiningParentOutOffset` is important because it codifies classic-compatible one-level parent lookup rather than “best surviving ancestor” lookup.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/ArrayList.h`
- Generic append-oriented container for the parallel linker that stores items in fixed-size groups allocated from a `PerThreadBumpPtrAllocator`, minimizing per-element pointer overhead.
- Important symbols: template `ArrayList<T, ItemsGroupSize>`, `add`, `forEach`, `sort`, `size`, internal `ItemsGroup`, and `allocateNewGroup`.
- Concurrency model: `add()` is intended to be callable from multiple threads using atomics on the head/last-group pointers and per-group `ItemsCount`; traversal/sort are normal single-threaded consumers.
- Integration role: useful for parallel phases that gather many small records with low allocation overhead and do not need random erasure.
- Risks: `erase()` only drops list heads and does not reclaim allocator memory; `sort()` materializes a full copy and is not concurrent-safe with writers; correctness relies on allocator lifetime and the atomic append protocol rather than stronger container invariants.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/CMakeLists.txt`
- Build manifest for the parallel DWARF linker library `LLVMDWARFLinkerParallel`.
- Important configuration: source list includes cloning, dependency tracking, emitter, type-unit, and output-section implementations; links against pthreads and LLVM components such as `AsmPrinter`, `DebugInfoDWARF`, `DebugInfoDWARFLowLevel`, `DWARFLinker`, `MC`, `Object`, `Support`, and `TargetParser`.
- Integration role: shows the parallel linker is built as a separate LLVM component layered on common DWARFLinker infrastructure plus MC/Object emission support.
- Study note: `ADDITIONAL_HEADER_DIRS` points at public include layout, and the source roster is a useful map of the main parallel-linker subsystems not shown in this work item.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DIEAttributeCloner.cpp`
- Core attribute-cloning engine for the parallel linker; reads one input DIE’s encoded attributes, applies relocations/transformations, emits cloned attributes via `DIEGenerator`, and registers deferred patches for cross-section or cross-unit references.
- Important symbols: `clone`, `shouldSkipAttribute`, `cloneStringAttr`, `cloneDieRefAttr`, `cloneScalarAttr`, `cloneBlockAttr`, `cloneAddressAttr`, `finalizeAbbreviations`.
- Behavior is mode-sensitive: `UpdateIndexTablesOnly` preserves far more source structure, while normal linking rewrites `rnglistx`/`loclistx` to concrete section offsets, rewrites address forms, patches macro/line/addr/loc/range references, and may drop attributes when outputting to a type unit.
- Dependencies include `CompileUnit`, `TypeUnit`, `DIEGenerator`, section-descriptor/patch machinery, string pools, and DWARF expression handling for cloning location expressions with relocated operands.
- Integration role: this is the parallel counterpart to the classic `DIECloner` attribute logic; higher-level parallel cloning code uses it to build each output DIE and to collect enough metadata for later section assembly/fixups.
- Risks: offset accounting is delicate because later patches depend on `AttrOutOffset` and `PatchesOffsets`; some attributes are intentionally suppressed in type units (`DW_AT_LLVM_stmt_sequence`, blocks, many addresses), creating behavior differences versus plain CUs; placeholder values like `0xBADDEF` require later patch passes to succeed.
- Study notes: `DW_AT_decl_file` is specially deferred for type units, `DW_AT_str_offsets_base` and `DW_AT_addr_base` are emitted as local-header-relative placeholders, and location expressions can inject additional patch sites that must be shifted if the encoded block length grows.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DIEAttributeCloner.h`
- Declares the parallel attribute-cloning API and the compact `AttributesInfo` struct shared with accelerator-record collection.
- Important symbols: `AttributesInfo`, `DIEAttributeCloner` constructors for `CompileUnit` and `TypeUnit`, `clone`, `finalizeAbbreviations`, `getOutOffset`, and internal state such as `FuncAddressAdjustment`, `VarAddressAdjustment`, `HasLocationExpressionAddress`, `PatchesOffsets`, `Use_DW_FORM_strp`.
- Configuration note: `Use_DW_FORM_strp` is forced for DWARF < 5 and also for type-unit cloning under multithreading, explicitly trading indexed-string compactness for deterministic ordering.
- Integration role: defines the per-DIE cloning contract used by the parallel linker: caller provides the output DIE shell and relocation context, and the cloner emits attributes plus later-fixup metadata.
- Risk/study note: `AttrInfo` is documented as non-concurrent state, which matters because the surrounding parallel architecture must give each cloner instance exclusive ownership of one DIE-clone operation.
