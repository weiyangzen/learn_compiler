## `sources/llvm-project/llvm/include/llvm/Object/MachO.h`
- Purpose: declares LLVM’s Mach-O `ObjectFile` implementation plus Mach-O-specific iterators/parsers for exports, rebases, binds, chained fixups, load commands, relocations, data-in-code, and dyld metadata.
- Important symbols: `MachOObjectFile`, lightweight refs like `DiceRef`, iterator-state classes `ExportEntry`, `MachORebaseEntry`, `MachOBindEntry`, `MachOAbstractFixupEntry`, `MachOChainedFixupEntry`, validation helper `BindRebaseSegInfo`, and chained-fixup support structs `ChainedFixupTarget` / `ChainedFixupsSegment`.
- Dependencies/integration: builds on `ObjectFile`/`SymbolicFile`, `llvm/BinaryFormat/MachO.h`, `Triple`, `SubtargetFeatures`, and `MemoryBufferRef`; exposes many Mach-O-only accessors so higher-level tools can inspect dyld info, exports tries, chained fixups, build version metadata, and section/segment layout.
- Risks/study notes: this API is pointer-heavy and stateful; many iterators decode compressed opcode/trie formats incrementally and depend on `Error*` side channels, so malformed input handling and lifetime of mapped bytes are central. Study the relationships between `DataRefImpl`, load-command parsing, and bind/rebase validation first.

## `sources/llvm-project/llvm/include/llvm/Object/MachOUniversal.h`
- Purpose: models Mach-O fat/universal binaries as a `Binary` containing multiple architecture slices.
- Important symbols: `MachOUniversalBinary`, nested `ObjectForArch`, `object_iterator`, `MaxSectionAlignment`, and slice materializers `getAsObjectFile`, `getAsIRObject`, `getAsArchive`.
- Dependencies/integration: depends on Mach-O fat headers from `BinaryFormat/MachO.h`, reuses `MachOObjectFile::getArchTriple`, and bridges one container format to several payload kinds (`MachOObjectFile`, `IRObjectFile`, `Archive`).
- Risks/study notes: 32-bit vs 64-bit fat-header handling is split in accessors; offset/size/alignment correctness is critical because this layer is the trust boundary before constructing child binaries.

## `sources/llvm-project/llvm/include/llvm/Object/MachOUniversalWriter.h`
- Purpose: declares writing support for universal/fat Mach-O binaries.
- Important symbols: `Slice` abstraction over one embedded binary, constructors for `MachOObjectFile`, `Archive`, and `IRObjectFile`, sort order via `operator<`, `FatHeaderType`, `writeUniversalBinary`, `writeUniversalBinaryToStream`.
- Dependencies/integration: uses Mach-O CPU/arch constants and LLVM binary classes; intended as the inverse of `MachOUniversalBinary`, with `Slice` carrying enough architecture/alignment metadata to lay out a correct fat file.
- Risks/study notes: alignment and slice ordering are ABI-relevant; note the explicit arm64-family ordering rule for `lipo` compatibility and the fact that pre-specified archive metadata can bypass inference.

## `sources/llvm-project/llvm/include/llvm/Object/Minidump.h`
- Purpose: provides structured read access to minidump files, streams, lists, strings, exception records, and memory descriptors.
- Important symbols: `MinidumpFile`, `MemoryInfoIterator`, fallible `Memory64Iterator`, `ExceptionStreamsIterator`, templated helpers `getStream`, `getListStream`, `getDataSliceAs`.
- Dependencies/integration: built on `Binary`, `BinaryFormat/Minidump.h`, `DenseMap`, `fallible_iterator`; exposes raw stream access plus typed stream decoding for consumers such as debuggers or dump-inspection tools.
- Risks/study notes: parsing is intentionally shallow for many stream bodies; APIs guarantee size/readability more than semantic validity. Watch for EOF/overflow checks, UTF-16 string decoding, and special padding logic in list streams.

## `sources/llvm-project/llvm/include/llvm/Object/ModuleSymbolTable.h`
- Purpose: builds a symbol table from in-memory LLVM IR modules for LTO-style workflows that need `GlobalValue`-level symbol access.
- Important symbols: `ModuleSymbolTable`, `Symbol` as `PointerUnion<GlobalValue *, AsmSymbol *>`, bump-allocated `AsmSymbol`, `addModule`, `printSymbolName`, `getSymbolFlags`, `CollectAsmSymbols`, `CollectAsmSymvers`.
- Dependencies/integration: depends on LLVM IR (`Module`, `GlobalValue`, `Mangler`) and object-layer symbol flags; bridges IR symbols into the object/symbolic abstraction without requiring a serialized object file.
- Risks/study notes: inline asm is a first-class input path here, so symbol completeness depends on asm parsing as well as IR traversal. Pay attention to ownership: asm symbols live in a bump allocator while globals are external IR objects.

## `sources/llvm-project/llvm/include/llvm/Object/ObjectFile.h`
- Purpose: defines the format-independent object-file interface and the standard value-type wrappers for sections, relocations, and symbols.
- Important symbols: `ObjectFile`, `SectionRef`, `RelocationRef`, `SymbolRef`, `symbol_iterator`, `section_iterator`, `SectionedAddress`, `SectionFilter`, factory methods like `createObjectFile` and format-specific constructors.
- Dependencies/integration: sits above `SymbolicFile` and below concrete formats like COFF/Mach-O/Wasm/XCOFF; most LLVM binary tooling will speak to this API rather than format-specific classes.
- Risks/study notes: `DataRefImpl`-backed refs assume stable backing storage and valid format-specific interpretation; many methods are pure virtual and correctness depends on subclasses preserving iterator and indexing invariants. This is the core abstraction to understand before reading any format backend.

## `sources/llvm-project/llvm/include/llvm/Object/OffloadBinary.h`
- Purpose: declares LLVM’s serialized offload-image wrapper format used to embed device images plus metadata into host binaries.
- Important symbols: enums `OffloadKind`, `ImageKind`, `OffloadEntryFlags`; `OffloadBinary::Header`, `Entry`, `StringEntry`/`StringEntryV1`, `OffloadingImage`, parser/writer APIs `extractHeader`, `create`, `write`; owning wrapper `OffloadFile`.
- Dependencies/integration: built on `Binary`, `MemoryBuffer`, and `MapVector<StringRef, StringRef>`; intended for linker/runtime extraction of embedded device code and for grouping binaries by `(triple, arch)`.
- Risks/study notes: versioned on-disk ABI matters here; v1 and v2+ differ structurally, and strings are reconstructed by pointer arithmetic into the serialized buffer. Compatibility logic and offset validation are the main areas to inspect in the implementation.

## `sources/llvm-project/llvm/include/llvm/Object/OffloadBundle.h`
- Purpose: declares the older/parallel “clang-offload-bundler” fat-bundle format, including optional compressed wrapper handling.
- Important symbols: `CompressedOffloadBundle` and `CompressedBundleHeader`, `OffloadBundleEntry`, `OffloadBundleFatBin`, `OffloadBundleURI`, extraction helpers such as `extractOffloadBundleFatBinary`, `extractCodeObject`, `extractOffloadBundleByURI`.
- Dependencies/integration: depends on `Binary`, `ObjectFile`, compression support, and `MemoryBuffer`; integrates with object files by extracting bundle payloads from sections or URIs.
- Risks/study notes: there are two layers of format here: compressed container and bundle table. URI parsing is manual and memory-URI support is intentionally missing. Compare this API against `OffloadBinary.h` to avoid conflating the two embedding schemes.

## `sources/llvm-project/llvm/include/llvm/Object/RelocationResolver.h`
- Purpose: exposes a uniform relocation-evaluation hook across object formats.
- Important symbols: function pointer typedefs `SupportsRelocation` and `RelocationResolver`, dispatcher `getRelocationResolver`, helper `resolveRelocation`.
- Dependencies/integration: works with `ObjectFile` and `RelocationRef`; lets generic tools ask for a format-specific relocation resolver without depending directly on COFF/ELF/Mach-O logic.
- Risks/study notes: the interface is intentionally low-level and lossy; callers must already know symbol value `S`, location contents `LocData`, and addend conventions. Correct addend semantics are format-specific and easy to misuse.

## `sources/llvm-project/llvm/include/llvm/Object/SFrameParser.h`
- Purpose: parses SFrame unwind data from a section and exposes FDE/FRE-level iteration.
- Important symbols: templated `SFrameParser<endianness>`, `FrameRowEntry`, fallible nested iterator `FallibleFREIterator`, `create`, `fdes`, `fres`, and offset accessors like `getCFAOffset` / `getRAOffset`.
- Dependencies/integration: depends on `BinaryFormat/SFrame.h`, `fallible_iterator`, `Error`, and explicit endianness; intended for consumers that need compact frame-unwind metadata outside DWARF.
- Risks/study notes: the parser is binary-layout-sensitive and makes ABI decisions such as `usesFixedRAOffset()` from the header ABI. Endianness templating and section-address-relative computations are the key concepts to trace in implementation.

## `sources/llvm-project/llvm/include/llvm/Object/StackMapParser.h`
- Purpose: header-only parser for LLVM stackmap version 3 sections.
- Important symbols: `StackMapParser<Endianness>` and its nested accessors `FunctionAccessor`, `ConstantAccessor`, `LocationAccessor`, `LiveOutAccessor`, `RecordAccessor`; `validateHeader`; iterator ranges over functions, constants, records, locations, and live-outs.
- Dependencies/integration: uses raw `ArrayRef<uint8_t>` plus endian helpers; no `ObjectFile` dependency beyond error creation in header validation, so it is a pure binary-section parser reusable across containers.
- Risks/study notes: parsing is offset-based and assumes the section is already in the latest supported format; only version 3 is accepted. Record sizing depends on alignment/padding rules, so offset arithmetic is the area most likely to break on malformed input.

## `sources/llvm-project/llvm/include/llvm/Object/SymbolSize.h`
- Purpose: declares helpers for computing symbol sizes from object-file symbol/address ordering.
- Important symbols: `SymEntry`, `compareAddress`, `computeSymbolSizes`.
- Dependencies/integration: thin utility layer on top of `ObjectFile`/`SymbolRef`; likely used by tools needing synthesized symbol extents when explicit size metadata is absent.
- Risks/study notes: computed sizes are heuristic and depend on section grouping/order, not intrinsic symbol metadata. Check implementation for section-end and duplicate-address behavior.

## `sources/llvm-project/llvm/include/llvm/Object/SymbolicFile.h`
- Purpose: defines the lighter-weight abstraction for files that only provide symbol access, without full section/relocation semantics.
- Important symbols: `DataRefImpl`, generic `content_iterator`, `BasicSymbolRef`, `SymbolicFile`, factories `createSymbolicFile`, and symbol flags enum `BasicSymbolRef::Flags`.
- Dependencies/integration: base class for `ObjectFile` and other symbol-bearing formats such as TAPI; `DataRefImpl` is the common opaque handle used throughout LLVM object APIs.
- Risks/study notes: `DataRefImpl` comparisons are raw bytewise comparisons of a union, so stability depends entirely on backend discipline. This file defines the iterator/ref idiom used nearly everywhere else in the object library.

## `sources/llvm-project/llvm/include/llvm/Object/TapiFile.h`
- Purpose: adapts a text-based Apple TAPI stub (`InterfaceFile`) into LLVM’s `SymbolicFile` API.
- Important symbols: `TapiFile`, internal `Symbol` record with prefix/name/flags/type, symbol iteration overrides, `getSymbolType`, `hasSegmentInfo`, `is64Bit`.
- Dependencies/integration: depends on `llvm/TextAPI/InterfaceFile.h` and Mach-O architecture enums; provides symbol-only access to `.tbd` content for clients that already understand `SymbolicFile`.
- Risks/study notes: this is not a full `ObjectFile`, so section/relocation expectations do not apply. The `hasSegmentInfo` gate ties behavior to TAPI file version, which is important for consumers expecting newer stub metadata.

## `sources/llvm-project/llvm/include/llvm/Object/TapiUniversal.h`
- Purpose: models a multi-architecture TAPI file as a `Binary` exposing per-arch `TapiFile` views.
- Important symbols: `TapiUniversal`, nested `ObjectForArch`, `object_iterator`, `Library` descriptor, `getAsObjectFile`, `getInterfaceFile`, `getNumberOfObjects`.
- Dependencies/integration: depends on text API parsing plus Mach-O architecture mapping helpers; conceptually parallels `MachOUniversalBinary` but for stub libraries rather than fat binary payloads.
- Risks/study notes: architecture list comes from parsed interface metadata, not from embedded binary slices. The optional `DocumentIdx` suggests multi-document or inlined-library structure that consumers may need to preserve.

## `sources/llvm-project/llvm/include/llvm/Object/Wasm.h`
- Purpose: declares LLVM’s WebAssembly `ObjectFile` implementation plus Wasm-specific symbol/section/container data structures.
- Important symbols: `WasmObjectFile`, `WasmSymbol`, `WasmSection`, `WasmSegment`, parsing entry points for core/custom sections, symbol/section/relocation overrides, and `WasmSectionOrderChecker`.
- Dependencies/integration: depends on `BinaryFormat/Wasm.h`, `MCSymbolWasm`, `ObjectFile`, `MemoryBuffer`; provides typed access to signatures, imports, tables, globals, tags, exports, relocations, debug names, linking metadata, and custom sections.
- Risks/study notes: the header shows large format surface area and many validity helpers (`isValid*`, `isDefined*`), signaling strict index discipline. Section-order validation is explicit and important because Wasm custom sections have semantic ordering constraints in LLVM’s parser.

## `sources/llvm-project/llvm/include/llvm/Object/WindowsMachineFlag.h`
- Purpose: utilities for implementing `/machine:` parsing and machine-to-architecture mapping in COFF/Windows tooling.
- Important symbols: `machineToStr`, `getMachineType`, and template `getMachineArchType`.
- Dependencies/integration: relies on COFF machine enums and `Triple::ArchType`; useful for linkers and object tools normalizing Windows machine specifiers.
- Risks/study notes: supported mappings are intentionally narrow for user-facing `/machine:` handling; unknown/other COFF machine values are not meant for `machineToStr`.

## `sources/llvm-project/llvm/include/llvm/Object/WindowsResource.h`
- Purpose: declares `.res` parsing, tree reconstruction, and COFF emission support for Windows resources.
- Important symbols: low-level headers `WinResHeaderPrefix`, `WinResIDs`, `WinResHeaderSuffix`; iterators/refs `ResourceEntryRef`; container `WindowsResource`; merger/parser `WindowsResourceParser` and nested `TreeNode`; writer `writeWindowsResourceCOFF`.
- Dependencies/integration: depends on COFF resource structures, LLVM byte-stream readers, UTF conversion, and `Binary`; bridges raw `.res` files and COFF resource sections, including duplicate handling and manifest cleanup.
- Risks/study notes: resource names/types may be IDs or UTF-16 strings, so parsing branches early. Duplicate-merging policy and MinGW-specific behavior are built into `WindowsResourceParser`, which makes this file important for resource-link compatibility.

## `sources/llvm-project/llvm/include/llvm/Object/XCOFFObjectFile.h`
- Purpose: declares LLVM’s XCOFF `ObjectFile` backend and a large set of XCOFF ABI structs, symbol/auxiliary entry wrappers, relocation helpers, loader-section readers, and traceback-table parsing.
- Important symbols: `XCOFFObjectFile`; file/aux/section header structs for 32/64-bit; loader-section structs; `XCOFFCsectAuxRef`; `XCOFFSymbolRef`; `xcoff_symbol_iterator`; `TBVectorExt`; `XCOFFTracebackTable`.
- Dependencies/integration: depends on `BinaryFormat/XCOFF.h`, endian wrappers, `ObjectFile`; exposes both generic object semantics and many XCOFF-only details such as csects, loader symbols, exception tables, string-table indirection, and traceback metadata.
- Risks/study notes: this is one of the densest ABI surfaces in the set. Many structs differ between 32- and 64-bit XCOFF with subtly different field layouts, and numerous APIs expose raw pointer arithmetic into mapped storage. Start by understanding symbol/aux-entry layout and section-number semantics.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/ArchiveYAML.h`
- Purpose: YAML schema declarations for archive files used by `yaml2obj`/`obj2yaml`.
- Important symbols: `ArchYAML::Archive`, nested `Child`, `Child::Field`, optional `Members` vs raw `Content`, mapping traits declarations.
- Dependencies/integration: depends on LLVM YAML traits and `yaml::BinaryRef`; models archive member headers as named fields with default/max-length metadata rather than direct `ar` structs.
- Risks/study notes: the schema permits either structured members or opaque binary content, which is useful for round-tripping intentionally malformed/test inputs. Field length constraints are encoded in the model, so validation logic matters.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/BBAddrMapYAML.h`
- Purpose: format-agnostic YAML schema for LLVM basic-block address map sections and associated PGO analysis maps.
- Important symbols: `BBAddrMapEntry`, nested `BBEntry` and `BBRangeEntry`, `PGOAnalysisMapEntry`, nested successor metadata, helper queries `getFunctionAddress` and `hasAnyCallsiteEndOffsets`.
- Dependencies/integration: designed for reuse by both ELF and COFF YAML frontends; uses YAML hex wrappers and optional vectors to express section contents.
- Risks/study notes: optional counts and optional entry vectors mean the schema can represent partially specified or emitter-computable content. Callsite/hash fields are version/feature-sensitive and worth checking in serializers.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/COFFYAML.h`
- Purpose: YAML schema for COFF/PE objects, including sections, symbols, relocations, optional headers, CodeView debug payloads, and structured section data.
- Important symbols: `COFFYAML::Object`, `PEHeader`, `Section`, `Symbol`, `Relocation`, `SectionDataEntry`; many `ScalarEnumerationTraits` / `MappingTraits`; helper bitwise operators for COFF enums.
- Dependencies/integration: ties together COFF binary structs, LLVM object COFF helpers, and CodeView YAML types; used by YAML conversion tools to construct or inspect COFF binaries with rich debug data.
- Risks/study notes: schema intentionally diverges from exact COFF layout to improve authoring, so mapping code is where binary correctness is enforced. Note relocation target disambiguation via optional direct symbol-table indices.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/CodeViewYAMLDebugSections.h`
- Purpose: YAML schema and conversion hooks for CodeView debug subsections (`.debug$S`-style data).
- Important symbols: `YAMLFrameData`, `YAMLCrossModuleImport`, `SourceLine*` structs, `SourceFileChecksumEntry`, `InlineeInfo`, wrapper `YAMLDebugSubsection`, converters `fromCodeViewSubection`, `toCodeViewSubsectionList`, `fromDebugS`, `initializeStringsAndChecksums`.
- Dependencies/integration: depends on CodeView subsection abstractions and strings/checksums tables; integrates with COFF YAML tooling for round-tripping PDB/CodeView-related section content.
- Risks/study notes: subsection payloads are polymorphic behind `shared_ptr<detail::YAMLSubsectionBase>`, so actual subtype mapping lives elsewhere. String/checksum table coordination is a key invariant for correct conversion.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/CodeViewYAMLSymbols.h`
- Purpose: YAML wrapper for CodeView symbol records.
- Important symbols: `CodeViewYAML::SymbolRecord`, polymorphic `detail::SymbolRecordBase`, converters `toCodeViewSymbol` and `fromCodeViewSymbol`.
- Dependencies/integration: depends on CodeView `SymbolRecord`/`CVSymbol` and YAML traits; pairs with the type/debug-section YAML files for full CodeView round-tripping.
- Risks/study notes: the real schema is hidden behind subtype registration in the implementation; this header mainly establishes the polymorphic conversion boundary.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/CodeViewYAMLTypeHashing.h`
- Purpose: YAML representation of CodeView `.debug$H` global type-hash sections.
- Important symbols: `GlobalHash`, `DebugHSection`, conversion helpers `fromDebugH` and `toDebugH`.
- Dependencies/integration: depends on CodeView type hashing support, YAML binary refs, and bump allocation for emission; used by COFF YAML flows that need to preserve or synthesize hashed type tables.
- Risks/study notes: hashes are fixed-width 8-byte values and the wrapper asserts that shape; watch for endianness/serialization details in the implementation rather than here.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/CodeViewYAMLTypes.h`
- Purpose: YAML schema and conversion hooks for CodeView type and member records.
- Important symbols: `MemberRecord`, `LeafRecord`, polymorphic bases in `detail`, converters `toCodeViewRecord`, `fromCodeViewRecord`, helpers `fromDebugT`, `toDebugT`.
- Dependencies/integration: depends on CodeView type record APIs and `AppendingTypeTableBuilder`; used for `.debug$T` / `.debug$P` style sections in COFF YAML tooling.
- Risks/study notes: type records are serialized through the CodeView type builder, so ordering and index assignment are implementation-critical. As with symbols, concrete subtype coverage lives outside this header.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/DWARFEmitter.h`
- Purpose: declares section emitters that turn DWARF YAML descriptions into binary debug sections.
- Important symbols: per-section emitters like `emitDebugAbbrev`, `emitDebugInfo`, `emitDebugLine`, `emitDebugNames`, lookup `getDWARFEmitterByName`, bulk helper `emitDebugSections`.
- Dependencies/integration: works with `DWARFYAML::Data`, `MemoryBuffer`, endianness helpers, and host defaults; central emission interface for `yaml2obj`-style DWARF generation.
- Risks/study notes: section emission is split by section name, so consistency across cross-referenced sections is an implementation concern. The bulk API takes raw YAML text, making parse-plus-emit error reporting important.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/DWARFYAML.h`
- Purpose: comprehensive YAML schema for DWARF debug information, covering abbrevs, units, lines, names, ranges, location/range lists, pubnames/pubtypes, and string/addr tables.
- Important symbols: large schema centered on `DWARFYAML::Data`; notable types include `AbbrevTable`, `Unit`, `LineTable`, `ListTable`, `LoclistEntry`, `RnglistEntry`, `DebugNamesSection`, and helper methods `isEmpty`, `getNonEmptySectionNames`, `getAbbrevTableInfoByID`.
- Dependencies/integration: depends on DWARF enums, YAML traits, and a large set of enum-mapping specializations generated from `Dwarf.def`; this is the data model consumed by `DWARFEmitter`.
- Risks/study notes: the schema spans DWARF version differences, optional computed fields, and multiple section encodings. The abundance of optional offsets/lengths means serializers may fill in omitted values, so study validation and defaulting behavior with care.

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/DXContainerYAML.h`
- Purpose: YAML schema for DirectX DXContainer files, including DXIL program parts, root signatures, PSV metadata, signatures, debug names, compiler version, and container header metadata.
- Important symbols: `DXContainerYAML::Object`, `FileHeader`, `Part`, `DXILProgram`, `ShaderFeatureFlags`, `ShaderHash`, root-signature family (`RootSignatureYamlDesc`, `RootParameterYamlDesc`, `DescriptorRangeYaml`, `StaticSamplerYamlDesc`), `PSVInfo`, `Signature`, and `fromDXContainer`.
- Dependencies/integration: depends on DXContainer binary structs, `Object/DXContainer.h`, DXIL/DXBC enums, YAML traits, and several context-sensitive mapping traits; supports obj2yaml/yaml2obj flows for HLSL-related binaries.
- Risks/study notes: this schema is highly computed: many binary-required offsets/sizes are optional in YAML and expected to be synthesized. Root-signature encoding flags and PSV version-sensitive layouts are the main ABI-sensitive areas.
