## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFContext.h`
- Purpose: top-level DWARF facade over a `DWARFObject`, exposing unit discovery, DIE/line/local lookup, section dumping, verification, DWO/DWP handling, and `DIContext` APIs used by symbolization/debug consumers.
- Important symbols/config: `DWARFContextState` abstracts all lazily parsed/thread-sensitive caches; `MaxVersion`, `ParseCUTUIndexManually`, `RecoverableErrorHandler`/`WarningHandler`, `ProcessDebugRelocations`, and the `create(...)` factories control parsing mode, error policy, and object/section-backed construction.
- Dependencies/integration/risk: depends on `DWARFUnitVector`, abbrev/line/frame/macro/aranges/index types, and `object::ObjectFile`; the state indirection is central to thread-safe lazy parsing, but also a study hotspot because many APIs implicitly trigger parsing and lifetime/caching behavior is not visible in this header.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDataExtractor.h`
- Purpose: extends low-level extraction with section-aware relocation resolution, so DWARF consumers read logical values without eagerly rewriting section contents.
- Important symbols/config: stores `const DWARFObject *Obj` and `const DWARFSection *Section`; `getRelocatedValueImpl` optionally returns a section index and applies up to two relocations through `object::resolveRelocation`.
- Dependencies/integration/risk: sits between generic `DWARFDataExtractorBase` and every parser needing relocated addresses; correctness depends on `DWARFObject::find` and relocation metadata, so malformed or missing reloc info can silently fall back to raw bytes.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugAbbrev.h`
- Purpose: models `.debug_abbrev` as offset-keyed sets of abbreviation declarations and supports lazy or full parsing.
- Important symbols/config: `DWARFAbbreviationDeclarationSet` owns one CU/TU abbrev set, tracks `Offset`, `FirstAbbrCode`, and `Decls`; `DWARFDebugAbbrev` caches sets in a `std::map`, keeps `PrevAbbrOffsetPos` for locality, and uses `std::optional<DataExtractor>` to distinguish lazy from fully parsed state.
- Dependencies/integration/risk: every DIE parse depends on abbrev lookup; the lazy map/cache design improves random access but makes parse-state invariants important, especially the `assert(!Data)` requirement before iteration.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugAddr.h`
- Purpose: parses DWARF v5 `.debug_addr` tables and pre-standard split-DWARF address tables into address vectors.
- Important symbols/config: header fields are `Format`, `Offset`, `Length`, `Version`, `AddrSize`, `SegSize`, with extraction split across `extract`, `extractV5`, `extractPreStandard`, and `extractAddresses`; `getAddrEntry` is the main indexed lookup.
- Dependencies/integration/risk: used when `DW_FORM_addrx`/pooled addresses are resolved; version/address-size coupling is strict, and `invalidateLength()` shows parsing may deliberately stop on bad headers to avoid cascading corruption.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugArangeSet.h`
- Purpose: represents one `.debug_aranges` set, i.e. one CU-linked header plus a sequence of address range descriptors.
- Important symbols/config: `Header` carries length/format/CU offset/version/addressing sizes; `Descriptor` stores `[Address, Length)` and computes end addresses; `extract` accepts a warning handler for recoverable parse issues.
- Dependencies/integration/risk: feeds higher-level address-to-CU lookup structures; segmented-address support is represented but subtle, and consumers must treat `CuOffset` as a `.debug_info` reference, not a direct unit pointer.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugAranges.h`
- Purpose: builds and queries a consolidated CU-range index, either from `.debug_aranges` or synthesized from unit DIEs.
- Important symbols/config: `generate`, `findAddress`, `appendRange`, and `construct` are the public/private workflow; internal `Range` and `RangeEndpoint` encode interval merging and lookup state, while `ParsedCUOffsets` deduplicates unit contributions.
- Dependencies/integration/risk: integrated by `DWARFContext::getDebugAranges`; correctness depends on range normalization and endpoint ordering, and malformed high PCs are explicitly collapsed to zero-length ranges.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugFrame.h`
- Purpose: models parsed `.debug_frame` or `.eh_frame` data, plus helpers to convert CFI entries into unwind tables.
- Important symbols/config: `dwarf::FrameEntry` is the common base over `CIE` and `FDE`; `DWARFDebugFrame` stores `Arch`, `IsEH`, `EHFrameAddress`, owns parsed `Entries`, and exposes `parse`, `dump`, and iteration; EH-specific fields include pointer encodings, LSDA, and personality data.
- Dependencies/integration/risk: depends on low-level `DWARFCFIProgram`, `DWARFExpression`, and `DWARFUnwindTable`; ABI/unwind semantics are sensitive to architecture and EH-vs-debug differences, so PC-relative encodings and CIE/FDE linkage are the main study hazards.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugInfoEntry.h`
- Purpose: compact in-memory representation of a DIE sufficient for tree navigation and abbrev-driven attribute decoding.
- Important symbols/config: fields are `Offset`, `ParentIdx`, `SiblingIdx`, and `AbbrevDecl`; `extractFast` is the performance-oriented parser entry; getters expose tag and child/sibling metadata without materializing attributes.
- Dependencies/integration/risk: this is the core node type stored in `DWARFUnit::DieArray`; the compact index-based parent/sibling scheme is memory efficient but makes tree correctness entirely dependent on extraction order and sentinel conventions (`UINT32_MAX` / `0`).

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugLine.h`
- Purpose: full `.debug_line` parser and query engine, including prologue parsing, state-machine execution, row/sequence indexing, and section-wide incremental parsing.
- Important symbols/config: `Prologue`, `Row`, `Sequence`, and `LineTable` are the core data types; `SectionParser` streams multiple tables; `ParsingState` encapsulates the line-state machine; v5-specific directory/file forms, checksums, source text, and `SectionedAddress` awareness are visible here.
- Dependencies/integration/risk: tightly integrated with `DWARFContext`, `DWARFUnit`, `DWARFFormValue`, and relocation-capable extractors; it is one of the densest headers because versioned file indexing, sequence ordering, approximate lookups, and malformed-opcode recovery all coexist.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugLoc.h`
- Purpose: abstracts location-list parsing across legacy `.debug_loc` and DWARF v5 `.debug_loclists`, with helpers to convert entries into absolute location expressions.
- Important symbols/config: `DWARFLocationEntry` normalizes both formats into DWARF5-style fields; `DWARFLocationTable` defines `visitLocationList`, dump helpers, and absolute visitation; concrete implementations are `DWARFDebugLoc` and `DWARFDebugLoclists`; `ResolverError` reports pooled-address resolution failures.
- Dependencies/integration/risk: consumed by `DWARFUnit` when resolving `DW_AT_location`-style attributes; address-base handling and entry-kind interpretation are the main risk points, especially across pre-v5/v5 encodings.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugMacro.h`
- Purpose: parses and dumps both legacy `macinfo` and DWARF v5 `macro` sections, storing lists of macro op records by section offset.
- Important symbols/config: `MacroHeader` captures v5 header flags and offset-size semantics; `Entry` is a compact union-based record for define/undef/import/vendor forms; `parseMacro` and `parseMacinfo` both funnel into `parseImpl`.
- Dependencies/integration/risk: depends on unit ranges, string extraction, and relocation-aware data; the header explicitly supports two on-disk dialects, so header presence, offset widths, and list interpretation are key study points.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugPubTable.h`
- Purpose: represents `.debug_pubnames`, `.debug_pubtypes`, and GNU pub tables as sets of CU-scoped named entries.
- Important symbols/config: `Entry` stores `SecOffset`, `Descriptor`, and `Name`; `Set` stores table header metadata plus its entries; `GnuStyle` toggles GNU-specific descriptor semantics during `extract`.
- Dependencies/integration/risk: mostly a lookup/dump structure, not a core parser dependency; risk is version/style variance because GNU tables carry extra descriptor bits while standard tables do not.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugRangeList.h`
- Purpose: parses legacy `.debug_ranges` lists and can materialize absolute address ranges from CU-relative entries.
- Important symbols/config: `RangeListEntry` models start/end/section index and detects end-of-list or base-address-selection entries; `extract`, `dump`, and `getAbsoluteRanges` are the main operations.
- Dependencies/integration/risk: used by `DWARFUnit` for pre-v5 `DW_AT_ranges`; correctness hinges on address-size-dependent sentinel detection and correct propagation of CU base address.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDebugRnglists.h`
- Purpose: implements DWARF v5 range-list entries and tables on top of generic list-table infrastructure.
- Important symbols/config: `RangeListEntry` extends `DWARFListEntryBase` with `Value0/Value1`, parse/dump logic, and `isSentinel`; `DWARFDebugRnglist` builds absolute ranges; `DWARFDebugRnglistTable` fixes section naming and dump labels.
- Dependencies/integration/risk: paired with `DWARFListTable.h` and `DWARFUnit` pooled-address lookup; the main study point is how v5 entry encodings defer address interpretation to a base address and sometimes to `.debug_addr`.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDie.h`
- Purpose: safe handle combining a `DWARFUnit *` with a `DWARFDebugInfoEntry *`, providing navigation, attribute resolution, name/type/range/location queries, and tree iteration.
- Important symbols/config: high-value APIs include `find`, `findRecursively`, `getAttributeValueAsReferencedDie`, `resolveReferencedType`, `getAddressRanges`, `getLocations`, naming helpers, and child/sibling iterators; it also defines custom reverse iteration over sibling chains.
- Dependencies/integration/risk: this is the main ergonomic layer above raw DIE storage, depending on abbrevs, forms, line tables, range/location tables, and unit cross-references; many methods follow `DW_AT_specification`/`DW_AT_abstract_origin`, so study should distinguish “local only” APIs from recursive ones.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFExpressionPrinter.h`
- Purpose: separates DWARF expression pretty-printing from low-level expression storage to avoid layering higher-level DWARF dependencies into the low-level parser.
- Important symbols/config: `printDwarfExpression`, `printDwarfExpressionCompact`, and `prettyPrintRegisterOp` are the public surface; optional callbacks supply register names without hardwiring target tables.
- Dependencies/integration/risk: integrates low-level `DWARFExpression` with optional `DWARFUnit` context and dump options; the header explicitly signals that compact printing is lossy and not guaranteed to represent every valid expression.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFFormValue.h`
- Purpose: typed container for one decoded DWARF attribute form, with extraction, dumping, classification, and many “get as X” conversions.
- Important symbols/config: stores `Form`, `Format`, a `ValueType` union, and optional `DWARFUnit`/`DWARFContext` capture for later cross-section interpretation; notable APIs are `extractValue`, `skipValue`, `getAsSectionedAddress`, `getAsFile`, and the helper namespace `dwarf::to*` adapters.
- Dependencies/integration/risk: nearly every attribute consumer depends on this class; version/form-class behavior is subtle, and delayed interpretation via remembered unit/context means extraction correctness must preserve enough provenance up front.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFGdbIndex.h`
- Purpose: parses and dumps the `.gdb_index` accelerator structure into typed vectors for CUs, TUs, address ranges, symbol table entries, and constant-pool vectors.
- Important symbols/config: header offsets partition the section; `parseImpl` fills `CuList`, `TuList`, `AddressArea`, `SymbolTable`, `ConstantPoolVectors`, and `ConstantPoolStrings`; `HasContent`/`HasError` provide coarse parse state.
- Dependencies/integration/risk: used as an auxiliary accelerator, not the primary DIE parser; the section is format-specific and index-heavy, so offset arithmetic and string/vector pool interpretation are the main study targets.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFListTable.h`
- Purpose: generic infrastructure for DWARF v5 list-table sections such as range lists and location lists.
- Important symbols/config: `DWARFListEntryBase` carries shared entry metadata; `DWARFListType<T>` extracts sentinel-terminated lists; `DWARFListTableHeader` parses the common table header and offset array; `DWARFListTableBase<T>` manages a header plus offset-to-list map and provides dump/find helpers.
- Dependencies/integration/risk: foundational for `DWARFDebugRnglists` and similar v5 tables; the templates encode shared invariants, so understanding header length, offset-entry tables, and re-extraction in `findList` is important before reading concrete list types.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFLocationExpression.h`
- Purpose: minimal value type for one location-dependent DWARF expression, pairing an optional absolute address range with the expression bytes.
- Important symbols/config: `DWARFLocationExpression` holds `std::optional<DWARFAddressRange> Range` and `SmallVector<uint8_t, 4> Expr`; equality operators and `operator<<` support comparison and diagnostics.
- Dependencies/integration/risk: produced by location-list resolution and consumed by higher-level queries/verifiers; “no range means default entry” is semantically important when reading location APIs.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFObject.h`
- Purpose: abstract low-level access layer for DWARF-bearing objects, decoupling section discovery and relocation lookup from higher-level parsers.
- Important symbols/config: virtual getters expose all relevant DWARF sections, mostly defaulting to empty/dummy values; `forEachInfoSections`/`forEachTypesSections` support multi-section cases; `find(const DWARFSection &, uint64_t)` is the relocation hook every relocated extractor depends on.
- Dependencies/integration/risk: `DWARFContext` is built on this interface; the permissive default implementations make partial implementations possible, but also mean absent sections often look like empty sections rather than hard failures.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFRelocMap.h`
- Purpose: defines the side-table representation for deferred DWARF relocations.
- Important symbols/config: `RelocAddrEntry` stores section index, one or two relocations, symbol values, and a resolver; `RelocAddrMap` is a `DenseMap<uint64_t, RelocAddrEntry>` keyed by section offset.
- Dependencies/integration/risk: consumed by `DWARFObject::find` and `DWARFDataExtractor`; the design avoids copying/patching whole debug sections, but dual-relocation support means some addresses require composed relocation logic.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFSection.h`
- Purpose: tiny shared section descriptors used across DWARF object/parsing APIs.
- Important symbols/config: `DWARFSection` is just `StringRef Data` plus runtime `Address`; `SectionName` adds `IsNameUnique` for source section naming.
- Dependencies/integration/risk: small but pervasive; the use of `StringRef` means lifetime is wholly external, so every parser assumes the backing object/section storage outlives parsing.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFTypePrinter.h`
- Purpose: template-based pretty-printer for DWARF types, largely assuming C++ syntax and operating over a DIE-like abstraction.
- Important symbols/config: core workflow is `appendQualifiedName*`, `appendTemplateParameters`, `appendArrayType`, `appendSubroutineNameAfter`, and qualifier decomposition; helper `detail::unwrapReferencedTypedefType` avoids typedef noise and guards cycles with `SmallSet`.
- Dependencies/integration/risk: depends only on a `DieType` interface matching `DWARFDie`-style methods, so it is reusable across wrappers; the header openly notes its language bias, making it good for C++ DWARF study but risky as a universal pretty-printer.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFTypeUnit.h`
- Purpose: specialized `DWARFUnit` subclass for type units, exposing type signature metadata and type-unit-specific dumping.
- Important symbols/config: `getTypeHash()` and `getTypeOffset()` forward header data; construction just wires through the base `DWARFUnit` constructor with section/context dependencies; `classof` enables LLVM RTTI.
- Dependencies/integration/risk: integration is simple because most behavior stays in `DWARFUnit`; the main study point is that type units are distinguished by header/unit-type metadata rather than substantially different storage here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFUnit.h`
- Purpose: central per-unit model covering header parsing, DIE storage, abbrev/string/range/location access, DWO linkage, address maps, and unit-scoped queries.
- Important symbols/config: `DWARFUnitHeader` parses DWARF32/64 metadata, unit type, DWO id, and type-unit fields; `DWARFUnitVector` owns multi-section collections and lazy parsing; `DWARFUnit` itself manages `DieArray`, `LocTable`, range/location bases, string-offset contributions, address-to-DIE maps, and DWO/skeleton linkage.
- Dependencies/integration/risk: this is the heart of the subsystem beneath `DWARFContext` and `DWARFDie`; major study risks are lazy extraction (`extractDIEsIfNeeded`), split-DWARF cross-linking, v5 string/range/location table variants, and index-driven DWP contributions.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFUnitIndex.h`
- Purpose: parses `.debug_cu_index` / `.debug_tu_index`-style package indexes and abstracts standard-vs-GNU section-kind mismatches.
- Important symbols/config: `DWARFSectionKind` is an internal normalized enum with serializer/deserializer helpers; `DWARFUnitIndex::Header` captures table dimensions; `Entry` owns a signature and per-section `SectionContribution[]`; lookup APIs include `getFromOffset` and `getFromHash`.
- Dependencies/integration/risk: consumed by `DWARFContext`/`DWARFUnit` when reading DWP/package files; the explicit normalization layer is critical because on-disk section ids differ between GNU split DWARF and DWARF v5.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFUnwindTablePrinter.h`
- Purpose: printing helpers for parsed unwind tables and rows derived from CFI.
- Important symbols/config: overloads for `UnwindLocation`, `RegisterLocations`, `UnwindRow`, and `UnwindTable`, plus `printUnwindTable` with dump options and indentation.
- Dependencies/integration/risk: pure presentation layer over `LowLevel/DWARFUnwindTable`; low risk structurally, but its existence highlights that unwind decoding and unwind rendering are intentionally separated.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFVerifier.h`
- Purpose: comprehensive DWARF consistency checker spanning abbrevs, units, references, line tables, accelerator tables, string offsets, indices, and expressions.
- Important symbols/config: `OutputCategoryAggregator` groups errors by category; `DieRangeInfo` models nested/non-overlapping range validation; public entrypoints are `handleDebugAbbrev`, `handleDebugInfo`, `handleDebugCUIndex`, `handleDebugTUIndex`, `handleDebugLine`, `handleAccelTables`, and `handleDebugStrOffsets`.
- Dependencies/integration/risk: depends on almost every higher-level DWARF type; this header is a map of subsystem invariants, especially around references, range nesting, line table uniqueness, and accelerator-table completeness.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFCFIProgram.h`
- Purpose: low-level parser and container for DWARF Call Frame Information instructions, independent of higher-level frame-entry storage.
- Important symbols/config: `CFIProgram::Instruction` stores opcode, up to three operands, and optional embedded `DWARFExpression`; templated `parse` handles primary and extended CFA opcodes, LEB/address encodings, and EH expression operands; `OperandType` tables support printing/validation.
- Dependencies/integration/risk: used by `DWARFDebugFrame` and unwind-table builders; this is ABI-relevant logic because unwind semantics depend on correctly parsing opcode encodings and data/code alignment factors.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFDataExtractorSimple.h`
- Purpose: generic in-memory DWARF extractor base plus a no-relocation concrete implementation for low-level parsers that must not depend on `DWARFObject`.
- Important symbols/config: `DWARFDataExtractorBase` extends `DataExtractor` with address-size state, relocated reads delegated to a `Relocator`, initial-length decoding, and encoded-pointer parsing; `DWARFDataExtractorSimple` implements relocation as plain unsigned reads.
- Dependencies/integration/risk: foundational utility used by both relocation-aware and low-level parsers; address-size and DWARF32/64 length handling are cross-cutting invariants, so this file is worth studying early.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFExpression.h`
- Purpose: low-level DWARF expression bytecode container and iterator-based decoder for `DW_OP_*` operations.
- Important symbols/config: `Operation` carries opcode, operand-description metadata, raw operands, operand-end offsets, and decode-error state; `iterator` decodes lazily over backing bytes; the expression also stores `AddressSize` and optional DWARF format for ops whose interpretation depends on unit format.
- Dependencies/integration/risk: used by location parsing, CFI expressions, printers, and verifier logic; lazy decode means malformed expressions surface during iteration, and operand encoding tables are the critical semantic center.
