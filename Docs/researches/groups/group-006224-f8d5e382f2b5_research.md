## `sources/llvm-project/llvm/include/llvm/Object/COFF.h`
- Purpose: primary PE/COFF object model for LLVM object readers. It defines raw on-disk structs for DOS/PE/COFF headers, symbols, sections, relocations, load-config/TLS/resource/debug metadata, plus `COFFObjectFile` and typed iterators over imports/exports/base relocations/dynamic relocations/resources.
- Important symbols: `COFFSymbolRef` abstracts 16-bit vs bigobj 32-bit symbol tables; `coff_section::hasExtendedRelocations()` and `getAlignment()` encode section quirks; `coff_tls_directory::setAlignment()` mutates packed flag bits; `COFFObjectFile` caches pointers to parsed tables and exposes both generic `ObjectFile` overrides and COFF-specific accessors like `getRvaPtr`, `getDebugPDBInfo`, `getHybridObjectView`.
- Dependencies: `llvm/BinaryFormat/COFF.h` for constants/enums, `ObjectFile`/`Binary`/`Error` for object abstraction, `CVDebugRecord.h` for CodeView PDB records, `BinaryByteStream` and UTF conversion for resource parsing, `SubtargetFeature`/`Triple` for architecture reporting.
- Integration role: this is the format-specific backend used by tools such as objdump/readobj/linker-facing utilities. The friend iterator/reference classes depend on `COFFObjectFile` internals rather than reparsing buffers independently.
- Risks: heavy use of `reinterpret_cast` onto file contents means correctness depends on prior bounds/alignment checks in `initialize()` and `init*Ptr()`; many accessors `assert`/`llvm_unreachable` on malformed state; symbol/aux symbol interpretation is storage-class-sensitive and easy to misuse; hybrid ARM64EC/ARM64X behavior changes reported machine type when CHPE metadata is present.
- Study notes: follow the layered API from raw structs -> `COFFSymbolRef`/entry refs -> `COFFObjectFile`; pay attention to bigobj vs normal object branching and PE image-only tables versus relocatable-object fields.

## `sources/llvm-project/llvm/include/llvm/Object/COFFImportFile.h`
- Purpose: models COFF “short import” files, the synthetic import-library members that carry DLL import symbol names instead of full object contents.
- Important symbols: `COFFImportFile` subclasses `SymbolicFile`, provides trivial symbol iteration based on synthetic indices (`ImpSymbol`, `ThunkSymbol`, `ECAuxSymbol`, `ECThunkSymbol`), and exposes `getCOFFImportHeader()`, `getMachine()`, `getExportName()`. `COFFShortExport` is the in-memory description used to synthesize import libraries.
- Dependencies: pulls in `COFF.h` for `coff_import_header` and machine helpers, `IR/Mangler.h` for naming/mangling expectations, and `SymbolicFile`/`ObjectFile` infrastructure.
- Integration role: bridges linker/export processing to import library emission via `writeImportLibrary(...)`, including ARM64EC hybrid cases through `NativeExports`.
- Risks: symbol count/end iterator logic depends on `isData()` and ARM64EC machine detection; `COFFShortExport` equality ignores some fields (`SymbolName`, `ImportName`, `ExportAs`, `Constant`), so it is only a partial semantic comparison.
- Study notes: distinguish three layers here: short-import file reader, `COFFShortExport` export description, and `writeImportLibrary` producer API.

## `sources/llvm-project/llvm/include/llvm/Object/COFFModuleDefinition.h`
- Purpose: defines the parsed result of a Windows `.def` module-definition file and declares the parser entry point.
- Important symbols: `COFFModuleDefinition` stores exports plus image base/stack/heap/version/output/import-name fields; `parseCOFFModuleDefinition(...)` returns `Expected<COFFModuleDefinition>` with knobs for MinGW parsing and underscore decoration.
- Dependencies: depends directly on `COFFImportFile.h` because exports are represented as `COFFShortExport`; uses `COFF::MachineTypes` to make target-specific parsing decisions.
- Integration role: sits between textual `.def` files and later COFF import-library / linker configuration generation.
- Risks: the header notes parser results were historically written “directly” to config globals, so callers should verify current ownership/lifetime expectations in the implementation; target-specific options (`MingwDef`, `AddUnderscores`) imply output can vary materially across platforms/toolchains.
- Study notes: this file is only the data contract; the interesting policy is in the parser implementation not shown here.

## `sources/llvm-project/llvm/include/llvm/Object/CVDebugRecord.h`
- Purpose: minimal definitions for CodeView/PDB debug directory payloads used by object readers.
- Important symbols: `OMF::Signature::ID` enumerates recognized signatures (`RSDS`, `NB10`, etc.); `codeview::PDB70DebugInfo`, `PDB20DebugInfo`, and union `DebugInfo` provide packed layouts for debug-directory parsing.
- Dependencies: only `llvm/Support/Endian.h`; the structs are little-endian storage views.
- Integration role: consumed by COFF/PE debug-directory logic such as `COFFObjectFile::getDebugPDBInfo`.
- Risks: union-based interpretation assumes the caller already validated `CVSignature`; there are no bounds helpers here.
- Study notes: this is intentionally tiny and format-layout-centric; all validation and string extraction must happen in higher-level code.

## `sources/llvm-project/llvm/include/llvm/Object/DXContainer.h`
- Purpose: DirectX container reader and `ObjectFile` adapter for DXIL/DXBC containers, including shader metadata parts such as root signatures, PSV runtime info, signatures, hashes, and compiler/debug info.
- Important symbols: `ViewArray<T>` provides safe-ish unaligned/little-endian iteration over part-local arrays; `DirectX::RootSignature`, `RootParameterView`, and related views decode root signature structures across versions; `DirectX::PSVRuntimeInfo` parses shader validation/runtime metadata via a `std::variant`; `DXContainer` parses parts and caches optional decoded records; `DXContainerObjectFile` maps parts onto LLVM’s section-style `ObjectFile` API.
- Dependencies: `llvm/BinaryFormat/DXContainer.h` and `llvm/MC/DXContainerInfo.h` define raw DXBC/DXIL records; `ObjectFile`, `Error`, `Triple`, `SubtargetFeatures`, and `Endian` underpin parsing and object exposure.
- Integration role: lets generic LLVM binary/object tooling treat DXContainer parts like sections while also exposing DirectX-specific higher-level queries.
- Risks: many view types rely on part-internal offsets and version-specific struct sizes; `ViewArray` silently zero-fills truncated trailing fields by design, which is convenient but can hide producer/version mismatches unless callers also validate version/stride; iterator state copies part headers, so correctness depends on `updateIteratorImpl`.
- Study notes: the architecture is layered: raw part walking in `DXContainer`, semantic decoders in `DirectX::*`, then generic tool-facing adaptation in `DXContainerObjectFile`.

## `sources/llvm-project/llvm/include/llvm/Object/Decompressor.h`
- Purpose: uniform helper for decoding compressed object-file sections.
- Important symbols: `Decompressor::create(...)` inspects section naming/header conventions; `resizeAndDecompress` is the convenience path for growable outputs; `consumeCompressedHeader` and `decompress` do the actual header parsing and payload expansion using `DebugCompressionType`.
- Dependencies: `llvm/Support/Compression.h` for algorithm backends, `Error`/`Expected` for failure reporting, `StringRef`/`ArrayRef` for data views.
- Integration role: shared utility for object formats with compressed debug sections, avoiding per-format decompression logic.
- Risks: output sizing is driven by stored `DecompressedSize`; callers that bypass `resizeAndDecompress` must allocate exactly enough space; header interpretation depends on object endianness and bitness.
- Study notes: small API surface, but it is a key choke point for compressed debug handling.

## `sources/llvm-project/llvm/include/llvm/Object/ELF.h`
- Purpose: central format parser for ELF binaries. `ELFFile<ELFT>` exposes validated access to headers, sections, segments, symbols, relocations, notes, versioning, string tables, synthetic/fake sections, and special relocation encodings.
- Important symbols: `ELFFile<ELFT>` template parameterizes endianness/word size; helpers like `getPhNum/getShNum/getShStrNdx` implement extended-index decoding via section 0; `decodeCrel` handles compressed relocation streams; `getVersionDefinitions`, `getVersionDependencies`, `loadVersionMap`, `getDynSymtabSize`, `notes_begin`, `createFakeSections`, and `sections()` are major parsing/validation entry points.
- Dependencies: `ELFTypes.h` provides all packed ABI layouts; `BinaryFormat/ELF.h` provides constants; `DataExtractor` handles ULEB/SLEB decoding; `Object/Error.h` provides parse errors.
- Integration role: this is the low-level parser used by higher-level ELF object wrappers and by format-aware tooling that needs safe section/symbol/segment traversal.
- Risks: many APIs return raw pointers or `ArrayRef` views into the backing buffer after validation, so consumers must preserve buffer lifetime; fake sections are a best-effort recovery path for stripped binaries and can change downstream assumptions; multiple fallback code paths infer state when section headers are absent, especially for `.dynsym`.
- Study notes: understand the split between pure-file parsing (`ELFFile`) and `ObjectFile` adaptation (`ELFObjectFile` below). Much of the defensive behavior lives here.

## `sources/llvm-project/llvm/include/llvm/Object/ELFObjectFile.h`
- Purpose: adapts `ELFFile<ELFT>` into LLVM’s generic `ObjectFile` interface, with ELF-specific wrappers for sections, symbols, relocations, PLT parsing, attributes, dynamic symbols, and BB address maps.
- Important symbols: `ELFObjectFileBase` adds ELF-specific virtual hooks and feature detection; lightweight wrappers `ELFSectionRef`, `ELFSymbolRef`, `ELFRelocationRef` expose ELF-only queries on generic refs; `ELFObjectFile<ELFT>` implements symbol/section/relocation iteration and mapping between `DataRefImpl` and `ELFFile` entries. CREL state is cached in `Crels`/`CrelDecodeProblems`.
- Dependencies: directly layered on `ELF.h`, `ELFTypes.h`, `ObjectFile`, `ELFAttributeParser`, `LEB128`, `Triple`, `MCSubtargetInfo`.
- Integration role: the public ELF object backend for LLVM tools. It translates ELF concepts into `ObjectFile` semantics while preserving access to ELF-specific metadata for advanced consumers.
- Risks: several error paths call `report_fatal_error` or `llvm_unreachable`, so not every malformed-input path remains recoverable once higher-level APIs are used; `DataRefImpl` encoding is nontrivial (`d.a` section index / `d.b` symbol or relocation index / `p` raw pointer), so any extension must preserve those conventions; CREL decoding mutates mutable caches during supposedly const iteration.
- Study notes: trace object iteration from `symbol_begin`/`section_begin` to `EF` methods. The thin wrappers are useful to avoid repeated downcasts in consumers.

## `sources/llvm-project/llvm/include/llvm/Object/ELFTypes.h`
- Purpose: declares ELF ABI layout types specialized by endianness and 32/64-bit width, plus helper methods for symbol/relocation/note/hash/version/compression records.
- Important symbols: `ELFType<E, Is64>` is the core type family; macro `LLVM_ELF_IMPORT_TYPES_ELFT` imports all nested aliases into templates; `Elf_Sym_Impl` adds symbol binding/type/visibility helpers; `Elf_Rel_Impl` handles both REL/RELA and MIPS64 little-endian `r_info` quirks; `Elf_Nhdr_Impl`/`Elf_Note_Impl`/`Elf_Note_Iterator_Impl` encapsulate note layout/iteration.
- Dependencies: `BinaryFormat/ELF.h`, `BBAddrMap.h`, `Endian`, `MathExtras`, `Error`.
- Integration role: all ELF parsers/wrappers depend on these packed storage views instead of duplicating raw ABI structs.
- Risks: these are storage-layout types with packed endian fields, so accidental copies/conversions can hide endian semantics; note iteration relies on external error storage and overflow detection; macros simplify code but obscure actual imported names and can complicate refactoring.
- Study notes: this file is the ABI vocabulary. Reading `ELF.h` and `ELFObjectFile.h` is much easier once the `ELFT` alias set and per-struct helpers are familiar.

## `sources/llvm-project/llvm/include/llvm/Object/Error.h`
- Purpose: object-library-specific error taxonomy and base error classes for malformed binaries.
- Important symbols: `object_error` enumerates core parse/lookup failures; `make_error_code` bridges to `std::error_code`; `BinaryError` is the common superclass for malformed-binary errors; `GenericBinaryError` packages human-readable parse failures; `createError` is a convenience constructor.
- Dependencies: `llvm/Support/Error.h` and standard `<system_error>`.
- Integration role: common failure plumbing for all object-format readers in this subset; callers can distinguish parse problems from other LLVM errors.
- Risks: `createError` always maps to `parse_failed`, which may collapse more precise semantics unless callers use specific subclasses/codes; `BinaryError` still inherits `ECError` for compatibility, noted as temporary.
- Study notes: when auditing parser code, look for whether it returns `GenericBinaryError`, `createError`, raw `object_error`, or fatal assertions; that tells you how recoverable malformed input is.

## `sources/llvm-project/llvm/include/llvm/Object/FaultMapParser.h`
- Purpose: parser for the `__llvm_faultmaps` section emitted by LLVM codegen fault-mapping support.
- Important symbols: top-level `FaultMapParser` reads header/version/function count; nested `FunctionInfoAccessor` and `FunctionFaultInfoAccessor` lazily decode per-function and per-fault entries using fixed offsets and little-endian reads; stream operators are declared for textual dumping.
- Dependencies: only `Endian`, `Compiler.h`, basic integer/assert support.
- Integration role: standalone reader for a compiler-generated metadata section, likely used by diagnostics/introspection tools rather than the generic `ObjectFile` layer.
- Risks: bounds checking is mostly `assert`-based, not error-return-based, so malformed data can trip debug assertions instead of producing recoverable failures; version handling is hardcoded to `1`.
- Study notes: this is a fixed-layout accessor style parser, not a validating container parser. Safe use assumes the section has already been size-checked.

## `sources/llvm-project/llvm/include/llvm/Object/GOFF.h`
- Purpose: raw record readers for IBM GOFF object records.
- Important symbols: base `Record` provides big-endian field extraction and continuation helpers; derived `TXTRecord`, `HDRRecord`, `ESDRecord`, and `ENDRecord` expose format-specific getters for offsets, lengths, names, flags, addressing modes, binding, alignment, and continuation-aware payload extraction.
- Dependencies: `llvm/BinaryFormat/GOFF.h` for enums/constants, `Endian`, `SmallString`, `raw_ostream`, `Debug`.
- Integration role: low-level record decoding used by the higher-level GOFF object-file wrapper.
- Risks: heavy static-offset parsing means any spec/version drift requires manual updates everywhere; several APIs rely on continuation records and maximum-length assumptions (`ESDMaxUncontinuedNameLength`, `MaxNameLength`); like other layout helpers, many checks are assertions.
- Study notes: the file encodes the GOFF physical-record schema directly; understanding `ESDRecord` is key because it carries most symbol/section metadata.

## `sources/llvm-project/llvm/include/llvm/Object/GOFFObjectFile.h`
- Purpose: LLVM `ObjectFile` implementation for GOFF/SystemZ objects.
- Important symbols: `GOFFObjectFile` stores indexed ESD pointers, text records, cached decoded ESD names, synthetic section list/data cache, and implements symbol/section queries; `GOFFSymbolRef` adds GOFF-specific convenience wrappers around symbol flags/type/size.
- Dependencies: layered on `GOFF.h`/`BinaryFormat/GOFF.h`, plus generic `ObjectFile`, EBCDIC conversion, `Triple`, `SubtargetFeatures`.
- Integration role: exposes GOFF objects through the same `ObjectFile` API used by other LLVM consumers, while keeping GOFF-specific caching/state private.
- Risks: relocation support is effectively stubbed out here (`section_rel_begin/end` return empty/self, relocation query methods return zero/defaults), so consumers expecting rich relocation info will not get it from this interface; section representation uses custom `DataRefImpl` conventions `(EDID,PRID)` that are format-specific and undocumented outside comments.
- Study notes: focus on how ESD/TXT records are reassembled into sections and symbols; also note the explicit SystemZ arch identity and always-64-bit reporting.

## `sources/llvm-project/llvm/include/llvm/Object/IRObjectFile.h`
- Purpose: `SymbolicFile` view over LLVM IR/bitcode inputs, allowing symbol-table style access without treating them as native machine objects.
- Important symbols: `IRObjectFile` owns parsed `Module`s and a `ModuleSymbolTable`; exposes module iteration, target triple query, and static helpers `findBitcodeInObject`, `findBitcodeInMemBuffer`, and `create`. `IRSymtabFile` packages bitcode modules plus serialized IR symbol table state.
- Dependencies: `BitcodeReader`, `IRSymtab.h`, `ModuleSymbolTable`, `SymbolicFile`.
- Integration role: lets linkers/LTO-capable tools treat bitcode as an object-like input and extract embedded bitcode from native objects when needed.
- Risks: `is64Bit()` is derived from the IR target triple, not an object container size; embedded-bitcode discovery depends on the native object backend to find the right section; lifetime of modules and symbol table is tied to this wrapper.
- Study notes: this is object-model glue for IR, not a native binary parser. Pair it with `IRSymtab.h` for efficient non-IR-materializing symbol resolution.

## `sources/llvm-project/llvm/include/llvm/Object/IRSymtab.h`
- Purpose: serialization format, builder, and reader for LLVM IR symbol tables, enabling linkers/LTO consumers to inspect bitcode symbols without loading full IR modules.
- Important symbols: `irsymtab::storage::*` defines the on-disk/in-buffer format (`Header`, `Module`, `Comdat`, `Symbol`, `Uncommon`, `Str`, `Range`); `irsymtab::build(...)` emits symbol/string tables; high-level `irsymtab::Symbol` decodes flags into LLVM concepts; `Reader` provides whole-file and per-module symbol iteration plus comdat/triple/source/dependent-library access; `readBitcode(...)` materializes `FileContents`.
- Dependencies: LLVM IR types (`Comdat`, `GlobalValue`), `SymbolicFile`, endian support, `BitcodeFileContents`/string-table infrastructure.
- Integration role: core metadata interchange between bitcode producers and symbol-resolution consumers, especially LTO/linker pipelines and `IRObjectFile`.
- Risks: format versioning is explicit (`Header::kCurrentVersion = 3`), and the comments warn consumers may need to rebuild tables when producer version differs; flag packing is dense and COFF-specific uncommon fields are optional, so readers must respect `FB_has_uncommon`.
- Study notes: study this as a compact object format in its own right. The separation between storage structs and high-level `Reader::SymbolRef` is the main design pattern.
