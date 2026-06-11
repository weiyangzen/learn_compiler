## `sources/llvm-project/llvm/lib/Object/COFFObjectFile.cpp`
- Purpose: main COFF/PE reader for LLVM `ObjectFile`; initializes headers, section/symbol tables, import/export/debug/TLS/load-config directories, then exposes generic section/symbol/relocation iterators and helpers over raw COFF data.
- Important symbols/config: low-level bounds helpers `checkSize`/`getObject`; object navigation via `toSymb`, `toSec`, `toRel`; RVA/VA mapping via `getRvaPtr`, `getVaPtr`, `getRvaAndSizeAsBytes`; table initializers `initSymbolTablePtr`, `initImportTablePtr`, `initLoadConfigPtr`, `initDynamicRelocPtr`; ARM64X dynamic-reloc support through `DynamicRelocRef`, `Arm64XRelocRef`, and `getHybridObjectView`; resource parsing is delegated to `ResourceSectionRef`.
- Dependencies/integration: depends on `llvm/Object/COFF.h`, `Binary::checkOffset`, `MemoryBufferRef`, `Expected/Error`, PE/CodeView/CHPE structure definitions, and generic `ObjectFile` APIs; this file is the COFF backend that normalizes format-specific details into LLVM’s common object abstraction.
- Risks/study notes: many paths use raw pointer reinterpretation and assume earlier validation; several helper paths `consumeError` or `cantFail`, so malformed-but-tolerated binaries are a design choice; notable corner cases are bigobj vs normal COFF, extended relocations, stripped debug sections, malformed string tables, dynamic relocation versioning, and ARM64X fixup validation.

## `sources/llvm-project/llvm/lib/Object/DXContainer.cpp`
- Purpose: parses DirectX shader containers (`DXBC`/DXIL) and wraps them as an `ObjectFile`-like view where each container part is treated as a section.
- Important symbols/config: parsing primitives `readStruct`, `readInteger`, `readString`; container stages `parseHeader`, `parsePartOffsets`, and per-part handlers such as `parseDXILHeader`, `parseDebugName`, `parseShaderFeatureFlags`, `parseRootSignature`, `parsePSVInfo`, `parseCompilerVersionInfo`; `DirectX::Signature::initialize`, `RootSignature::parse`, and `PSVRuntimeInfo::parse` perform deeper part-specific decoding.
- Dependencies/integration: depends on `llvm/BinaryFormat/DXContainer.h`, endian helpers, `SubtargetFeatures`, and the object-layer interfaces; `DXContainerObjectFile` intentionally stubs out symbols/relocations and only exposes container parts through section APIs.
- Risks/study notes: code is heavily offset-driven and validates bounds before reading, but still relies on manual cursor arithmetic and part-size trust; unsupported features surface as `DXNotSupportedError`; important study areas are part ordering/overlap checks, late PSV parsing dependency on shader kind, and handling of unaligned integer reads in packed part tables.

## `sources/llvm-project/llvm/lib/Object/Decompressor.cpp`
- Purpose: small utility for ELF compressed sections; reads the ELF compression header, records decompressed size/algorithm, and performs decompression.
- Important symbols/config: factory `Decompressor::create`, header parser `consumeCompressedHeader`, and `decompress`; supported formats are `ELFCOMPRESS_ZLIB` and `ELFCOMPRESS_ZSTD`, mapped to `DebugCompressionType`.
- Dependencies/integration: uses `ELF::Elf32_Chdr`/`Elf64_Chdr`, `DataExtractor`, endian-aware reads, and `llvm::compression`; consumed by ELF code when reading compressed metadata sections.
- Risks/study notes: scope is intentionally narrow and assumes the caller already identified a compressed ELF section; failure points are short headers, unsupported compression kinds, or build-time lack of compressor support reported through `getReasonIfUnsupported`.

## `sources/llvm-project/llvm/lib/Object/ELF.cpp`
- Purpose: format-agnostic ELF utility/implementation layer for relocation names, special section/dynamic-tag names, packed relocation decoding, address mapping, dynamic-section access, and BB address map decoding.
- Important symbols/config: relocation naming via `getELFRelocationTypeName` and `getRISCVVendorRelocationTypeName`; relative relocation lookup `getELFRelativeRelocationType`; packed relocation decoders `decode_relrs`, `decodeCrel`, `android_relas`; dynamic metadata helpers `getDynamicTagAsString`, `dynamicEntries`, `toMappedAddr`; BB address map path uses `ELFBBAddrMapAddressExtractor`, `decodeBBAddrMapImpl`, and `getSectionAndRelocations`.
- Dependencies/integration: pulls in many `.def` relocation/dynamic-tag tables, `BBAddrMap`, `Decompressor`, `DataExtractor`, and ELF template machinery; this is reusable infrastructure under `ELFFile<ELFT>` that higher-level `ELFObjectFile` code consumes.
- Risks/study notes: correctness depends on subtle encoded-format rules, especially `SHT_RELR`, Android packed relocs, CREL, and relocatable BB address maps; note the mixed strategy of hard errors vs warning-handler-based recovery for unsorted PT_LOAD segments and the careful cleanup of partial PGO analysis results on failure.

## `sources/llvm-project/llvm/lib/Object/ELFObjectFile.cpp`
- Purpose: bridges templated `ELFFile` parsing into concrete `ObjectFile` instances and derives target-facing metadata such as subtarget features, CPU names, PLT entries, dynsym version info, and BB address maps.
- Important symbols/config: object construction in `createELFObjectFile`; architecture feature derivation via `getMIPSFeatures`, `getARMFeatures`, `getHexagonFeatures`, `getRISCVFeatures`, `getLoongArchFeatures`; CPU-name logic in `tryGetCPUName`, `getAMDGPUCPUName`, `getNVPTXCPUName`; ARM triple refinement in `setARMSubArch`; PLT discovery in `getPltEntries`; dynsym/BB-addr-map readers `readDynsymVersionsImpl` and `readBBAddrMapImpl`.
- Dependencies/integration: depends on attribute parsers, `RISCVISAInfo`, `TargetRegistry`, `MCInstrAnalysis`, templated `ELFFile`, and LLVM `Triple`/`SubtargetFeatures`; this is the main policy layer that turns raw ELF metadata into target semantics for tools.
- Risks/study notes: feature extraction is architecture-specific and mixes platform flags with build attributes, so bad or missing attributes can silently degrade capability detection; PLT recovery is heuristic and target-limited; readers often consume noncritical errors for compatibility, but some malformed attribute values still hard-fail.

## `sources/llvm-project/llvm/lib/Object/Error.cpp`
- Purpose: defines the object-library error category and bridges between legacy `std::error_code` and newer `llvm::Error` forms.
- Important symbols/config: `_object_error_category::message` maps `object_error` enum values to diagnostics; `BinaryError`/`GenericBinaryError` provide typed `ErrorInfo`; `isNotObjectErrorInvalidFileType` selectively swallows `invalid_file_type`.
- Dependencies/integration: central dependency for all object readers returning `object_error` or `GenericBinaryError`; integrates LLVM’s error model with clients still expecting `error_code`.
- Risks/study notes: file is explicitly transitional; comments note that `std::error_code` support is legacy and should eventually disappear, so callers relying on category/message stability may be coupled to temporary behavior.

## `sources/llvm-project/llvm/lib/Object/FaultMapParser.cpp`
- Purpose: output/formatting support for parsed fault map structures, not parsing itself.
- Important symbols/config: `printFaultType` plus `operator<<` overloads for `FunctionFaultInfoAccessor`, `FunctionInfoAccessor`, and `FaultMapParser` emit human-readable dumps of fault kinds, PCs, and function counts.
- Dependencies/integration: relies on accessors defined in `FaultMapParser.h`, `format_hex`, and `raw_ostream`; used by tools that need to print structured fault map contents.
- Risks/study notes: minimal logic here; the only real invariant is exhaustive handling of `FaultKind`, enforced with `llvm_unreachable`, so enum extension requires updating this printer.

## `sources/llvm-project/llvm/lib/Object/GOFFObjectFile.cpp`
- Purpose: implements LLVM’s reader for IBM z/OS GOFF objects, building section/symbol views from fixed-size GOFF records and continuation records.
- Important symbols/config: constructor validates record sizing and HDR/END framing, then indexes ESD/TXT records, constructs `SectionList`, and tracks continuation semantics; symbol/section queries use `ESDRecord`/`TXTRecord` helpers; content materialization happens in `getSectionContents`; record payload stitching is centralized in `Record::getContinuousData`.
- Dependencies/integration: depends on `llvm/BinaryFormat/GOFF.h`, `llvm/Object/GOFF.h`, EBCDIC conversion, and generic `ObjectFile` APIs; this is the GOFF backend mapping record-oriented GOFF storage into LLVM’s iterator-based object model.
- Risks/study notes: parsing is stateful across record boundaries and continuation bits, so malformed sequencing is a primary failure mode; names/content require multi-record reconstruction and EBCDIC-to-UTF8 conversion; section content is lazily expanded and cached, with fill-byte semantics meaning “zero-init” cannot be inferred from absence of bytes.

## `sources/llvm-project/llvm/lib/Object/IRObjectFile.cpp`
- Purpose: treats LLVM IR bitcode as a symbolic object file by loading one or more modules and exposing their `ModuleSymbolTable` through `SymbolicFile`.
- Important symbols/config: bitcode discovery in `findBitcodeInObject` and `findBitcodeInMemBuffer`; construction in `create`; symbol iteration uses raw `ModuleSymbolTable::Symbol` storage via `getSym`, `moveSymbolNext`, `symbol_begin`, `symbol_end`; `readIRSymtab` reads the serialized IR symtab side structure.
- Dependencies/integration: depends on `BitcodeReader`, `Module`, object-file magic detection, and normal `ObjectFile::createObjectFile` for embedded bitcode inside native containers; this is the adapter between IR-level symbol semantics and link-time tooling that expects a file-like symbol source.
- Risks/study notes: only a few object container types are probed for embedded bitcode in this snippet; `create` lazily loads metadata for each module, so failures can surface late; `getTargetTriple` assumes all modules share the same triple and simply reads the first module.

## `sources/llvm-project/llvm/lib/Object/IRSymtab.cpp`
- Purpose: builds and reads the compact serialized IR symbol table format used for bitcode-based LTO and related tooling, with upgrade logic for older producer/version mismatches.
- Important symbols/config: hidden flag `disable-bitcode-version-upgrade`; producer/version stamping through `kExpectedProducerName`; `Builder` accumulates `storage::Header`, modules, symbols, comdats, uncommons, COFF linker opts, and ELF dependent libraries; key methods are `addModule`, `addSymbol`, `getComdatIndex`, `build`; reading path is `readBitcode`, with `upgrade` reconstructing a fresh symtab from modules when serialized metadata is missing or stale.
- Dependencies/integration: depends on IR classes (`Module`, `GlobalValue`, `Comdat`, metadata), `ModuleSymbolTable`, mangling, string-table building, and `BitcodeReader`; this is the serialization boundary between LLVM IR modules and the lightweight symbol summaries consumed by LTO-style workflows.
- Risks/study notes: behavior is format- and target-sensitive, especially COFF weak extern fallback names and ELF dependent-library metadata; upgrade logic intentionally rebuilds on producer/version/module-count mismatch, prioritizing compatibility over strict reuse; the builder assumes modules have datalayouts and that COMDAT leaders can be resolved, so malformed IR can hard-fail early.
