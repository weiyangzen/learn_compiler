## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MinidumpConstants.def`
- Purpose: X-macro table for minidump numeric constants; consumers predefine `HANDLE_MDMP_*` macros to materialize enums, string tables, or switch cases.
- Key content: stream types include standard Windows entries plus Breakpad/Linux/Facebook/LLDB extensions; arch/platform/protection/memory-state/memory-type codes are centralized here.
- Integration/risk/study: compile-time guard enforces at least one handler macro; repeated include pattern depends on callers defining/undefining macros correctly; notable typo `ExeciteWriteCopy` is ABI-visible if used for generated identifiers.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPack.def`
- Purpose: X-macro source for MessagePack format constants, split by semantic class: fixed first-byte tags, fix-bit prefixes/masks, fix-size maxima, fixed ext lengths, and negative fixint minimum.
- Key content: exact opcode bytes for scalar/container tags and the bit patterns that identify fixmap/fixarray/fixstr/fixint encodings.
- Integration/risk/study: intended for multiple expansions from `MsgPack.h`; the header guard requires at least one `HANDLE_MP_*` macro, so include order and macro hygiene matter.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPack.h`
- Purpose: exposes MessagePack constants as typed `constexpr` values in `llvm::msgpack`, including global big-endian rule for multibyte fields.
- Key symbols: `Endianness`, namespaces `FirstByte`, `FixBits`, `FixBitsMask`, `FixMax`, `FixLen`, `FixMin`, all populated by `MsgPack.def`.
- Integration/risk/study: lightweight constant layer used by reader/writer implementations; correctness depends entirely on `.def` contents, so spec changes happen in one place.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackDocument.h`
- Purpose: declares a mutable in-memory MsgPack DOM (`Document`, `DocNode`, `MapDocNode`, `ArrayDocNode`) optimized as a lighter alternative to older MsgPack types.
- Key symbols: `DocNode` stores a tagged union plus owning `Document` through `KindAndDocument`; `Document` owns backing `Maps`, `Arrays`, and copied `Strings`; YAML/blob conversion and merge-aware `readFromBlob` are ABI functions.
- Integration/risk/study: depends on `MsgPackReader.h` for `Type`; many APIs assert on kind/document ownership, strings/binary can alias external storage unless `Copy`/`fromString` is used, arrays/maps leak unused backing storage until document destruction, and `operator<` forbids map/array keys by assertion.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackReader.h`
- Purpose: streaming MessagePack decoder that reads one object at a time from memory without building a DOM.
- Key symbols: `Type`, `ExtensionType`, `Object` tagged union, and `Reader` with templated helpers for raw/integer/length/ext decoding plus `createRaw`/`createExt`.
- Integration/risk/study: collection reads are shallow headers only, so callers must recursively drain array/map contents; returned `StringRef`/extension bytes alias the input buffer lifetime; error handling is `Expected<bool>` with `false` meaning clean EOF.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackWriter.h`
- Purpose: streaming encoder companion to `MsgPackReader`, emitting the smallest legal MessagePack encoding for each value.
- Key symbols: `Writer`, backed by `support::endian::Writer`; overloads for nil/bool/int/uint/double/string/binary, plus array/map headers and extension records; `Compatible` mode changes string/binary behavior.
- Integration/risk/study: binary writes are invalid in compatibility mode by contract; callers must match announced array/map sizes with subsequent writes exactly because the API is structural, not self-correcting.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/SFrame.h`
- Purpose: declares LLVM’s SFrame binary layout support for versioned unwinding metadata, using endian-aware packed structs that mirror on-disk format.
- Key symbols: enums `Version`, `Flags`, `ABI`, `FREType`, `FDEType`, `AArch64PAuthKey`, `FREOffset`, `BaseReg`; templated packed structs `Preamble`, `Header`, `FDEInfo`, `FuncDescEntry`, `FREInfo`, `FrameRowEntry*`; enum table accessors return `ArrayRef<EnumEntry<...>>`.
- Integration/risk/study: depends on `SFrameConstants.def` and LLVM packed-endian utilities; bitfield helpers encode/decode ABI-visible wire bits manually, so spec drift or wrong masks would silently corrupt data; file comment says support targets SFRAME v2 even though `V1` constants remain defined.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/SFrameConstants.def`
- Purpose: X-macro definition source for SFrame versions, flags, ABI tags, FRE/FDE type bits, pointer-auth keys, and FRE offset-size encodings.
- Key content: current version codes `V1`/`V2`, v2 flag bits, AArch64/AMD64 ABI tags, address-width FRE types, PC increment/mask FDE types, A/B pAuth keys, and 1/2/4-byte offset classes.
- Integration/risk/study: consumed by `SFrame.h` for enum declarations and likely stringification tables elsewhere; macro guard requires one handler family to be defined.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Swift.def`
- Purpose: X-macro list of Swift section names across Mach-O, ELF, and COFF naming conventions.
- Key content: reflection metadata sections (`fieldmd`, `assocty`, `builtin`, etc.) and debug section `swiftast`.
- Integration/risk/study: cross-object-format mapping is centralized here; section identifiers become part of tooling logic that recognizes Swift metadata.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Swift.h`
- Purpose: exposes a single enum, `Swift5ReflectionSectionKind`, generated from `Swift.def`.
- Key symbols: enum members for each known Swift section plus `unknown`/`last`.
- Integration/risk/study: intentionally small API; consumers must map enum values back to platform-specific strings elsewhere, since this header only defines the kind list.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Wasm.h`
- Purpose: master header for WebAssembly object/binary constants and lightweight data model structs used by LLVM wasm readers/writers/linkers.
- Key symbols: section/type/opcode/relocation-related constants; structs for dylink metadata, producers, features, exports, limits, tables, globals, imports, functions, data/elem segments, relocations, symbol info, signatures, linking data; helpers `toString`, `relocTypetoString`, `sectionTypeToString`, `relocTypeHasAddend`.
- Integration/risk/study: depends on `WasmRelocs.def`; many structs intentionally model only a subset of evolving wasm GC/reference-type features (`OTHERREF`, limited elem/init expr modeling), so callers must preserve raw bodies where structured coverage is incomplete.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/WasmRelocs.def`
- Purpose: canonical relocation code list for wasm, used to generate `WasmRelocType`.
- Key content: relocation IDs cover function/table/global/type/tag indexes and memory address forms in 32/64-bit, TLS, relative, and local-relative variants.
- Integration/risk/study: strict numeric stability matters for object compatibility; intended for repeated include with `WASM_RELOC(name, value)` defined.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/WasmTraits.h`
- Purpose: `DenseMapInfo` specializations for wasm structural types so they can be used as keys in LLVM hash maps.
- Key symbols: traits for `WasmSignature`, `WasmGlobalType`, `WasmLimits`, and `WasmTableType`, with custom empty/tombstone sentinels and hash/equality logic.
- Integration/risk/study: relies on sentinel values being impossible in real objects; `WasmLimits` hash/equality intentionally ignore `Maximum`/`PageSize` unless the corresponding flags are set.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/XCOFF.h`
- Purpose: central constant/enum/API header for AIX XCOFF object semantics, including file layout sizes, flags, relocation types, storage classes, traceback decoding, and helper functions.
- Key symbols: many ABI enums (`MagicNumber`, `FileFlag`, `StorageMappingClass`, `SectionTypeFlags`, `StorageClass`, `RelocationType`, `CFile*`, `SymbolAuxType`), utility masks, `TracebackTable` bit masks/shifts, `CsectProperties`, and string/parameter-decoding helpers.
- Integration/risk/study: ABI-sensitive numeric values mirror system headers and must remain stable; traceback parsing is mask-heavy and easy to misuse; this file is a key dependency for XCOFF object readers, asm printers, and diagnostics.

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeAnalyzer.h`
- Purpose: declares a bitcode statistics/dump tool API that walks a bitstream and records per-block/per-record frequency and size metrics.
- Key symbols: `CurStreamTypeType`, `BCDumpOptions`, `BitcodeAnalyzer`, nested `PerRecordStats` and `PerBlockIDStats`, plus methods `analyze`, `printStats`, `parseBlock`, `decodeMetadataStringsBlob`.
- Integration/risk/study: depends on low-level `BitstreamReader`; optional `BlockInfoBuffer` and hash checking support imply dual-stream analysis; stateful counters mean one analyzer instance is tied to one traversal.

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeCommon.h`
- Purpose: shared serialization bitfield layout for alloca instruction packed flags used by both bitcode reader and writer.
- Key symbols: `AllocaPackedValues` with `Bitfield::Element` slices `AlignLower`, `UsedWithInAlloca`, `ExplicitType`, `SwiftError`, `AlignUpper`.
- Integration/risk/study: preserves backward compatibility by splitting alignment across lower and upper bits; any writer/reader mismatch here changes on-disk interpretation.

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeConvenience.h`
- Purpose: template DSL over LLVM bitstream APIs for declaring abbreviations and emitting/reading fixed-layout records more declaratively.
- Key symbols: field types `BCLiteral`, `BCFixed`, `BCVBR`, `BCChar6`, `BCBlob`, `BCArray`; machinery in `detail::BCRecordCoding`; public layouts `BCGenericRecordLayout`, `BCRecordLayout`, and `BCBlockRAII`.
- Integration/risk/study: compile-time checks enforce record shape rules like “blob/array only last”; debug assertions validate field widths and literals; this layer wraps `BitstreamWriter` but does not abstract bitcode semantics.

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeReader.h`
- Purpose: public interface for parsing LLVM bitcode modules, summaries, and metadata, including lazy materialization and compatibility helpers.
- Key symbols: callback typedefs for data layout/type inspection, `ParserCallbacks`, `BitcodeLTOInfo`, `BitcodeModule`, `BitcodeFileContents`, free functions for parsing/listing/summarizing bitcode, magic checks, wrapper skipping, and `BitcodeError`.
- Integration/risk/study: bridges new `Expected/Error` APIs to legacy `ErrorOr` clients; `BitcodeModule` stores buffer slices/bit offsets rather than parsed state, enabling deferred parsing; wrapper/raw magic helpers and `SkipBitcodeWrapperHeader` are low-level ABI gates.

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeWriter.h`
- Purpose: public API for serializing modules, ThinLTO summaries, indexes, and embedded bitcode payloads.
- Key symbols: `BitcodeWriter` managing `BitstreamWriter`, string/symbol tables, module list, and methods `writeModule`, `writeThinLinkBitcode`, `writeIndex`, `writeSymtab`, `writeStrtab`; convenience free functions mirror common one-shot operations.
- Integration/risk/study: call ordering matters (`writeSymtab`/`writeStrtab` after modules); supports module hash generation/reuse for ThinLTO consistency; string-table ownership via `BumpPtrAllocator` hints at staged serialization internals.

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeWriterPass.h`
- Purpose: pass-manager adapters for emitting IR as bitcode in both legacy and new pass managers.
- Key symbols: `createBitcodeWriterPass`, `isBitcodeWriterPass`, and `BitcodeWriterPass` with knobs for use-list preservation, summary emission, and module hash emission.
- Integration/risk/study: thin wrapper over bitcode writer functionality; pass users must choose the correct API for legacy vs new PM.

## `sources/llvm-project/llvm/include/llvm/Bitcode/LLVMBitCodes.h`
- Purpose: permanent enum catalog for LLVM IR bitcode block IDs, record codes, attribute codes, opcode encodings, summary records, and related wire-format constants.
- Key symbols: large enum families such as `BlockIDs`, `ModuleCodes`, `TypeCodes`, `MetadataCodes`, `ConstantsCodes`, `FunctionCodes`, `AttributeKindCodes`, `ComdatSelectionKindCodes`, plus serialized opcode/flag enums.
- Integration/risk/study: this is the wire-format contract between reader and writer; comments document legacy/deprecated codes that must remain readable, so appending-only evolution is the core maintenance rule.

## `sources/llvm-project/llvm/include/llvm/Bitstream/BitCodeEnums.h`
- Purpose: core bitstream-level enums independent of LLVM IR semantics, separated so external tools can diff format metadata cheaply.
- Key symbols: wrapper header offsets, standard widths, fixed abbrev IDs, standard block IDs, and `BlockInfoCodes`.
- Integration/risk/study: foundational dependency for both bitstream and bitcode layers; numeric stability is critical because these values define the generic container format.

## `sources/llvm-project/llvm/include/llvm/Bitstream/BitCodes.h`
- Purpose: defines the data structures representing abbreviation operands and abbreviation records for LLVM bitstreams.
- Key symbols: `BitCodeAbbrevOp` with literal/encoding dual role and Char6 helpers, and `BitCodeAbbrev` as operand list container.
- Integration/risk/study: this is the vocabulary used by both reader and writer to interpret abbrevs; incorrect `Encoding`/`hasEncodingData` handling would corrupt all abbreviated record parsing.

## `sources/llvm-project/llvm/include/llvm/Bitstream/BitstreamReader.h`
- Purpose: low-level bitstream decoder used across LLVM binary formats, with cursors for raw bit reads and structured block/record traversal.
- Key symbols: `BitstreamBlockInfo`, `SimpleBitstreamCursor`, `BitstreamEntry`, `BitstreamCursor`, and methods for reading fixed/VBR fields, block entry/skip/end, abbrev parsing, record reading, and blockinfo loading.
- Integration/risk/study: heavy use of `Expected/Error` for malformed/truncated streams; alignment, word buffering, and code-size stack are core invariants; clients must manage block scopes correctly when using `AF_DontPopBlockAtEnd`.

## `sources/llvm-project/llvm/include/llvm/Bitstream/BitstreamWriter.h`
- Purpose: low-level bitstream encoder supporting block nesting, abbrev emission, record/blob writing, and limited backpatching.
- Key symbols: `BitstreamWriter` state (`CurBit`, `CurValue`, `CurCodeSize`, block stack, blockinfo table), emit helpers (`Emit`, `EmitVBR`, `EmitRecord*`, `EmitAbbrev`), and block APIs (`EnterSubblock`, `ExitBlock`, `EnterBlockInfoBlock`).
- Integration/risk/study: supports both in-memory and stream-backed output with incremental flushing and backpatching, so buffer/FD interactions are nontrivial; correctness depends on balanced block scopes and accurate size backpatching.

## `sources/llvm-project/llvm/include/llvm/CAS/ActionCache.h`
- Purpose: abstract cache from a pure “action key” to a CAS object result, with support for local or distributed backends.
- Key symbols: `CacheKey` byte-bag wrapper constructible from CAS entities, `ActionCache` interface with `get`, `put`, `validate`, and factory helpers for in-memory/on-disk caches.
- Integration/risk/study: `put` asserts matching hash schema between cache and result CAS context; cache poisoning is explicitly called out if the same action maps to multiple results.

## `sources/llvm-project/llvm/include/llvm/CAS/BuiltinCASContext.h`
- Purpose: concrete `CASContext` for LLVM’s built-in CAS using BLAKE3-based identifiers.
- Key symbols: `HasherT`, `HashType`, `BuiltinCASContext`, schema identifier string `llvm.cas.builtin.v2[BLAKE3]`, `getDefaultContext`, and ID parse/print helpers.
- Integration/risk/study: comments flag future configurability as a missing design point; hash schema identifier is the cross-instance equality gate for `CASID`.

## `sources/llvm-project/llvm/include/llvm/CAS/BuiltinObjectHasher.h`
- Purpose: generic object hashing routine for builtin CAS nodes, parameterized by a hash implementation.
- Key symbols: `BuiltinObjectHasher<HasherT>`, `hashObject` overloads for refs/data and raw hashes/data, `hashFile`, plus private `updateRef`, `updateID`, `updateArray`, `updateSize`.
- Integration/risk/study: object identity includes ref count/order and byte payload lengths encoded little-endian; hash size must match referenced CASID hash size, enforced by assertion.

## `sources/llvm-project/llvm/include/llvm/CAS/BuiltinUnifiedCASDatabases.h`
- Purpose: factories and validation entry points for paired on-disk `ObjectStore` + `ActionCache` instances built on unified builtin CAS storage.
- Key symbols: `createOnDiskUnifiedCASDatabases` and `validateOnDiskUnifiedCASDatabasesIfNeeded`.
- Integration/risk/study: validation API exposes recovery, forced validation, hash checking, and optional out-of-process validator path, which signals operational emphasis on corruption containment.

## `sources/llvm-project/llvm/include/llvm/CAS/CASID.h`
- Purpose: defines CAS identifier abstraction and context-driven equality/printing rules.
- Key symbols: `CASContext`, `CASID`, hash-schema comparison semantics in `operator==`, `toString`, `getHash`, `create`, DenseMap support specialization.
- Integration/risk/study: equality is fast-path by shared context, fallback by schema identifier + hash bytes; empty/tombstone CASIDs use null context and must not leak into normal logic.

## `sources/llvm-project/llvm/include/llvm/CAS/CASNodeSchema.h`
- Purpose: RTTI-enabled base class for higher-level schemas layered on CAS nodes.
- Key symbols: `NodeSchema` with `isRootNode`, `isNode`, and owned `ObjectStore &CAS`.
- Integration/risk/study: schema checks distinguish entry/root nodes from arbitrary internal nodes; consumers build typed views on top of raw CAS objects through this abstraction.

## `sources/llvm-project/llvm/include/llvm/CAS/CASReference.h`
- Purpose: defines lightweight internal references to objects in an `ObjectStore`, separated into unloaded `ObjectRef` and loaded `ObjectHandle`.
- Key symbols: `ReferenceBase`, `ObjectRef`, `ObjectHandle`, DenseMap sentinel support, debug printing, and guarded extraction of internal refs.
- Integration/risk/study: ABI-breaking checks enforce same-store comparisons and extraction; references are intentionally opaque except to `ObjectStore`, allowing lazy loading and compact storage.

## `sources/llvm-project/llvm/include/llvm/CAS/FileOffset.h`
- Purpose: tiny type wrapper around `uint64_t` for file-relative offsets in CAS on-disk code.
- Key symbols: `FileOffset::get`, boolean conversion, default/explicit constructors.
- Integration/risk/study: minimal type-safety helper; zero means “no offset” by `operator bool`.

## `sources/llvm-project/llvm/include/llvm/CAS/MappedFileRegionArena.h`
- Purpose: thread-safe and process-safe bump allocator backed by a memory-mapped sparse file, used for on-disk CAS storage.
- Key symbols: `MappedFileRegionArena`, nested atomic `Header`, static `create`, `allocate`/`allocateOffset`, `data`, `size`, `capacity`, region/file-descriptor state, and fixed 8-byte alignment.
- Integration/risk/study: lifecycle includes file-lock-based initialization/destruction and possible file shrinking; correctness depends on atomic header coordination across processes and careful flush/lock behavior in implementation.

## `sources/llvm-project/llvm/include/llvm/CAS/NamedValuesSchema.h`
- Purpose: declares a CAS schema for an ordered collection of uniquely named child references, plus typed proxy/builder APIs.
- Key symbols: `NamedValuesEntry`, `NamedValuesSchema`, nested `Builder`, and `NamedValuesProxy` with iteration, indexed access, and name lookup.
- Integration/risk/study: names live in the root node so children can be demand-loaded by name; ordering is lexicographic by `Name`, uniqueness is expected rather than encoded in the type system, so builder/constructor behavior is important to verify in implementation.
