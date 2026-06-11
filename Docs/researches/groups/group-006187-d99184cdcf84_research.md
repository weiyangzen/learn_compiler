## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVSourceLanguage.h`
Purpose: defines a compact cross-format source-language value for LogicalView compile units. Important symbols: `LVSourceLanguage`, tag constants `TagDwarf`/`TagCodeView`, and `TaggedLanguage`, which is populated from `Dwarf.def` and `CodeViewLanguages.def` by packing `(tag << 16) | id`; `getName()` is declared with `LLVM_ABI` and implemented elsewhere. Dependencies/integration: bridges `llvm::dwarf::SourceLanguage` and `llvm::codeview::SourceLanguage` into one API used by LogicalView readers. Risks/study notes: correctness depends on both format IDs fitting the low 16 bits; `Invalid = -1U` and raw bit extraction (`getTag`, `getLang`) make this a lightweight but purely convention-based encoding.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVStringPool.h`
Purpose: provides a simple interned string pool with stable numeric indices. Important symbols: `LVStringPool`, `StringTable` (`StringMap<size_t, BumpPtrAllocator>`), `Entries`, `BadIndex`, and the invariant that slot `0` is always the empty string via `LVStringPool() { getIndex(""); }`. Dependencies/integration: used by LogicalView elements to store names, linkage names, and values indirectly by pool index. Risks/study notes: no erase/move/copy support, no synchronization, and `getSize()` intentionally subtracts one to hide the reserved empty-string slot.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVSupport.h`
Purpose: collects shared utility types, property-bit helpers, formatting helpers, lexical-name helpers, and a two-level map container. Important symbols: global `getStringPool()`, `LVProperties<T>` with a `uint32_t` fast path or `std::bitset`, the `PROPERTY`/`KIND` macro families that synthesize `get/set/reset` methods, `LVDoubleMap`, path helpers, lexical-name APIs (`getInnerComponent`, `getAllLexicalComponents`, `getScopedName`), and `getCodeViewOperationCode()` for restoring truncated CodeView opcodes. Dependencies/integration: this header underpins most LogicalView classes, especially `LVSymbol`/`LVType`, by standardizing bitfield behavior and shared naming/path logic. Risks/study notes: the 32-bit bitmask path relies on enum ordinals being < 32; `LVDoubleMap` only accepts pointer `ValueType`; several declared helpers are ABI functions implemented elsewhere, so behavior around path normalization and lexical splitting is not visible here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVSymbol.h`
Purpose: declares the LogicalView symbol node used to represent debug-info symbols. Important symbols: `LVSymbolKind`, per-symbol `Kinds`/`Properties`, string-pool-backed `LinkageNameIndex` and `ValueIndex`, reference chaining via `Reference`, location ownership via `std::unique_ptr<LVLocations>`, coverage metrics, and APIs for location creation, gap filling, reference/name resolution, equality/comparison, and printing. Dependencies/integration: derives from `LVElement`, relies on `LVSupport` macros for generated kind/property accessors, and is central to DWARF/CodeView reader output. Risks/study notes: most behavior is out-of-line, so header-visible risks are around pointer/reference lifetimes, deferred name resolution through `DW_AT_specification` / `DW_AT_abstract_origin`, and the fact that location handling and coverage calculations are stateful.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVType.h`
Purpose: declares the LogicalView type hierarchy for DWARF/CodeView-derived types. Important symbols: base `LVType`, `LVTypeKind`, generated kind/property accessors, and specialized subclasses `LVTypeDefinition`, `LVTypeEnumerator`, `LVTypeImport`, `LVTypeParam`, and `LVTypeSubrange`; several subclasses store string-pool-backed values or subrange bounds and override equality / printing / resolution hooks. Dependencies/integration: derives from `LVElement`, uses `LVProperties` accessors from `LVSupport`, and provides the type-side counterpart to `LVSymbol` in reader-built logical trees. Risks/study notes: much semantic behavior is deferred to out-of-line methods; the design relies on virtual hooks for underlying-type access and template-argument encoding, so subtype-specific behavior matters for correct comparison and printing.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/LVReaderHandler.h`
Purpose: orchestrates creation, printing, and comparison of LogicalView readers for input binaries. Important symbols: `LVReaderHandler`, `LVReaders`, `PdbOrObj`, and helpers such as `handleArchive`, `handleMach`, `handleObject`, `handleBuffer`, and `createReader`; `process()` is the main ABI entrypoint. Dependencies/integration: sits above `LVReader`, `ObjectFile`, `Archive`, `MachOUniversal`, and `PDBFile`, choosing the right reader per input file and binary container. Risks/study notes: this is the dispatch layer for multi-format ingestion, so error propagation and container traversal order matter; actual reader-selection policy is not visible in the header.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVBinaryReader.h`
Purpose: defines the common binary-reader base for object-backed LogicalView readers. Important symbols: `LVSymbolTable` for function-name/address/section lookup, maps for inlinee lines, scope instructions, assembler mappings, virtual-address-to-section mapping, MC disassembly state (`MRI`, `MAI`, `STI`, `MII`, `MD`, `MC`, `MIP`), and helpers for target loading, section/address mapping, instruction creation, and line processing. Dependencies/integration: derives from `LVReader`, depends on LLVM MC and object-file APIs, and is the shared base for both `LVDWARFReader` and `LVCodeViewReader`. Risks/study notes: address interpretation is format- and target-sensitive; WebAssembly address comments show nonstandard PC semantics; symbol-table and section-index correctness are foundational for later line/instruction merges.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVCodeViewReader.h`
Purpose: implements the CodeView/COFF/PDB-backed LogicalView reader. Important symbols: `LVCodeViewReader`, `Input`/`TypeServer`/`PrecompHeader` for layered type sources, persistence state for type server/PCH/executable loading, relocation cache `RelocMap`, file/checksum tables, traversal helpers for type/symbol sections and inlinee lines, and `LogicalVisitor` for record-to-logical-object translation. Dependencies/integration: extends `LVBinaryReader`, consumes CodeView type/symbol/debug subsections plus PDB native APIs, and maps CodeView constructs into the DWARF-shaped LogicalView model. Risks/study notes: there are many stateful code paths for object files, PDBs, type servers, and precompiled headers; correct selection between `types()` and `ids()` is crucial because COFF and PDB index spaces differ.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVCodeViewVisitor.h`
Purpose: declares the visitor layer that walks CodeView type and symbol records and builds LogicalView elements. Important symbols: `LVTypeVisitor`, `LVSymbolVisitorDelegate`, `LVSymbolVisitor`, and `LVLogicalVisitor`; notable state includes current type/symbol/scope tracking, scope stack management, inlinee metadata, and many `visitKnownRecord` / `visitKnownMember` overloads for CodeView record kinds. Dependencies/integration: depends heavily on `codeview::*` visitor/deserializer APIs and is the core translation engine used by `LVCodeViewReader`. Risks/study notes: the mapping is stateful and context-sensitive (`HasIds`, compile-unit scope tracking, frame-register heuristics for parameter vs local classification); many bugs here would show up as malformed hierarchy or wrong type/symbol attachment rather than parse failures.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVDWARFReader.h`
Purpose: implements the DWARF-backed LogicalView reader. Important symbols: state for CU base/high addresses, file-index normalization (`IncrementFileIndex`), `SymbolsWithLocations`, `GlobalOffsets`, current low/high PC tracking, optional tombstone address, `ElementTable` for cross references, and helpers for DIE traversal, attribute processing, line/file record creation, member and location-list decoding, and reference updates. Dependencies/integration: extends `LVBinaryReader`, consumes `DWARFContext`/`DWARFDie`/`DWARFFormValue`, and builds the same LogicalView hierarchy used by other readers. Risks/study notes: split DWARF/ranges availability is explicitly tracked; offset-based reference resolution and tombstone handling are subtle points for correctness, especially when entities are seen before their referenced elements exist.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/IMSFFile.h`
Purpose: defines the abstract interface for an MSF container implementation. Important symbols: pure virtual block/stream queries plus block read/write methods (`getBlockData`, `setBlockData`). Dependencies/integration: this is the minimal contract that higher MSF/PDB code can target without knowing storage details. Risks/study notes: block and stream semantics are low-level and index-based, so callers must already understand MSF layout rules; mutability is optional in practice but represented directly on the interface.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFBuilder.h`
Purpose: declares the builder used to construct or rewrite MSF layouts and streams. Important symbols: `MSFBuilder::create`, stream-add/update APIs, block-map / directory-block hint setters, block allocation accounting, `generateLayout()`, and `commit()`. Dependencies/integration: uses `MSFLayout`, `BumpPtrAllocator`, `BitVector`, and feeds the PDB native builders that need concrete stream numbers and block assignments. Risks/study notes: stability of existing layouts is a design goal (`MinBlockCount`, explicit block hints); failure modes include invalid block sizes, reserved-block exhaustion, and growth denial when `CanGrow` is false.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFCommon.h`
Purpose: provides the core MSF on-disk constants, layout structs, and block math. Important symbols: `Magic`, `SuperBlock`, `MSFLayout`, `MSFStreamLayout`, FPM helpers (`getFpmStreamLayout`, `getNumFpmIntervals`), block-size validation, max-file-size calculations, and block/offset conversion helpers. Dependencies/integration: shared across MSF readers, writers, and stream abstractions; `validateSuperBlock` is ABI-declared here. Risks/study notes: many higher layers assume these formulas are exact; FPM interval math and reserved-block conventions are easy places for off-by-one or overflow errors.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFError.h`
Purpose: defines MSF-specific error codes and the `MSFError` wrapper. Important symbols: `msf_error_code`, `MSFErrCategory()`, `make_error_code`, and `MSFError::isPageOverflow()` which classifies overflow-related failures. Dependencies/integration: plugs MSF failures into LLVM’s `Error` / `std::error_code` ecosystem. Risks/study notes: `isPageOverflow()` hardcodes handling for every enum case and ends in `llvm_unreachable`, so enum evolution must stay synchronized.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MappedBlockStream.h`
Purpose: exposes a logical byte stream over discontiguous MSF blocks, with readable and writable variants. Important symbols: `MappedBlockStream`, factory methods for indexed/FPM/directory streams, cache support for reassembled cross-block reads, `WritableMappedBlockStream`, and `commit()` for flushing writes. Dependencies/integration: built on `BinaryStream` / `WritableBinaryStream`, `MSFLayout`, and `MSFStreamLayout`; widely used by PDB native stream readers. Risks/study notes: correctness depends on block-layout metadata matching the underlying MSF; cache invalidation and post-write cache repair are explicitly handled because some returned buffers may outlive the stream object.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/ConcreteSymbolEnumerator.h`
Purpose: adapts a generic `IPDBEnumSymbols` into a typed child enumerator. Important symbols: template `ConcreteSymbolEnumerator<ChildType>` and its `unique_dyn_cast_or_null` conversions in `getChildAtIndex` / `getNext`. Dependencies/integration: sits between the raw PDB symbol enumeration interface and typed PDB symbol wrappers. Risks/study notes: type mismatches silently become null unique pointers rather than hard failures, so callers must tolerate absent conversions.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIADataStream.h`
Purpose: DIA-backed implementation of `IPDBDataStream`. Important symbols: `DIADataStream`, COM handle `CComPtr<IDiaEnumDebugStreamData>`, and record iteration/query methods. Dependencies/integration: one of several thin wrappers translating DIA COM enumerators into LLVM PDB interfaces. Risks/study notes: all semantics depend on COM object behavior; the header shows no caching or ownership beyond the smart pointer.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumDebugStreams.h`
Purpose: DIA-backed enumerator over debug streams. Important symbols: `DIAEnumDebugStreams`, stored `IDiaEnumDebugStreams`, and standard count/index/next/reset methods. Dependencies/integration: implements `IPDBEnumChildren<IPDBDataStream>`. Risks/study notes: it is a thin adapter, so most failure or ordering behavior comes from DIA itself.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumFrameData.h`
Purpose: DIA-backed enumerator for frame-data records. Important symbols: `DIAEnumFrameData` with `IDiaEnumFrameData` storage and standard enumerator interface. Dependencies/integration: implements `IPDBEnumChildren<IPDBFrameData>`. Risks/study notes: wrapper-only; any filtering or record interpretation happens elsewhere.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumInjectedSources.h`
Purpose: DIA-backed enumerator for injected sources embedded in a PDB. Important symbols: `DIAEnumInjectedSources` and the underlying `IDiaEnumInjectedSources`. Dependencies/integration: implements `IPDBEnumChildren<IPDBInjectedSource>`. Risks/study notes: no header-visible translation logic beyond COM enumeration.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumLineNumbers.h`
Purpose: DIA-backed enumerator for line-number records. Important symbols: `DIAEnumLineNumbers` with `IDiaEnumLineNumbers`. Dependencies/integration: implements `IPDBEnumChildren<IPDBLineNumber>`. Risks/study notes: another thin adapter; all source-to-address semantics come from DIA.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumSectionContribs.h`
Purpose: DIA-backed enumerator for section-contribution records. Important symbols: `DIAEnumSectionContribs`, stored `DIASession` reference plus `IDiaEnumSectionContribs`. Dependencies/integration: implements `IPDBEnumChildren<IPDBSectionContrib>` and needs the session to build child wrappers. Risks/study notes: the lifetime of the referenced `DIASession` must outlive the enumerator.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumSourceFiles.h`
Purpose: DIA-backed enumerator for source files. Important symbols: `DIAEnumSourceFiles`, session reference, and `IDiaEnumSourceFiles`. Dependencies/integration: implements `IPDBEnumChildren<IPDBSourceFile>`. Risks/study notes: like other DIA enumerators, it is mostly ownership plumbing.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumSymbols.h`
Purpose: DIA-backed enumerator for `PDBSymbol` wrappers. Important symbols: `DIAEnumSymbols`, session reference, and `IDiaEnumSymbols`. Dependencies/integration: implements `IPDBEnumChildren<PDBSymbol>` and is the DIA path for general symbol enumeration. Risks/study notes: typed symbol construction is deferred to implementation; enumeration order is DIA-defined.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumTables.h`
Purpose: DIA-backed enumerator for PDB tables. Important symbols: `DIAEnumTables` and `IDiaEnumTables`. Dependencies/integration: implements `IPDBEnumChildren<IPDBTable>`. Risks/study notes: simple adapter header only.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAError.h`
Purpose: defines DIA-specific error codes and `DIAError`. Important symbols: `dia_error_code`, `DIAErrCategory()`, `make_error_code`, and `DIAError` as an `ErrorInfo<StringError>` specialization. Dependencies/integration: lets the DIA backend report structured failures through LLVM `Error`. Risks/study notes: unlike `MSFError`, there is no extra classification helper here; consumers mostly distinguish by category/code.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAFrameData.h`
Purpose: DIA-backed implementation of `IPDBFrameData`. Important symbols: `DIAFrameData`, stored `IDiaFrameData`, and simple accessors for addresses, size, and program string. Dependencies/integration: wraps frame metadata produced by DIA. Risks/study notes: the interface is read-only and thin; behavior is entirely delegated to COM calls.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAInjectedSource.h`
Purpose: DIA-backed implementation of `IPDBInjectedSource`. Important symbols: `DIAInjectedSource`, stored `IDiaInjectedSource`, and accessors for file names, compression, CRC, and embedded code. Dependencies/integration: surfaces source blobs DIA exposes from PDBs. Risks/study notes: compression values are producer-dependent per the interface contract, so callers cannot assume a fixed enum set.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIALineNumber.h`
Purpose: DIA-backed implementation of `IPDBLineNumber`. Important symbols: `DIALineNumber`, stored `IDiaLineNumber`, and address/line/column/statement accessors. Dependencies/integration: the DIA path for line mappings returned from `IPDBSession` queries. Risks/study notes: line and column semantics are backend-defined; header shows no normalization.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIARawSymbol.h`
Purpose: monolithic DIA-backed implementation of `IPDBRawSymbol`. Important symbols: `DIARawSymbol`, session reference, COM `IDiaSymbol`, extensive child-search methods, line/inline lookup methods, and a very large property surface mirroring PDB symbol capabilities. Dependencies/integration: this is the core adapter from DIA symbols into LLVM’s higher-level `PDBSymbol` wrappers. Risks/study notes: the interface is extremely broad; correctness depends on mapping many DIA properties consistently, and unimplemented/invalid properties for a given symbol type must still be handled safely.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIASectionContrib.h`
Purpose: DIA-backed implementation of `IPDBSectionContrib`. Important symbols: `DIASectionContrib`, session reference, COM `IDiaSectionContrib`, and accessors for address/flags/CRC/compiland information. Dependencies/integration: provides section-contribution views for the DIA session API. Risks/study notes: section flags and lifetime of returned compiland wrappers depend on implementation not shown here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIASession.h`
Purpose: DIA-backed implementation of the top-level `IPDBSession`. Important symbols: static factories `createFromPdb` / `createFromExe`, address translation methods, symbol lookup methods, line/source/debug-stream/table/injected-source/frame-data enumerators, and stored `IDiaSession`. Dependencies/integration: this is the primary entrypoint for the DIA backend, wiring LLVM’s abstract PDB session API to COM. Risks/study notes: loader behavior and COM setup are out-of-line; many methods return owning wrappers, so session lifetime is central.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIASourceFile.h`
Purpose: DIA-backed implementation of `IPDBSourceFile`. Important symbols: `DIASourceFile`, session reference, `IDiaSourceFile`, filename/checksum accessors, and `getCompilands()`. Dependencies/integration: used by DIA session source-file queries and line lookups. Risks/study notes: checksum type/value interpretation depends on DIA and PDB producer.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIASupport.h`
Purpose: centralizes Windows/DIA include configuration for the DIA backend. Important symbols/configuration: Vista minimum version macros, `NOMINMAX`, include ordering (`atlbase.h` before `windows.h`, DIA headers after), and a Clang diagnostic suppression around non-virtual DIA SDK types. Dependencies/integration: every DIA wrapper depends on this platform setup header. Risks/study notes: highly platform-specific; include order and preprocessor settings are part of the ABI surface for successful DIA builds.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIATable.h`
Purpose: DIA-backed implementation of `IPDBTable`. Important symbols: `DIATable`, stored `IDiaTable`, and table name/count/type accessors. Dependencies/integration: used by `DIASession::getEnumTables()`. Risks/study notes: simple wrapper, no extra filtering or interpretation visible here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAUtils.h`
Purpose: small utility header for converting DIA `BSTR` outputs into UTF-8 strings. Important symbols: template `invokeBstrMethod`, `CComBSTR`, and `llvm::convertUTF16ToUTF8String`. Dependencies/integration: reusable helper for many DIA wrapper getters that call `IDia*` string methods. Risks/study notes: failed COM calls return empty strings, so callers lose error detail unless they track HRESULTs separately.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/GenericError.h`
Purpose: defines general PDB-layer error codes and `PDBError`. Important symbols: `pdb_error_code`, `PDBErrCategory()`, `make_error_code`, and `PDBError`. Dependencies/integration: shared by PDB components beyond DIA/MSF-specific failures. Risks/study notes: several errors are user/environment oriented (`invalid_utf8_path`, `dia_sdk_not_present`, `no_matching_pch`), so this category spans both file-format and platform issues.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBDataStream.h`
Purpose: abstract interface for named debug data streams containing binary records. Important symbols: `IPDBDataStream`, `RecordType = SmallVector<uint8_t, 32>`, count/index/iteration/reset methods, and virtual destructor. Dependencies/integration: implemented by DIA-backed stream enumerators and consumed by session clients inspecting miscellaneous debug streams. Risks/study notes: record format is intentionally opaque here; clients must already know stream-specific schemas.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBEnumChildren.h`
Purpose: generic child-enumerator abstraction used throughout the PDB API. Important symbols: template `IPDBEnumChildren<ChildType>`, owning `ChildTypePtr`, and `NullEnumerator<ChildType>` as a zero-result implementation. Dependencies/integration: foundational interface reused by DIA and native backends for symbols, files, lines, tables, and more. Risks/study notes: ownership is always transferred as `unique_ptr`, which simplifies lifetime but can make repeated traversal expensive.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBFrameData.h`
Purpose: abstract interface for frame-data records. Important symbols: address/length/program accessors and `LLVM_ABI` virtual destructor. Dependencies/integration: implemented by DIA and likely native backends for unwind/frame metadata queries. Risks/study notes: minimal interface surface means backend-specific richness is intentionally hidden.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBInjectedSource.h`
Purpose: abstract interface for source blobs injected into a PDB. Important symbols: getters for CRC, file/object/virtual names, compression, and source text. Dependencies/integration: implemented by DIA and native enumerators and surfaced via `IPDBSession::getInjectedSources()`. Risks/study notes: compression interpretation is explicitly producer-dependent except for `0 == no compression`.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBLineNumber.h`
Purpose: abstract interface for a line-number mapping record. Important symbols: line/column start-end accessors, address accessors, source/compiland IDs, and `isStatement()`. Dependencies/integration: returned by line lookup APIs across DIA and native PDB backends. Risks/study notes: there is no explicit file lookup here; clients must join `SourceFileId` elsewhere.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBRawSymbol.h`
Purpose: defines the large, raw symbol interface exposing the union of properties supported by any PDB symbol kind. Important symbols: `PdbSymbolIdField` bitmask enum, `dumpSymbolIdField`, many child-search / inline / line lookup methods, and the exhaustive getter set for numeric/string/enum/boolean properties. Dependencies/integration: concrete backends (`DIARawSymbol`, `NativeRawSymbol` subclasses) implement this once, and higher-level typed `PDBSymbol` wrappers expose symbol-kind-specific subsets. Risks/study notes: this is intentionally monolithic; backend implementations must return meaningful defaults for irrelevant properties and keep symbol-id recursion logic consistent.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBSectionContrib.h`
Purpose: abstract interface for section-contribution entries recorded in a PDB. Important symbols: accessors for compiland, address, length, flag-style booleans, CRCs, and compiland ID. Dependencies/integration: implemented by DIA and session consumers that inspect layout/contribution metadata. Risks/study notes: the interface mixes raw address info and derived flag queries, so backend interpretation of section flags must be exact.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBSession.h`
Purpose: top-level abstract session for querying a PDB-like debug source. Important symbols: global scope and symbol lookup methods, address translation, symbol-by-address queries, line-number lookups, source-file enumeration, debug-stream/table/injected-source/frame-data enumerators, and the typed helper `getConcreteSymbolById<T>()`. Dependencies/integration: both DIA and native backends implement this interface, giving clients a uniform query model. Risks/study notes: this is the stable API boundary; backend feature parity matters because many higher layers can only see this abstraction.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBSourceFile.h`
Purpose: abstract interface for a source file referenced by a PDB. Important symbols: `dump`, filename/unique ID/checksum accessors, and `getCompilands()`. Dependencies/integration: produced by source-file queries on `IPDBSession`. Risks/study notes: checksum string formatting and compiland enumeration semantics are backend-specific.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBTable.h`
Purpose: abstract interface for a PDB table object. Important symbols: getters for name, item count, and `PDB_TableType`. Dependencies/integration: used for generic table inspection APIs. Risks/study notes: intentionally minimal; all table-specific structure lives elsewhere.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiModuleDescriptor.h`
Purpose: describes one module entry from the DBI stream’s module info substream. Important symbols: `DbiModuleDescriptor`, static `initialize`, getters for stream indices, symbol/line byte sizes, file counts, name indices, module/object names, record length, and section contribution; also the `VarStreamArrayExtractor` specialization. Dependencies/integration: parsed from DBI module info and reused by module lists, module debug streams, and native symbols. Risks/study notes: the object largely wraps a raw `ModuleInfoHeader` pointer and `StringRef`s into backing stream storage, so backing-buffer lifetime is critical.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiModuleDescriptorBuilder.h`
Purpose: builds one DBI module descriptor plus its associated symbol/debug streams for PDB writing. Important symbols: `SymbolListWrapper`, `StringTableFixup`, merge-symbol callback machinery, subsection accumulation APIs, stream-index access, serialized-length calculation, `finalize`, `finalizeMsfLayout`, and commit methods for descriptor and symbol stream. Dependencies/integration: owned by `DbiStreamBuilder`, allocates streams in `MSFBuilder`, and can merge already-serialized or rewrite-needed symbol sources. Risks/study notes: symbol rewriting is callback-driven and fixup-sensitive; this builder mixes metadata layout with delayed symbol-stream materialization, so offset accounting must stay exact.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiModuleList.h`
Purpose: parses and exposes the DBI module list plus per-module source-file relationships. Important symbols: `DbiModuleList`, `DbiModuleSourceFilesIterator`, `initialize`, file-name lookup, per-module and total file counts, module descriptor lookup, and cached arrays like `ModuleInitialFileIndex` / `ModuleDescriptorOffsets`. Dependencies/integration: used by `DbiStream` and native session/symbol code to navigate modules and source files. Risks/study notes: the design relies on precomputing offsets for random access over variable-length records; iterator compatibility/end-state rules are nontrivial.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiStream.h`
Purpose: readonly view over the DBI stream (stream 3) in a PDB. Important symbols: header accessors, substream accessors (section contributions, sec map, modi, file info, type server map, EC), debug-stream lookup by `DbgHeaderType`, module list, section headers, old/new FPO access, section-map visitation, and EC-name lookup. Dependencies/integration: central native PDB metadata stream, backed by a `BinaryStream`, `DbiModuleList`, `MappedBlockStream`, and CodeView frame-data helpers. Risks/study notes: several substreams are lazily initialized/reloaded; section contribution format versioning (`SectionContrib` vs `SectionContrib2`) is an explicit compatibility concern.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiStreamBuilder.h`
Purpose: builds the DBI stream and related per-module/debug substreams for PDB writing. Important symbols: setters for DBI header fields, debug-stream insertion, EC-name table, globals/publics/symbol record stream indices, new/old FPO accumulation, module/source-file registration, section contribution/map construction, `finalizeMsfLayout`, and `commit`. Dependencies/integration: coordinates `MSFBuilder`, `DbiModuleDescriptorBuilder`, `PDBStringTableBuilder`, and raw DBI record types. Risks/study notes: commit/finalize must synchronize many substream sizes and indices; file-info and names-buffer generation are explicit internal phases that can easily drift if offsets are miscomputed.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/EnumTables.h`
Purpose: declares native PDB enum-to-string table accessors. Important symbols: `getOMFSegMapDescFlagNames()`. Dependencies/integration: used by formatting/printing code that renders DBI/native enums symbolically. Risks/study notes: tiny declaration-only header; completeness depends on corresponding table definitions elsewhere.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/FormatUtil.h`
Purpose: shared formatting utilities for native PDB dumping and pretty-printing. Important symbols: helper macros for enum/flag rendering, `formatUnknownEnum`, `formatSegmentOffset`, section-characteristic formatting, list typesetting helpers, `formatChunkKind` / `formatSymbolKind` / `formatTypeLeafKind`, and `fmtle()` for formatting little-endian packed integrals. Dependencies/integration: consumed heavily by `LinePrinter` and native dump tools. Risks/study notes: formatting logic encodes user-visible text conventions; `fmtle` avoids manual unpacking when printing raw on-disk structs.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/GSIStreamBuilder.h`
Purpose: builds the publics/globals hash streams and shared record stream used by PDB symbol indices. Important symbols: `GSIStreamBuilder`, stream-index accessors, public/global symbol accumulation APIs, dedup set `GlobalsSeen`, commit/finalize methods, and compact `BulkPublic` optimized for bulk sorting/serialization. Dependencies/integration: works with `MSFBuilder`, CodeView symbol records, and GSI hash structures to produce the PDB’s name-based symbol lookup streams. Risks/study notes: public/global hashing and bucket finalization are layout-critical; globals deduplication only applies to some record classes, so callers must know which symbols are safe to coalesce.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/GlobalsStream.h`
Purpose: readonly parser/view for the PDB globals/publics hash table stream. Important symbols: `GSIHashIterator`, `IPHR_HASH = 4096`, `GSIHashTable` with header/records/bitmap/buckets and `read()`, plus `GlobalsStream::findRecordsByName()`. Dependencies/integration: used with `SymbolStream` and mapped MSF streams to resolve names to symbol record offsets. Risks/study notes: record offsets on disk are intentionally off-by-one and normalized in `GSIHashIterator`; hash-table parsing must align with the exact GSI on-disk layout.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/Hash.h`
Purpose: declares native PDB hash functions. Important symbols: `hashStringV1`, `hashStringV2`, and `hashBufferV8`. Dependencies/integration: used by named-stream maps, symbol hash streams, and other PDB structures that key by hash. Risks/study notes: these functions are protocol-level; changing behavior would break file compatibility.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/HashTable.h`
Purpose: generic closed-hash-table implementation for native PDB on-disk hash maps. Important symbols: sparse bitvector read/write helpers, `HashTableIterator`, `HashTable<ValueT>`, serialization/deserialization, `find_as`, `set_as`, and growth logic keyed by external traits. Dependencies/integration: reused by structures like `NamedStreamMap` and `InjectedSourceStream`; integrates with `BinaryStreamReader/Writer`. Risks/study notes: probing and tombstone handling are explicit; serialized format stores present/deleted sparse bitvectors and raw `(key, value)` pairs, so load/commit must stay in sync with the growth/load-factor policy.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/ISectionContribVisitor.h`
Purpose: visitor interface for versioned section contribution records. Important symbols: overloaded `visit(const SectionContrib&)` and `visit(const SectionContrib2&)`. Dependencies/integration: used by `DbiStream::visitSectionContributions()` to hide format-version branching from clients. Risks/study notes: simple but important abstraction boundary for `SectionContrib` version compatibility.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InfoStream.h`
Purpose: readonly view of the PDB info stream (stream 1). Important symbols: header accessors for version/signature/age/GUID/features, named-stream map access, named-stream buffer access, and helpers to query named stream indices or export them as a `StringMap`. Dependencies/integration: backed by a `BinaryStream`, uses `NamedStreamMap`, and supplies top-level PDB identity/configuration to native sessions and writers. Risks/study notes: named streams are a key indirection mechanism; feature flags and GUID/signature handling are correctness-critical for tooling interoperability.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InfoStreamBuilder.h`
Purpose: builds the PDB info stream. Important symbols: setters for version/features/signature/age/GUID, `setHashPDBContentsToGUID`, `finalize`, `finalizeMsfLayout`, and `commit`. Dependencies/integration: uses `MSFBuilder` and shares a mutable `NamedStreamMap` that records named stream indices. Risks/study notes: the “hash contents to GUID” mode changes both GUID/signature generation and age semantics, so downstream code must not assume manual values still apply.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InjectedSourceStream.h`
Purpose: parser/view for the PDB injected-source headerblock stream. Important symbols: `InjectedSourceStream`, stored `MappedBlockStream`, `reload(const PDBStringTable&)`, internal `HashTable<SrcHeaderBlockEntry>`, and iterator exposure. Dependencies/integration: native counterpart to injected-source enumeration, keyed by string-table metadata. Risks/study notes: parsing depends on joining raw entries with external string-table contents; the header shows no defensive filtering beyond `HashTable` load behavior.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InputFile.h`
Purpose: unified wrapper over a PDB, COFF object, or unknown file used by native CodeView/PDB tooling. Important symbols: `InputFile` with `PointerUnion<PDBFile*, COFFObjectFile*, MemoryBuffer*>`, lazy type/id collections, static `open`, symbol-group iteration, `SymbolGroup` for module/section debug subsection grouping, `SymbolGroupIterator`, `getModuleDebugStream` helpers, and generic iteration helpers (`iterateSymbolGroups`, `iterateModuleSubsections`). Dependencies/integration: heavily used by native PDB tools and `LVCodeViewReader` to abstract over PDB-vs-object inputs. Risks/study notes: many returned references point into owned buffers/sessions; symbol-group iteration has different backing sources for PDBs and objects, so consumers must not assume identical grouping semantics.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/LinePrinter.h`
Purpose: configurable pretty-printer for native PDB/MSF dump tools. Important symbols: `FilterOptions`, `LinePrinter` formatting and binary-dump APIs, filter regex lists, `PrintScope`, `AutoIndent`, `PDB_ColorItem`, and `WithColor`. Dependencies/integration: used across native dump utilities to render streams, symbols, classes, and filtered output consistently. Risks/study notes: filter behavior is regex-based and split into include/exclude lists; presentation-layer bugs here can hide or misclassify data without affecting parsing.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/ModuleDebugStream.h`
Purpose: readonly view of one module’s debug stream in a PDB. Important symbols: `ModuleDebugStreamRef`, accessors for symbol/C11/C13/global-ref substreams, symbol iteration, scope-local symbol-array slicing, debug subsection enumeration, checksum-subsection lookup, and `commit()`. Dependencies/integration: tied to a `DbiModuleDescriptor` plus `MappedBlockStream`, and used by native symbol-group and CodeView consumers. Risks/study notes: this is a shared, ref-like wrapper over underlying stream storage; symbol/subsection boundaries depend on correct module descriptor byte sizes.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NamedStreamMap.h`
Purpose: implements the PDB named-stream map. Important symbols: `NamedStreamMapTraits`, `NamedStreamMap`, internal `HashTable<support::ulittle32_t>` from string-offset to stream number, string-buffer storage, and APIs for load/commit/hash/get/set. Dependencies/integration: used by the info stream to map stream names to indices. Risks/study notes: stream names are stored in a side buffer and keyed by offsets, so string-buffer lifetime and deterministic hashing are part of the on-disk contract.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeCompilandSymbol.h`
Purpose: native raw-symbol subclass representing a compiland/module symbol. Important symbols: `NativeCompilandSymbol`, stored `DbiModuleDescriptor`, and overrides for dump, symbol tag, E&C status, lexical parent, library name, and display name. Dependencies/integration: bridges DBI module metadata into the native `PDBSymbolCompiland` model. Risks/study notes: behavior is descriptor-backed rather than CodeView-record-backed, so naming and parentage semantics come from DBI metadata.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumGlobals.h`
Purpose: enumerates native global symbols filtered by CodeView symbol kinds. Important symbols: `NativeEnumGlobals`, `MatchOffsets`, current `Index`, and `NativeSession` reference. Dependencies/integration: likely walks globals/publics/native symbol streams to produce `PDBSymbol` wrappers. Risks/study notes: enumeration is offset-based; matching correctness depends on precomputed offsets and session lookup behavior.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumInjectedSources.h`
Purpose: native enumerator over injected sources stored in a PDB. Important symbols: `NativeEnumInjectedSources`, references to `PDBFile`, `InjectedSourceStream`, `PDBStringTable`, and iterator state `Cur`. Dependencies/integration: native implementation of `IPDBSession::getInjectedSources()`. Risks/study notes: iterator stability depends on the underlying `InjectedSourceStream` and string table remaining alive.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumLineNumbers.h`
Purpose: native enumerator over line-number objects. Important symbols: `NativeEnumLineNumbers`, owning `std::vector<NativeLineNumber>`, and index/reset methods. Dependencies/integration: packages precomputed native line mappings into the common enumerator interface. Risks/study notes: results are materialized eagerly into a vector rather than streamed.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumModules.h`
Purpose: native enumerator over compiland/module symbols. Important symbols: `NativeEnumModules`, `NativeSession` reference, and current module `Index`. Dependencies/integration: likely exposes DBI modules as top-level child symbols of the EXE symbol. Risks/study notes: trivial interface, but module count/order come from session/DBI state.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumSymbols.h`
Purpose: native enumerator over arbitrary symbol IDs. Important symbols: `NativeEnumSymbols`, `std::vector<SymIndexId> Symbols`, current `Index`, and session reference. Dependencies/integration: generic enumeration wrapper used by native symbol search results. Risks/study notes: symbol identity is decoupled from storage, so correctness depends on session lookup by `SymIndexId`.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumTypes.h`
Purpose: native enumerator over type symbols, either by requested leaf kinds or explicit type indices. Important symbols: two constructors, `Matches` vector of `TypeIndex`, current `Index`, and session reference. Dependencies/integration: bridges CodeView type collections into native `PDBSymbol` enumeration. Risks/study notes: kind-based matching requires scanning a type collection elsewhere; this wrapper only exposes prepared matches.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeExeSymbol.h`
Purpose: native raw-symbol subclass for the global EXE/root symbol. Important symbols: `NativeExeSymbol`, stored `DbiStream*`, override of `findChildren(PDB_SymType)`, and getters for age, symbols filename, GUID, C-type presence, and private-symbol presence. Dependencies/integration: acts as the authority/root object for top-level PDB symbol queries in the native backend. Risks/study notes: the EXE symbol delegates heavily to DBI/info streams, so backend initialization order matters.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeFunctionSymbol.h`
Purpose: native raw-symbol subclass for function/procedure records. Important symbols: `NativeFunctionSymbol`, stored `codeview::ProcSym` and `RecordOffset`, plus overrides for dump, address/name/length/RVA/VA queries and inline-frame lookup by VA. Dependencies/integration: wraps CodeView procedure records inside the native symbol model. Risks/study notes: address conversion and scope offset handling are central; inline-frame lookup suggests additional linkage to line/module data not visible here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeInlineSiteSymbol.h`
Purpose: native raw-symbol subclass for inline-site records. Important symbols: `NativeInlineSiteSymbol`, stored `codeview::InlineSiteSym`, parent function address, override of `getName()`, inlinee line lookup by VA, and helper `getLineOffset`. Dependencies/integration: represents inline call-site symbols inside the native PDB symbol hierarchy. Risks/study notes: mapping inline annotations back to line/file offsets is subtle and depends on external module/line information.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeLineNumber.h`
Purpose: concrete native implementation of `IPDBLineNumber`. Important symbols: stored `NativeSession` reference, `codeview::LineInfo`, explicit section/offset/length/source-file/compiland IDs, and standard line/address getters. Dependencies/integration: produced by native line-number queries and enumerators. Risks/study notes: this is a value object with copied line metadata, so it is less lifetime-sensitive than many other native wrappers.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativePublicSymbol.h`
Purpose: native raw-symbol subclass for public symbols. Important symbols: `NativePublicSymbol`, stored `codeview::PublicSym32`, and overrides for dump, address/name/RVA/VA queries. Dependencies/integration: wraps public symbol records from the publics stream / symbol record stream. Risks/study notes: public symbols expose only a narrow property set compared with `IPDBRawSymbol`; unsupported getters must be handled by the base implementation elsewhere.
