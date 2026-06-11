## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOReader.cpp`
- Purpose: deserializes `object::MachOObjectFile` into the mutable `objcopy::macho::Object` model used by Mach-O objcopy.
- Important symbols: `constructSectionCommon` normalizes 32/64-bit section headers; `extractSections` copies section metadata/content/relocations with endianness fixups; `readLoadCommands` records command indexes and payloads via `MachO.def`; `setSymbolInRelocationInfo` resolves relocation targets; `readSwiftVersion` extracts Swift ABI metadata from `__objc_imageinfo`.
- Dependencies/integration: tightly coupled to `MachOObjectFile`, `MachOObject.h`, load-command unions, dyld opcode accessors, and relocation helpers; `create()` is the read pipeline feeding later layout/writer stages.
- Risks/study notes: many integrity checks are `assert`-only (`n_strx`, relocation section index, relocation count), so malformed input may crash in assertions rather than return structured errors; ARM addend relocation support is explicitly incomplete; linkedit blobs are mostly copied opaquely, so higher-level validation is minimal.

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOReader.h`
- Purpose: declares the Mach-O reader abstraction and the concrete `MachOReader`.
- Important symbols: abstract `Reader::create()`, `MachOReader` private staged readers (`readHeader`, `readLoadCommands`, `readLinkData`, etc.), and stored `const object::MachOObjectFile &MachOObj`.
- Dependencies/integration: depends on `MachOObject.h`, `llvm/Object/MachO.h`, and objcopy Mach-O public types; writer/layout code consume the populated `Object`.
- Risks/study notes: `readCodeSignature` is declared but not implemented/used in the visible `.cpp`, suggesting stale API surface or split responsibility with writer-side regeneration.

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOWriter.cpp`
- Purpose: serializes the mutable Mach-O `Object` back to bytes, including headers, sections, tables, dyld info, and regenerated code signatures.
- Important symbols: `totalSize()` finds the output extent from load commands/sections/linkedit records; `writeLoadCommands()` mirrors `MachO.def`-based command copying; `writeSections()` rewrites content and relocations, re-encoding symbol/section references; `writeCodeSignatureData()` rebuilds an ad hoc SHA-256 code signature blob and hashes the already-written image; `writeTail()` orders tail-region emitters by file offset.
- Dependencies/integration: relies on `MachOLayoutBuilder` to assign offsets and string-table state, `WritableMemoryBuffer` as staging storage, `SHA256`, Mach-O endian swap helpers, and `raw_ostream` for final emission.
- Risks/study notes: correctness depends on `finalize()/layout()` being run first; many invariants are `assert`-based (sizes, offsets, command sizes); section writer does not write 64-bit `reserved3` in `writeSectionInLoadCommand`, so compatibility depends on `StructType`/caller expectations elsewhere; code-signature regeneration must stay in sync with LLD behavior and is host-special-cased with `msync` on Apple.

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOWriter.h`
- Purpose: declares the Mach-O writer and its staged emission helpers.
- Important symbols: constructor captures `Object`, output traits (`Is64Bit`, `IsLittleEndian`, `PageSize`, `OutputFileName`), `MachOLayoutBuilder`, and the `write()/finalize()/totalSize()` API.
- Dependencies/integration: sits between transformed Mach-O objects and output streams; layout builder is embedded, so layout and write are intentionally coupled.
- Risks/study notes: `strTableSize()` is declared but not defined in the visible implementation, implying dead declaration or omitted source elsewhere.

## `sources/llvm-project/llvm/lib/ObjCopy/ObjCopy.cpp`
- Purpose: top-level format dispatcher for `objcopy::executeObjcopyOnBinary`.
- Important symbols: chained `dyn_cast` dispatch to ELF, COFF, Mach-O, Mach-O universal, Wasm, XCOFF, and DXContainer handlers; per-format config extraction through `MultiFormatConfig`.
- Dependencies/integration: central bridge between generic `object::Binary` parsing and format-specific objcopy backends.
- Risks/study notes: unsupported formats fail with `invalid_file_type`; all behavior beyond dispatch is delegated, so config/type mismatches surface here first.

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFObjcopy.cpp`
- Purpose: minimal XCOFF objcopy pipeline wrapper.
- Important symbols: `handleArgs` currently no-ops; `executeObjcopyOnBinary` performs read-transform-write with file-context error wrapping.
- Dependencies/integration: uses `XCOFFReader`, `XCOFFWriter`, `CommonConfig`, and `XCOFFConfig`.
- Risks/study notes: visible implementation supports round-tripping only; no XCOFF-specific transformations are implemented here yet.

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFObject.h`
- Purpose: defines the in-memory XCOFF objcopy model.
- Important symbols: `Section` stores raw `XCOFFSectionHeader32`, contents, and `XCOFFRelocation32` vector; `Symbol` stores raw `XCOFFSymbolEntry32` plus opaque auxiliary-entry bytes; `Object` aggregates file header, optional header, sections, symbols, and string table.
- Dependencies/integration: mirrors `XCOFFObjectFile` data closely, enabling largely opaque read/write behavior.
- Risks/study notes: model is 32-bit-centric and intentionally unparsed at fine granularity, which simplifies round-trip preservation but limits semantic edits.

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFReader.cpp`
- Purpose: reads 32-bit XCOFF files into the objcopy `Object`.
- Important symbols: `readSections` copies headers, section contents, and relocation arrays; `readSymbols` copies symbol entries and raw auxiliary bytes; `create()` rejects 64-bit XCOFF, reads headers, reserves vectors, and captures the string table.
- Dependencies/integration: depends on `XCOFFObjectFile` section/symbol iteration helpers and raw data accessors.
- Risks/study notes: 64-bit XCOFF is explicitly unsupported; auxiliary symbols remain opaque blobs, so semantic validation/editability is deferred.

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFReader.h`
- Purpose: declares the XCOFF reader.
- Important symbols: `XCOFFReader::create()`, private `readSections/readSymbols`, and stored `const XCOFFObjectFile &XCOFFObj`.
- Dependencies/integration: simple adapter from `XCOFFObjectFile` to `objcopy::xcoff::Object`.
- Risks/study notes: API surface reflects the limited feature set; no polymorphic reader hierarchy is used here unlike Mach-O/Wasm.

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFWriter.cpp`
- Purpose: writes the XCOFF objcopy model back to bytes.
- Important symbols: `finalizeHeaders/finalizeSections/finalizeSymbolStringTable` compute total file size from existing offsets/counts; `writeHeaders`, `writeSections`, and `writeSymbolStringTable` memcpy raw structures into a new buffer.
- Dependencies/integration: assumes `Obj` already contains coherent file offsets and counts; uses `WritableMemoryBuffer` and `raw_ostream`.
- Risks/study notes: almost no recomputation of structural metadata occurs; if header offsets/counts are stale, output will be malformed. Endianness conversion is absent because XCOFF data is written as stored.

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFWriter.h`
- Purpose: declares the XCOFF writer.
- Important symbols: `write()`, staging buffer `Buf`, `FileSize`, and internal finalize/write phases.
- Dependencies/integration: thin serializer over the raw `Object` model.
- Risks/study notes: writer assumes exclusive ownership of final layout decisions already embedded in `Object`; there is no separate layout builder.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObjcopy.cpp`
- Purpose: implements Wasm objcopy argument handling for section dump/remove/add and dispatches read/write.
- Important symbols: `isDebugSection`, `isEngineInterpretedSection`, `dumpSectionToFile`, `removeSections`, `handleArgs`, and `executeObjcopyOnBinary`.
- Dependencies/integration: uses generic `CommonConfig`, Wasm-specific `Object`, `Reader`, and `Writer`; section-selection logic maps common objcopy flags into Wasm behavior.
- Risks/study notes: only a narrow subset of objcopy features is supported; section policies differ for relocatable objects because true removal may invalidate symbol/relocation references.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObject.cpp`
- Purpose: implements mutable Wasm object helpers.
- Important symbols: `addSectionWithOwnedContents` preserves backing storage for newly added sections; `removeSections` either erases sections or tombstones them as empty custom sections for relocatable objects.
- Dependencies/integration: supports `WasmObjcopy.cpp` transformations and preserves `StringRef`/`ArrayRef` lifetime through `OwnedContents`.
- Risks/study notes: relocatable-object removal is intentionally lossy but conservative; renamed `.objcopy.removed` sections may still affect downstream tooling expectations.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObject.h`
- Purpose: defines the in-memory Wasm objcopy model.
- Important symbols: `Section` stores raw section type, optional original size-encoding length, name, and opaque contents; `Object` stores header, section list, relocatable flag, and owned buffers.
- Dependencies/integration: model is intentionally shallow and section-oriented, matching current limited mutation capabilities.
- Risks/study notes: known vs custom sections are mostly not distinguished semantically, so operations are coarse-grained.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmReader.cpp`
- Purpose: reads a `WasmObjectFile` into the objcopy Wasm `Object`.
- Important symbols: `Reader::create()` copies the module header, relocatable flag, and each `WasmSection`; known sections get canonical names via `sectionTypeToString`.
- Dependencies/integration: depends on `object::WasmObjectFile` parser structures and feeds the generic Wasm mutation pipeline.
- Risks/study notes: section contents are kept opaque; preserving `HeaderSecSizeEncodingLen` is important for stable-size rewrites later.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmReader.h`
- Purpose: declares the Wasm reader.
- Important symbols: `Reader::create()` and stored `const object::WasmObjectFile &WasmObj`.
- Dependencies/integration: minimal adapter from parsed Wasm binary to mutable objcopy object.
- Risks/study notes: no staged sub-readers because the object model is intentionally simple.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmWriter.cpp`
- Purpose: writes the Wasm objcopy model back to a module stream.
- Important symbols: `createSectionHeader` rebuilds section ID + ULEB size + optional custom-section name while preserving original size-encoding length when available; `finalize` precomputes total size and headers; `write` emits file magic/version and concatenated section headers plus raw contents.
- Dependencies/integration: uses Wasm constants, ULEB encoders, and `raw_ostream`.
- Risks/study notes: output stability depends on preserving `HeaderSecSizeEncodingLen`; section contents are written verbatim, so higher-level consistency is not revalidated.

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmWriter.h`
- Purpose: declares the Wasm writer.
- Important symbols: `SectionHeader` alias, `createSectionHeader`, `finalize`, and `write`.
- Dependencies/integration: companion to the shallow Wasm object model; no extra layout structure is needed.
- Risks/study notes: comments document exact Wasm section header encoding rules and are the best guide to expected serializer behavior.

## `sources/llvm-project/llvm/lib/Object/Archive.cpp`
- Purpose: full archive parser for GNU/BSD/COFF/Darwin/AIX big/zOS archives, including member iteration, symbol-table interpretation, thin-archive support, and special-member handling.
- Important symbols: header classes (`ArchiveMemberHeader`, `BigArchiveMemberHeader`, `ZOSArchiveMemberHeader`), `Archive::Child`, `Archive::Symbol`, `Archive::create`, format-detection logic in `Archive` constructor, AIX/zOS specializations, and helpers for numeric-field parsing and malformed-input errors.
- Dependencies/integration: central object-layer primitive used by `createBinary`, archive writer round-trips, COFF import libraries, and tools that inspect archive members or symbol tables.
- Risks/study notes: this file is format-dense and branch-heavy; correctness depends on many per-format offsets/terminators/endianness rules. Error handling is generally strong, but the code mixes parsing, format detection, and member traversal, so tracing one archive family at a time is the practical study approach.

## `sources/llvm-project/llvm/lib/Object/ArchiveWriter.cpp`
- Purpose: emits archives across GNU/BSD/Darwin/COFF/AIX big/thin variants, including symbol tables, string tables, member headers, COFF EC symbol maps, and large-archive fallback logic.
- Important symbols: `NewArchiveMember`, member/header printers, symbol-table size calculators, `computeMemberData`, `writeSymbolTable`, `writeSymbolMap`, `writeECSymbols`, `writeArchiveToStream`, and top-level `writeArchive`/`writeArchiveToBuffer`.
- Dependencies/integration: depends on `SymbolicFile` introspection to build archive indices, path utilities for thin archives, object-format detection, and `Archive` format enums.
- Risks/study notes: this is one of the densest ABI-sensitive writers in the subset. Key subtleties are Darwin deterministic timestamp uniquing, automatic GNU64/DARWIN64 promotion when offsets exceed 32-bit range, AIX shared-object alignment, and COFF ARM64EC dual-map handling.

## `sources/llvm-project/llvm/lib/Object/BBAddrMap.cpp`
- Purpose: decodes basic-block address map payloads plus optional PGO analysis metadata.
- Important symbols: `readULEB128As` bounds-checks ULEB values into specific unsigned types; `decodeBBAddrMapPayload` parses versioned feature flags, BB ranges, block entries, callsite offsets, hashes, and optional PGO successor/frequency data.
- Dependencies/integration: uses `DataExtractor`, `AddressExtractor`, `BBAddrMap` feature decoding, `PGOAnalysisMap`, and structured LLVM `Error` composition.
- Risks/study notes: version/feature compatibility is enforced explicitly; decoding is stateful and cumulative (`PrevBBEndOffset`, delta-encoded callsite ends), so off-by-one or width mistakes would corrupt later entries. Good file for studying LLVM’s defensive binary metadata parsing style.

## `sources/llvm-project/llvm/lib/Object/Binary.cpp`
- Purpose: factory for creating the right `object::Binary` subclass from magic bytes or a path.
- Important symbols: `createBinary(MemoryBufferRef, ...)` magic switch dispatching to `Archive`, `ObjectFile::createSymbolicFile`, `MachOUniversalBinary`, `WindowsResource`, `OffloadBinary`, `MinidumpFile`, and `TapiUniversal`; overload that opens a file and returns `OwningBinary`.
- Dependencies/integration: foundational entry point for object-layer consumers, including objcopy dispatch and archive member materialization.
- Risks/study notes: unsupported or ambiguous magic returns `invalid_file_type`; offload bundles and PDBs are intentionally excluded from the generic `Binary` path in this visible implementation.

## `sources/llvm-project/llvm/lib/Object/BuildID.cpp`
- Purpose: extracts ELF GNU build IDs, parses build-ID hex strings, and locates external debug files via `.build-id` directory conventions.
- Important symbols: internal templated `getBuildID(const ELFFile<ELFT>&)`, public `parseBuildID`, `getBuildID(const ObjectFile *)`, and `BuildIDFetcher::fetch`.
- Dependencies/integration: limited to ELF object files, filesystem/path utilities, and debug-file directory search policy.
- Risks/study notes: note parsing silently consumes note-iteration/program-header errors and returns empty IDs; fetch logic only implements filesystem probing, not remote fetching or non-ELF schemes.

## `sources/llvm-project/llvm/lib/Object/CMakeLists.txt`
- Purpose: declares the `LLVMObject` component library build.
- Important symbols/configuration: source list includes archive/object/parsing/writer files for many binary formats; `ADDITIONAL_HEADER_DIRS` exposes `llvm/Object`; `DEPENDS` includes generated intrinsics and VCS revision; `LINK_COMPONENTS` pulls in `BitReader`, `Core`, `MC`, `IRReader`, `BinaryFormat`, `MCParser`, `Support`, `TargetParser`, and `TextAPI`.
- Dependencies/integration: build-level map of what constitutes the object library and which LLVM subsystems it links against.
- Risks/study notes: useful for scoping transitive dependencies; if a source is missing here it will not participate in the component build.

## `sources/llvm-project/llvm/lib/Object/COFFImportFile.cpp`
- Purpose: implements COFF short import-file inspection plus construction of import-library members and final `.lib` archives.
- Important symbols: `COFFImportFile::getFileFormatName/getExportName/printSymbolName`; `ObjectFactory` methods creating import descriptor, null descriptor, null thunk, short import, and weak extern objects; `writeImportLibrary` orchestrates exports, ARM64EC dual-mode handling, and archive emission.
- Dependencies/integration: bridges COFF import semantics, archive writing, symbol mangling/demangling helpers, and PE/COFF ABI structs.
- Risks/study notes: highly ABI-sensitive layout code built from raw structs and string tables; ARM64EC logic is especially intricate because it mixes native and EC import entries, export-as naming, and weak aliases.

## `sources/llvm-project/llvm/lib/Object/COFFModuleDefinition.cpp`
- Purpose: lexer/parser for Windows `.def` module-definition files, producing `COFFModuleDefinition`.
- Important symbols: `Lexer`, `Parser`, token `Kind`, `isDecorated`, `parseExport`, `parseNumbers`, `parseName`, `parseVersion`, and public `parseCOFFModuleDefinition`.
- Dependencies/integration: feeds import-library generation and export processing by turning DEF syntax into `COFFShortExport`/module metadata.
- Risks/study notes: parsing is intentionally lightweight and directive-driven, with many semantics encoded inline. Decoration/underscore policy is architecture- and MinGW-dependent, so i386 cases deserve careful study when debugging symbol-name mismatches.
