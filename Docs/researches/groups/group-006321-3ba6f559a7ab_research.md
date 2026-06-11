## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugLinesSubsection.cpp`
- Purpose: parses and serializes CodeView `Lines` debug subsections, including per-file line blocks and optional column info. `LineColumnExtractor` validates `LineBlockFragmentHeader`, computes expected payload size from `NumLines`, and rejects undersized/corrupt blocks with `CodeViewError`.
- Important symbols: `DebugLinesSubsectionRef::initialize` reads `LineFragmentHeader` then an extracted array of `LineColumnEntry`; `DebugLinesSubsection::createBlock`, `addLineInfo`, and `addLineAndColumnInfo` build writable blocks; `commit` emits `LineFragmentHeader` plus one `LineBlockFragmentHeader` per block; `calculateSerializedSize` mirrors that layout. `hasColumnInfo()` is driven by `LF_HaveColumns`.
- Dependencies / integration / risks: tied to `DebugChecksumsSubsection` via `mapChecksumOffset(FileName)` and to `BinaryStreamReader/Writer` for wire format I/O. Writer-side invariants rely on asserts (`Lines.size()==Columns.size()` when columns exist), so malformed builder usage is mostly debug-checked rather than runtime-checked. Constructor accepts `DebugStringTableSubsection &Strings` but this implementation only stores `Checksums`, so string-table coupling is not visible here.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugStringTableSubsection.cpp`
- Purpose: owns or references the CodeView string table subsection. The ref class is a thin view over raw bytes; the writable class deduplicates strings and assigns offsets.
- Important symbols: `DebugStringTableSubsectionRef::getString` seeks to an offset and reads a NUL-terminated string; `insert` interns strings in `StringToId` and `IdToString`, with `StringSize` including the mandatory leading empty string and each trailing `\0`; `commit` writes an initial empty C string, then seeks to each assigned offset and writes the interned text.
- Dependencies / integration / risks: used by other debug subsections and dumpers as the source of stable string offsets. Correctness depends on offset bookkeeping staying consistent with `StringSize`; lookup helpers use `assert` rather than recoverable errors, so callers must only request previously inserted IDs/strings.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugSubsection.cpp`
- Purpose: out-of-line virtual destructor definitions for `DebugSubsectionRef` and `DebugSubsection`.
- Integration note: this is ABI/linkage glue so headers can declare polymorphic bases without forcing every TU to emit vtables/destructors.
- Risk/study note: no logic here; relevant only when tracing ownership/lifetime of subsection implementations.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugSubsectionRecord.cpp`
- Purpose: wraps one serialized CodeView debug subsection record and provides a builder that can emit either an owned `DebugSubsection` object or preexisting raw record data.
- Important symbols: `DebugSubsectionRecord::initialize` reads `DebugSubsectionHeader`, extracts `Kind`, and slices `Header->Length` bytes as the record body; `calculateSerializedLength` pads subsection payloads to 4 bytes; `commit` writes the header, serializes subsection data or copies raw bytes, then `padToAlignment(4)`.
- Dependencies / integration / risks: depends on `alignOf(Container)` from `CodeViewContainer`, but note the subtle split between header `Length` (container alignment) and overall builder length/padding (always 4-byte aligned). Misunderstanding that distinction is a likely source of malformed subsection streams.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugSubsectionVisitor.cpp`
- Purpose: central dispatcher from `DebugSubsectionRecord` kind to a typed subsection ref and the corresponding `DebugSubsectionVisitor` callback.
- Important symbols: `visitDebugSubsection` switches on `R.kind()`, initializes the specific ref type from a `BinaryStreamReader`, and forwards shared `StringsAndChecksumsRef` state where needed; unknown kinds become `DebugUnknownSubsectionRef`.
- Dependencies / integration / risks: this is the integration hub for all supported subsection kinds (`Lines`, `FileChecksums`, `InlineeLines`, imports/exports, symbols, string table, frame data, COFF symbol RVAs). New subsection kinds require changes here or they silently fall into `visitUnknown`.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugSymbolRVASubsection.cpp`
- Purpose: reads and writes the `CoffSymbolRVA` subsection as a flat array of `uint32_t` RVAs.
- Important symbols: `DebugSymbolRVASubsectionRef::initialize` consumes all remaining bytes as `RVAs`; writable `commit` and `calculateSerializedSize` are direct array serialization helpers.
- Dependencies / integration / risks: assumes payload length is an integral multiple of 4; any trailing garbage would be truncated by integer division in `bytesRemaining() / sizeof(uint32_t)` rather than explicitly rejected here.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugSymbolsSubsection.cpp`
- Purpose: handles the `Symbols` subsection as a sequence of already-formed `CVSymbol` records.
- Important symbols: `DebugSymbolsSubsectionRef::initialize` reads all bytes into `Records`; writable `addSymbol` appends a `CVSymbol` and accumulates serialized `Length`; `commit` writes `Record.RecordData` for each symbol.
- Dependencies / integration / risks: correctness depends on every `CVSymbol` already carrying valid serialized bytes and lengths. No reserialization or validation happens here, so bad symbols propagate unchanged.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/EnumTables.cpp`
- Purpose: defines static enum-to-name tables for a large part of the CodeView surface and exposes them through `get*Names()` helpers used by dumpers/printers.
- Important symbols: macro-generated tables for `SymbolKind`, `TypeLeafKind`, register names by CPU, source languages, symbol/type flags, CPU types, subsection kinds, calling conventions, pointer kinds, etc. `getRegisterNames(CPUType)` special-cases `ARMNT` and `ARM64`, defaulting to x86.
- Dependencies / integration / risks: tables are sourced from `.def` files and manual lists, then fed to `ScopedPrinter`/diagnostics. The main maintenance risk is enum drift: new enum members need table updates or output becomes incomplete or misleading.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/Formatters.cpp`
- Purpose: formats CodeView GUIDs into Microsoft-style uppercase text form `{8-4-4-4-12}`.
- Important symbols: `GuidAdapter` wraps raw 16-byte data; `format` reinterprets the bytes as a mixed-endian `MSGuid` struct (`ulittle32_t`, `ulittle16_t`, `ubig64_t`) and prints uppercase hex with fixed widths; `operator<<` for `GUID` delegates to the adapter.
- Dependencies / integration / risks: depends on LLVM endian wrapper types to match GUID field endianness. It assumes exactly 16 bytes and uses `reinterpret_cast`, so upstream validation of GUID length and layout matters.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/GlobalTypeTableBuilder.cpp`
- Purpose: builds a deduplicated global-hash-based CodeView type table, storing stable record bytes plus precomputed `GloballyHashedType` values.
- Important symbols: `nextTypeIndex`, `getFirst/getNext`, `contains`, `records`, `hashes`, and `reset` provide collection behavior; `insertRecordBytes` computes a global hash using prior hashes; `insertRecord(ContinuationRecordBuilder&)` handles split records; `replaceType` swaps an existing slot if a duplicate is not already present.
- Dependencies / integration / risks: integrates with `GloballyHashedType::hashType`, `BumpPtrAllocator`, and continuation record handling. Record sizes must be `< UINT32_MAX` and 4-byte aligned; those are enforced with asserts, not recoverable errors. `getTypeName` is unimplemented, so this builder is for storage/merging, not naming.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/LazyRandomTypeCollection.cpp`
- Purpose: provides random access to a type stream with lazy parsing and optional partial-offset acceleration, materializing `CVType` records only when a `TypeIndex` is requested.
- Important symbols: `reset` loads a `CVTypeArray` view and clears cached records; `getType/getTypeOrError/tryGetType/getOffsetOfType` all funnel through `ensureTypeExists`; `visitRangeForType`, `fullScanForType`, and `visitRange` populate `Records`; `getTypeName` memoizes names via `computeTypeName`.
- Dependencies / integration / risks: depends on `CVTypeArray`, `BinaryStreamReader`, `PartialOffsetArray`, and `RecordName.cpp`. Error handling is mixed: internal helper `error(Error&&)` asserts in debug builds and consumes errors otherwise, so some failure paths intentionally degrade to empty/unknown results. `ArrayRef<uint8_t>` and `StringRef` constructors do not themselves parse data; callers must invoke `reset` before use.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/Line.cpp`
- Purpose: packs logical line information into CodeView’s bitfield-style `LineInfo::LineData`.
- Important symbols: `LineInfo::LineInfo(StartLine, EndLine, IsStatement)` stores masked start line, encodes `EndLine - StartLine` into the delta field, and sets `StatementFlag` when applicable.
- Risks/study note: there is no bounds check on `EndLine - StartLine` versus field width; overflow is masked away by `EndLineDeltaMask`, so malformed inputs could silently truncate.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/MergingTypeTableBuilder.cpp`
- Purpose: builds a locally hashed deduplicated type table, using record-content hashes plus byte equality rather than cross-stream global hashes.
- Important symbols: similar collection API to `GlobalTypeTableBuilder`; `insertRecordAs` hashes the record, interns a stable copy into `SeenRecords`, and updates the caller’s `ArrayRef` to stable storage; `insertRecordBytes`, `insertRecord`, and `replaceType` provide insertion/update paths.
- Dependencies / integration / risks: relies on `LocallyHashedType`, `hash_value`, `BumpPtrAllocator`, and 4-byte-aligned record storage. Unlike the global builder, it does not retain a separate hash array. `getTypeName` is also unimplemented.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/RecordName.cpp`
- Purpose: computes human-readable names for CodeView type records and extracts symbol names from serialized symbol records.
- Important symbols: `TypeNameComputer` is a `TypeVisitorCallbacks` implementation that synthesizes names for selected type kinds (`ArgList`, `StringList`, class/enum/union names, procedures, member functions, pointers, modifiers, etc.); `computeTypeName` runs the visitor and falls back to `"<unknown UDT>"` on failure. `getSymbolNameOffset` hardcodes name-field byte offsets for many `SymbolKind`s; `getSymbolName` uses those offsets, except `S_CONSTANT`, which requires full deserialization because of variable-length `APSInt`.
- Dependencies / integration / risks: depends heavily on stable record layout knowledge plus `visitTypeRecord`, `TypeCollection`, and `SymbolRecordMapping`. Many type kinds intentionally produce empty names, so callers must tolerate unknowns. The hardcoded symbol offsets are brittle if record layouts evolve.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/RecordSerialization.cpp`
- Purpose: low-level helpers for interpreting serialized CodeView leaf payloads, especially encoded numeric values and C strings.
- Important symbols: `getBytesAsCharacters`/`getBytesAsCString` reinterpret raw bytes as text; overloaded `consume` decodes `APSInt`, `uint32_t`, `int32_t`, and `StringRef` from `BinaryStreamReader` or `StringRef`; `consume_numeric` narrows encoded numeric leaves to unsigned 64-bit; `readSymbolFromStream` delegates to generic `readCVRecordFromStream<SymbolKind>`.
- Dependencies / integration / risks: central to type/symbol deserialization paths and numeric-leaf handling. Numeric decoding explicitly rejects signed or too-wide values in `consume_numeric`; unsupported leaf kinds return `corrupt_record`.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SimpleTypeSerializer.cpp`
- Purpose: serializes individual known CodeView type records into a reusable scratch buffer, including padding and record prefix fixups.
- Important symbols: `addPadding` emits `LF_PADn` bytes until 4-byte alignment; `SimpleTypeSerializer::serialize<T>` writes a dummy `RecordPrefix`, runs `TypeRecordMapping` visitor methods, pads, then backpatches `RecordKind` and `RecordLen`. Explicit template instantiations are generated from `CodeViewTypes.def`.
- Dependencies / integration / risks: depends on `TypeRecordMapping` for field layout, and on a fixed `MaxRecordLength` scratch buffer. `cantFail` is used throughout, so serialization failures are treated as impossible under expected invariants.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/StringsAndChecksums.cpp`
- Purpose: small state holder that tracks available string-table and file-checksum subsections for clients that need cross-subsection lookups.
- Important symbols: constructors support strings-only or strings-plus-checksums states; `initializeStrings` and `initializeChecksums` lazily parse a `DebugSubsectionRecord` into owned subsection refs; `setStrings`/`setChecksums` clone refs into owned storage; `reset*` clears state.
- Dependencies / integration / risks: used by subsection visitors/dumpers to resolve names and file paths. Initialization uses `consumeError` after `initialize`, so parse errors are dropped after assertions/contract checks; callers do not get recoverable failure here.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolDumper.cpp`
- Purpose: pretty-printer for CodeView symbol streams. It combines deserialization with structured textual output via `ScopedPrinter`, while optionally using relocation/file/string-table delegates.
- Important symbols: private `CVSymbolDumperImpl` implements `SymbolVisitorCallbacks` for many `SymbolKind`s, printing fields, enum names, flags, type indices, local variable ranges/gaps, inline-site annotations, and linkage names. `visitSymbolBegin/End` wrap each record; `CompilationCPUType` is updated by compile symbols and reused for register-name decoding; `InFunctionScope` detects nested `ProcSym` misuse.
- Dependencies / integration / risks: integrates `SymbolDeserializer`, `SymbolVisitorCallbackPipeline`, `EnumTables`, `TypeCollection`, `DebugStringTableSubsectionRef`, and an optional `SymbolDumpDelegate`. Two notable risk areas are hard failure on malformed state (`ProcSym` inside function scope) and string-table lookups for defrange programs, which convert missing offsets into `CodeViewError`.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolRecordHelpers.cpp`
- Purpose: convenience helpers for scoped symbol records: deserialize specific opener kinds, read parent/end offsets, and slice symbol arrays to a scope.
- Important symbols: `createRecord<RecordT>` deserializes a `CVSymbol` into a concrete record with `cantFail`; `getScopeEndOffset`/`getScopeParentOffset` switch over scope-opening kinds (`PROC`, `BLOCK32`, `THUNK32`, `INLINESITE`); `limitSymbolArrayToScope` finds opener and closer offsets and returns `Symbols.substream(...)`.
- Dependencies / integration / risks: assumes `symbolOpensScope` and the serialized records are valid. Because deserialization uses `cantFail`, corrupt symbols become fatal rather than recoverable.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolRecordMapping.cpp`
- Purpose: authoritative symbol-field serialization/deserialization map between concrete symbol record structs and on-wire CodeView layout.
- Important symbols: `visitSymbolBegin/End` bound record size and align to container rules; each `visitKnownRecord` maps fields in exact serialized order using `CodeViewRecordIO` helpers (`mapInteger`, `mapEnum`, `mapStringZ`, `mapVectorTail`, `mapByteVectorTail`, etc.). `decodeFramePtrReg` and `encodeFramePtrReg` translate compact frame-pointer encodings to `RegisterId` for x86/x64.
- Dependencies / integration / risks: this file is central ABI knowledge for symbol records. It includes reserved/padding fields that must stay byte-accurate. ARM/AArch64 frame-pointer encoding is still marked FIXME, so non-x86/x64 support is incomplete in these helpers.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolSerializer.cpp`
- Purpose: serializes one `CVSymbol` record into stable allocator-backed storage using `SymbolRecordMapping`.
- Important symbols: constructor wires a `BinaryByteStream`, `BinaryStreamWriter`, and `SymbolRecordMapping`; `visitSymbolBegin` writes the record prefix, remembers the current kind, and delegates body mapping; `visitSymbolEnd` finalizes alignment, backpatches the 16-bit record length, copies bytes into `BumpPtrAllocator` storage, and updates `Record.RecordData`.
- Dependencies / integration / risks: depends on `writeRecordPrefix` and mapping correctness. Length is stored as `RecordEnd - 2`, matching CodeView prefix convention; oversized records beyond 16-bit length would be problematic, though not checked here.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeDumpVisitor.cpp`
- Purpose: structured dumper for CodeView type streams and field-list member subrecords.
- Important symbols: `visitTypeBegin/End` and `visitMemberBegin/End` print record headers and optional raw bytes; numerous `visitKnownRecord`/`visitKnownMember` overloads print typed fields, flags, names, counts, and referenced type/item indices; helper `printMemberAttributes` renders access/method metadata.
- Dependencies / integration / risks: depends on `TypeCollection`, `RecordSerialization`, and several local enum tables duplicated from `EnumTables.cpp`. As a dumper it is read-only, but duplicated enum tables mean maintenance must stay synchronized with the canonical ones.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeHashing.cpp`
- Purpose: implements local and global hashing for CodeView type records, enabling deduplication and stream merging.
- Important symbols: `DenseMapInfo` sentinels for `LocallyHashedType`/`GloballyHashedType`; `LocallyHashedType::hashType` hashes raw bytes; `GloballyHashedType::hashType` discovers embedded type/index references, hashes non-reference bytes directly, and hashes referenced records by their previously computed hashes using truncated 8-byte BLAKE3.
- Dependencies / integration / risks: depends on `discoverTypeIndices` and prior-hash arrays. If a record references an unhashed prior record, global hashing returns an empty hash sentinel and defers progress to the caller. That makes topological ordering or multi-pass handling important.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeIndex.cpp`
- Purpose: maps CodeView simple type indices to readable names and provides printer support for both simple and complex `TypeIndex` values.
- Important symbols: static `SimpleTypeNames` table stores canonical names with a trailing `*`; `TypeIndex::simpleTypeName` strips that `*` for direct types and keeps it for pointer modes, with a special case for `std::nullptr_t`; `printTypeIndex` prints both the numeric index and, when available, a resolved type name via `TypeCollection`.
- Dependencies / integration / risks: simple-type coverage is table-driven and incomplete values fall back to `"<unknown simple type>"`. `printTypeIndex` depends on a functioning `TypeCollection::getTypeName` for complex types.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeIndexDiscovery.cpp`
- Purpose: discovers type/index references embedded inside serialized CodeView type and symbol records without fully deserializing them.
- Important symbols: many small layout decoders (`handleFieldList`, `handleMethodOverloadList`, `handlePointer`, etc.) populate `TiReference {Kind, Offset, Count}` spans; overloaded `discoverTypeIndices` functions expose results as either reference metadata or resolved `TypeIndex` values for `CVType` or `CVSymbol`.
- Dependencies / integration / risks: this is performance-critical glue for hashing and merging, but it hardcodes many byte offsets and record layouts. Unknown symbol kinds return `false`; unsupported or layout-changed record kinds can silently reduce deduplication/remapping quality.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeRecordHelpers.cpp`
- Purpose: small utility layer for common record queries: forward-ref detection, modifier target lookup, and size estimation.
- Important symbols: `isUdtForwardRef` deserializes class/enum/union records and tests `ClassOptions::ForwardReference`; `getModifiedType` extracts the sole referenced type from an `LF_MODIFIER`; `getSizeInBytesForTypeIndex` covers simple-type and simple-pointer widths; `getSizeInBytesForTypeRecord` returns UDT declared size for classes/unions and raw record length otherwise.
- Dependencies / integration / risks: depends on `TypeDeserializer` and `TypeIndexDiscovery`. Size computation for non-simple/non-UDT records is intentionally approximate (`CVT.length()`), so callers should not treat it as a complete language-level object-size oracle.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeRecordMapping.cpp`
- Purpose: authoritative mapping between typed CodeView type/member records and their serialized byte layout, with optional streaming annotations for human-readable dumps.
- Important symbols: `visitTypeBegin/End` and `visitMemberBegin/End` manage record bounds and comments; `mapNameAndUniqueName` truncates oversized names and replaces them with MD5-derived hashes when needed to stay within record-length constraints; `visitKnownRecord`/`visitKnownMember` implementations cover modifiers, procedures, pointers, arrays, UDTs, VFTables, source-line records, field/method lists, precompiled-header records, and more.
- Dependencies / integration / risks: depends on `CodeViewRecordIO`, `EnumTables`, `RecordSerialization`, and exact ABI layout rules. This file contains several delicate behaviors: variable-length encoded integers, manual padding handling, hashed fallback names for long identifiers, and special cases for streaming vs reading/writing. Any layout drift here directly affects interoperability.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeStreamMerger.cpp`
- Purpose: merges CodeView type and item streams by remapping referenced indices, deduplicating records, and optionally using either local or global hashing.
- Important symbols: internal `TypeStreamMerger` maintains `IndexMap`, destination builders, temporary remap storage, `CurIndex`, second-pass state, and optional `PCHMergerInfo`. Entry points cover local/global hashing for type-only, id-only, or combined streams. Core flow is `doit -> remapAllTypes -> remapType -> remapIndices`; unresolved forward references produce `Untranslated` and trigger additional passes.
- Dependencies / integration / risks: integrates `TypeIndexDiscovery`, `TypeDeserializer`, `GlobalTypeTableBuilder`, `MergingTypeTableBuilder`, and PCH end-record handling (`LF_ENDPRECOMP`). Major subtleties: CodeView streams are assumed mostly topologically ordered, but MASM-style disorder is handled by repeated passes; if unresolved references stop decreasing, it reports a cycle/corrupt graph. Remapping failure returns empty data for that record in local-hash mode, so careful reading of `IndexMap` semantics matters.

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeTableCollection.cpp`
- Purpose: simple eager `TypeCollection` implementation backed by an `ArrayRef<ArrayRef<uint8_t>>` of serialized records.
- Important symbols: `getFirst/getNext/getType` provide sequential/random access; `getTypeName` memoizes names with `computeTypeName`; `size`/`capacity` proxy the underlying array.
- Dependencies / integration / risks: lighter-weight than `LazyRandomTypeCollection` because records are already split. `contains` uses `Index.toArrayIndex() <= size()`, which appears off by one for the last invalid index; callers that trust `contains` near the boundary merit scrutiny.

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/CMakeLists.txt`
- Purpose: build configuration for the `LLVMDebugInfoDWARF` component library.
- Important configuration: enumerates all DWARF source files in this library, adds header search roots under `llvm/DebugInfo/DWARF` and `llvm/DebugInfo`, and links against `BinaryFormat`, `DebugInfoDWARFLowLevel`, `Object`, `Support`, and `TargetParser`.
- Integration note: this file shows `DWARFAbbreviationDeclaration.cpp` belongs to the main DWARF component, with `LowLevel` split into a subdirectory/library dependency.

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFAbbreviationDeclaration.cpp`
- Purpose: parses, stores, queries, and dumps one DWARF abbreviation declaration from `.debug_abbrev`.
- Important symbols: `extract` reads abbreviation code/tag/children flag and a terminated sequence of `(Attribute, Form)` pairs, handling `DW_FORM_implicit_const` specially and tracking whether all attributes have fixed size via `FixedAttributeSize`; `findAttributeIndex`, `getAttributeOffsetFromIndex`, `getAttributeValueFromOffset`, and `getAttributeValue` support direct attribute lookup within a DIE; `dump` prints the declaration.
- Dependencies / integration / risks: depends on DWARF form utilities (`dwarf::getFixedFormByteSize`, `DWARFFormValue::skipValue/extractValue`) and `DWARFUnit` form parameters. Error handling is substantive here: null tags, mismatched attr/form terminators, or unterminated lists become `GenericBinaryError`. Fixed-size optimization is conservative and correctly cleared for variable-size forms.
