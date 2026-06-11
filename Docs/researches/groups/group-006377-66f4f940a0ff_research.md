## `sources/llvm-project/llvm/lib/ProfileData/PGOCtxProfReader.cpp`
Purpose: reads LLVM contextual PGO bitstream data into `PGOCtxProfile`, including root contexts, nested callsite contexts, flat profiles, and YAML conversion for inspection. Key symbols are `PGOCtxProfileReader::{readMetadata, readProfile, loadContexts, loadFlatProfiles, loadProfiles}`, `PGOCtxProfContext::getOrEmplace`, and the local `toYaml(...)` overloads.

Dependencies: LLVM bitstream cursor APIs, `InstrProfError`, block/record enums from `PGOCtxProfWriter.h`, and YAML low-level output APIs. Integration role: this is the consumer side of the custom ctx-prof binary format used during IPO/profile maintenance. Risks/study notes: the parser tolerates unknown records but is strict about structure and duplicates; `tryGetNextKnownBlockID` swallows cursor errors via `consumeError`, and YAML serialization assumes non-empty callsite maps when computing the max callsite index.

## `sources/llvm-project/llvm/lib/ProfileData/PGOCtxProfWriter.cpp`
Purpose: emits contextual PGO profiles to LLVM bitstream and reconstructs bitstream from a YAML representation. Important pieces are `PGOCtxProfileWriter` construction/block-info setup, `writeContextual`, `writeNode`, `writeSubcontexts`, `writeFlat`, and YAML deserialization helpers `Serializable*Representation` plus `createNode(...)`.

Dependencies: `CtxInstrContextNode.h` runtime node layout, LLVM command-line option `ctx-prof-include-empty`, bitstream writer APIs, and YAML mapping traits. Integration role: producer for the format that `PGOCtxProfReader.cpp` consumes, including testing/debugging workflows through YAML round-tripping. Risks/study notes: emission order is semantically important because parent/child context structure is encoded by nesting; empty/all-zero profiles are filtered unless overridden, and YAML reconstruction uses manual arena-style `unique_ptr<char[]>` storage plus placement-new, so layout assumptions around `ContextNode::getAllocSize` matter.

## `sources/llvm-project/llvm/lib/ProfileData/ProfileSummaryBuilder.cpp`
Purpose: computes hot/cold profile summaries for instrumentation and sample profiles. Important symbols/config are the hidden CLI knobs `profile-summary-*`, `UseContextLessSummary`, `DefaultCutoffs`, `ZeroCutoffEntry`, and builder methods such as `computeDetailedSummary`, `getHotCountThreshold`, `InstrProfSummaryBuilder::addRecord`, and `SampleProfileSummaryBuilder::computeSummaryForProfiles`.

Dependencies: `ProfileSummary`, `InstrProf`, `SampleProf`, `ProfileConverter::flattenProfile`, and APInt arithmetic for percentile threshold computation. Integration role: central threshold computation used by later optimization decisions that depend on profile hotness. Risks/study notes: CS sample profiles are flattened by default before thresholding to avoid artificially low hotness thresholds; percentile handling is exact but assumes sorted frequency maps and can `report_fatal_error` if summary cutoffs are inconsistent.

## `sources/llvm-project/llvm/lib/ProfileData/SampleProf.cpp`
Purpose: defines core sample-profile data behavior: error category/messages, serialization helpers, pretty-printing, symbol-list handling, context trimming/merging, and CS-to-base-profile conversion. Important symbols include `sampleprof_category`, `serializeTypeMap`, `SampleRecord::{merge,serialize}`, `FunctionSamples::{print,findFunctionSamples,findFunctionSamplesAt,findAllNames}`, `ProfileSymbolList::{read,write}`, `SampleContextTrimmer::trimAndMergeColdContextProfiles`, and `ProfileConverter`.

Dependencies: debug metadata, pseudo-probe utilities, `SampleProfReader.h`, LEB128 encoding, command-line opts `profile-symbol-list-cutoff` and `generate-merged-base-profiles`. Integration role: shared implementation layer underpinning both sample-profile readers/writers and context-sensitive profile transformations. Risks/study notes: many behaviors are gated by mutable global statics on `FunctionSamples`; context conversion mutates `ProfileMap` while walking the constructed trie, and name matching falls back to “largest total samples” only for indirect calls with empty callee name.

## `sources/llvm-project/llvm/lib/ProfileData/SampleProfReader.cpp`
Purpose: implements text, raw-binary, ext-binary, and GCC AutoFDO sample-profile readers plus format detection and remapping setup. Important symbols/config are `SampleProfileReader::{create,computeSummary,dump,dumpJson}`, text parsers `ParseHead/ParseLine`, binary helpers `readNumber/readProfile/readFuncProfile`, ext-binary section readers `readOneSection/readFuncOffsetTable/readFuncProfiles/readFuncMetadata`, GCC reader methods, and hidden option `profile-isfs`.

Dependencies: memory buffers, zlib decompression, JSON, LEB128, module/VFS support, remapping via `SymbolRemappingReader`, and many `FunctionSamples` global flags. Integration role: main ingestion path from profile artifacts into LLVM’s in-memory `SampleProfileMap`, including selective loading for module-guided ext-binary reads. Risks/study notes: parsing is format-specific and stateful; many code paths mutate global profile mode flags, offset tables are interpreted differently for CS/MD5/remapped profiles, and text parsing relies on indentation/colon heuristics that are intentionally permissive for mangled/unmangled symbol mixtures.

## `sources/llvm-project/llvm/lib/ProfileData/SampleProfWriter.cpp`
Purpose: writes sample profiles in text, raw-binary, and ext-binary formats, with optional pruning to meet output size targets. Important symbols/config are `SampleProfileWriter::{write,writeWithSizeLimitInternal,create}`, `DefaultFunctionPruningStrategy`, raw-binary `writeHeader/writeBody/writeSummary`, ext-binary section machinery `markSectionStart/addNewSection/writeOneSection/writeSecHdrTable`, and hidden option `extbinary-write-vtable-type-prof`.

Dependencies: compression/zlib, endian utilities including a local `SeekableWriter` for patching section tables, MD5/name-table logic, and profile-summary computation. Integration role: producer counterpart to `SampleProfReader.cpp`, including advanced ext-binary layouts (`DefaultLayout`, `CtxSplitLayout`) and metadata/offset tables for fast selective loading. Risks/study notes: format choice is constrained for CS/probe profiles, ext-binary section ordering is split between physical write order and logical header layout, and correctness depends on deterministic name/context table stabilization plus matching flag semantics with the reader.

## `sources/llvm-project/llvm/lib/ProfileData/SymbolRemappingReader.cpp`
Purpose: parses text symbol-remapping files used to canonicalize Itanium manglings during profile lookup. Important symbols are `SymbolRemappingReader::read`, `SymbolRemappingParseError`, and the `ItaniumManglingCanonicalizer::FragmentKind` / `EquivalenceError` mapping logic.

Dependencies: `line_iterator`, `MemoryBuffer`, `StringSwitch`, and the canonicalizer implementation behind `Canonicalizer.addEquivalence`. Integration role: preprocessing support for sample-profile readers/remappers so profile names can be matched after ABI/name changes. Risks/study notes: format is intentionally strict (`kind old new` with exactly three tokens), and ordering matters because reusing manglings in conflicting earlier remaps is rejected with a diagnostic.

## `sources/llvm-project/llvm/lib/Remarks/BitstreamRemarkParser.cpp`
Purpose: implements parsing of LLVM bitstream remark containers, including metadata-only containers that point to external remark files. Important symbols are the helper error formatter, `BitstreamBlockParserHelperBase` diagnostics, `BitstreamMetaParserHelper::parseRecord`, `BitstreamRemarkParserHelper::{parseRecord,handleRecord,parseNext}`, `BitstreamParserHelper::{parseMeta,parseRemark}`, and `BitstreamRemarkParser::{next,parseMeta,processRemark}`.

Dependencies: bitstream cursor APIs, `BitstreamRemarkContainer` constants, string tables, `MemoryBuffer`, and filesystem path joining for external files. Integration role: the concrete bitstream parser behind the generic remarks parser factory and linker. Risks/study notes: version mismatches are surfaced early from metadata, late meta blocks are optional only when there are no remarks, and parsing external remark files replaces parser state recursively, so container-type consistency is critical.

## `sources/llvm-project/llvm/lib/Remarks/BitstreamRemarkParser.h`
Purpose: declares the parser helper hierarchy for remark bitstreams and the concrete `BitstreamRemarkParser`. Important types are `BitstreamBlockParserHelperBase`, templated `BitstreamBlockParserHelper<Derived>`, `BitstreamMetaParserHelper`, `BitstreamRemarkParserHelper`, `BitstreamParserHelper`, and factory `createBitstreamParserFromMeta`.

Dependencies: `BitstreamReader`, remark container/format/string-table APIs, and LLVM `Error`/`formatv`. Integration role: organizes parsing into reusable block-scoped helpers that share cursor state but isolate per-block validation. Risks/study notes: the CRTP helper expects derived classes to implement record parsing correctly; parser state is spread across `optional` fields and must be reset between remark blocks via `parseNext`.

## `sources/llvm-project/llvm/lib/Remarks/BitstreamRemarkSerializer.cpp`
Purpose: serializes LLVM remarks into the bitstream remark container format, including metadata-only sidecar files and late string-table emission. Important symbols are `BitstreamRemarkSerializerHelper::{setupBlockInfo,emitMetaBlock,emitLateMetaBlock,emitRemark}`, block-info setup helpers `initBlock/setRecordName`, and `BitstreamRemarkSerializer` / `BitstreamMetaSerializer`.

Dependencies: `BitstreamWriter`, abbrev construction, `StringTable`, `Remark`, and `ScopeExit` for balanced block exits. Integration role: producer counterpart to the bitstream parser; it defines the on-disk record/block layout and abbreviation choices. Risks/study notes: metadata and remarks are emitted in two phases because the string table is finalized late; external-container mode intentionally omits the string table and remark version records from the metadata-only file.

## `sources/llvm-project/llvm/lib/Remarks/CMakeLists.txt`
Purpose: builds the `LLVMRemarks` component library from parser, serializer, linker, streamer, and format/string-table sources. Important configuration: `LINK_COMPONENTS` are `BitstreamReader` and `Support`, and `DEPENDS` includes `intrinsics_gen`.

Dependencies/integration: this is the build glue that exposes the remarks subsystem as a reusable LLVM component. Study note: only `BitstreamReader` and `Support` are linked explicitly here, so other functionality used by sources is expected through transitive component structure or headers-only use.

## `sources/llvm-project/llvm/lib/Remarks/Remark.cpp`
Purpose: implements `Remark`, `Argument`, and `RemarkLocation` printing helpers plus the C API accessors for parsed remarks. Important symbols are `Remark::getArgsAsMsg`, `Remark::getArgByKey`, `print` methods, and the `LLVMRemark*` extern "C" accessor/disposal functions.

Dependencies: `StringRef`/`ArrayRef`, C binding wrapping macros, and remark data model headers. Integration role: bridges C++ remark objects to the stable C API used by external tools, while also providing simple textual inspection methods. Risks/study notes: the C iterator API for arguments reinterprets `ArrayRef` iterators/pointers directly, so lifetime is tied to the owning `Remark`.

## `sources/llvm-project/llvm/lib/Remarks/RemarkFormat.cpp`
Purpose: parses user-selected remark formats and auto-detects format from magic bytes. Important symbols are `parseFormat`, `magicToFormat`, and `detectFormat`.

Dependencies: `StringSwitch` and bitstream/YAML container magic constants. Integration role: shared format-selection layer used by parser/serializer factories. Risks/study notes: YAML detection is heuristic (`--- ` or remarks YAML metadata magic), whereas empty input is treated as a valid bitstream file during auto-detection.

## `sources/llvm-project/llvm/lib/Remarks/RemarkLinker.cpp`
Purpose: links together remarks from buffers or object-file sections, deduplicates/internalizes strings, and reserializes a combined stream. Important symbols are `getRemarksSectionContents`, `RemarkLinker::{link,keep,serialize,setExternalFilePrependPath}`.

Dependencies: object-file section APIs, parser/serializer factories, and `StringTable` internalization. Integration role: higher-level remarks aggregation utility, especially for reading embedded object-file remark sections and emitting merged output. Risks/study notes: section-name support is Mach-O only in this snippet (`__remarks`); ELF is explicitly unsupported here.

## `sources/llvm-project/llvm/lib/Remarks/RemarkParser.cpp`
Purpose: implements generic remark parser factories, parsed string-table lookup, and the C API parser wrapper. Important symbols are `ParsedStringTable`, `createRemarkParser`, `createRemarkParserFromMeta`, `EndOfFileError`, local `CParser`, and `LLVMRemarkParser*` functions.

Dependencies: bitstream and YAML concrete parsers, C bindings, and format detection. Integration role: dispatch layer that hides concrete parser formats from clients and exposes unified C/C++ iteration semantics. Risks/study notes: `CParser` uses `cantFail(createRemarkParser(...))`, so construction assumes format selection is valid at that point; `ParsedStringTable` stores offsets only and relies on the original backing buffer remaining alive.

## `sources/llvm-project/llvm/lib/Remarks/RemarkSerializer.cpp`
Purpose: implements generic serializer factories for YAML and bitstream remarks, with optional prebuilt string-table injection. Important symbols are the two `createRemarkSerializer` overloads.

Dependencies: concrete `BitstreamRemarkSerializer` and `YAMLRemarkSerializer`. Integration role: small dispatch layer mirroring `RemarkParser.cpp`, used by linkers/streamers and other clients. Study note: `Format::Auto` is invalid for serialization; callers must choose an explicit output encoding.

## `sources/llvm-project/llvm/lib/Remarks/RemarkStreamer.cpp`
Purpose: owns the active remark serializer during compilation and applies pass-name filtering / section-emission policy. Important symbols/config are CLI opt `remarks-section`, `RemarkStreamer::{setFilter,matchesFilter,needsSection,wantsSection}`, and destructor assertion semantics.

Dependencies: regex filtering and the serializer interface. Integration role: runtime emission policy object for optimization remarks, deciding both which passes emit and whether sidecar/object sections should be produced. Risks/study notes: destruction asserts that finalization happened earlier, and section emission defaults to enabled for bitstream output even when the flag is unset.

## `sources/llvm-project/llvm/lib/Remarks/RemarkStringTable.cpp`
Purpose: implements the runtime remark string table used during serialization/linking. Important symbols are `StringTable::{add,internalize,serialize}` and the constructor from `ParsedStringTable`.

Dependencies: remark model types and parsed string table lookup. Integration role: deduplicates repeated strings across remarks and assigns stable indices for bitstream serialization. Risks/study notes: `internalize` mutates `StringRef` fields in-place to point at interned storage; this is efficient but ties remark string lifetimes to the table.

## `sources/llvm-project/llvm/lib/Remarks/YAMLRemarkParser.cpp`
Purpose: parses YAML remarks and YAML remark metadata headers that may redirect to an external file. Important symbols are `YAMLParseError`, metadata helpers `parseMagic/parseVersion/parseStrTabSize`, factory `createYAMLParserFromMeta`, and `YAMLRemarkParser::{parseRemark,parseType,parseDebugLoc,parseArg,next}`.

Dependencies: YAML parser/stream APIs, `SourceMgr` diagnostics, endianness helpers for metadata header decoding, and filesystem path helpers. Integration role: concrete YAML parser behind the generic remark parser APIs. Risks/study notes: YAML parsing is strict about unknown keys and incomplete nodes; metadata mode still parses a legacy zero-length string-table field, and any parse error forces iteration to end to avoid consuming garbage.

## `sources/llvm-project/llvm/lib/Remarks/YAMLRemarkParser.h`
Purpose: declares `YAMLParseError`, `YAMLRemarkParser`, and metadata-aware factory creation. Important members are stored parser state (`LastErrorMessage`, `SourceMgr`, `yaml::Stream`, iterator, `SeparateBuf`) and protected parsing helpers for scalars, debug locations, and arguments.

Dependencies: YAML parser, memory buffers, remark model/parser base classes, and LLVM `Error`. Integration role: header counterpart to the YAML parser implementation, exposing the C++ parser type and factory entrypoint. Study note: the parser is output-focused in sibling serializer code, but this parser is fully manual rather than YAMLTraits-based.

## `sources/llvm-project/llvm/lib/Remarks/YAMLRemarkSerializer.cpp`
Purpose: serializes remarks to YAML and emits YAML metadata sidecars for external-file mode. Important symbols are YAML mapping/block-scalar traits for `Remark*`, `RemarkLocation`, `Argument`, `YAMLRemarkSerializer::emit`, `YAMLMetaSerializer::emit`, and helpers `emitMagic/emitVersion/emitExternalFile`.

Dependencies: YAMLTraits, endian helpers for the metadata prefix, `StringTable`, and filesystem path canonicalization. Integration role: producer counterpart to `YAMLRemarkParser.cpp`, including legacy metadata header emission for external remark files. Risks/study notes: serialization is output-only and uses `const_cast` to satisfy YAMLTraits APIs; multiline argument values are emitted as block scalars to preserve newlines.

## `sources/llvm-project/llvm/lib/SandboxIR/Argument.cpp`
Purpose: provides debug-only printing/dumping hooks for SandboxIR `Argument`. Important symbols are `Argument::printAsOperand` and `Argument::dumpOS`, both compiled only under `!NDEBUG`.

Dependencies: common printing helpers defined on the base SandboxIR value hierarchy. Integration role: minimal adapter so SandboxIR arguments participate in debug dumps consistently with other IR wrappers. Study note: there is no non-debug runtime logic here.

## `sources/llvm-project/llvm/lib/SandboxIR/BasicBlock.cpp`
Purpose: implements SandboxIR basic-block iteration, parent lookup, LLVM IR to SandboxIR construction, terminator/front/back access, and debug verification/dumping. Important symbols are `BBIterator::{operator++,operator--,getNodeParent}`, `BasicBlock::{buildBasicBlockFromLLVMIR,begin,getParent,getTerminator,front,back}`, and debug-only `dumpOS/verify`.

Dependencies: SandboxIR `Context`, `Function`, `Instruction`, plus underlying LLVM `BasicBlock`/`Instruction` APIs. Integration role: core structural wrapper translating raw LLVM basic blocks into SandboxIR values while handling grouped SandboxIR instructions that may represent multiple LLVM IR instructions via `getNumOfIRInstrs()`. Risks/study notes: iterator arithmetic depends on accurate multi-instruction span counts; debug dump has a “crash-proof mode” for partially mapped blocks, which is a sign that incremental/mixed mapping states are expected during construction.

## `sources/llvm-project/llvm/lib/SandboxIR/CMakeLists.txt`
Purpose: builds the `LLVMSandboxIR` component library from the SandboxIR wrapper implementation files. Important configuration: links against `Core`, `Support`, and `Analysis`, and exposes headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/Transforms/SandboxIR`.

Dependencies/integration: this is the build entry for the SandboxIR subsystem, indicating it sits on top of core LLVM IR plus analysis utilities. Study note: the component list shows `BasicBlock.cpp` and `Argument.cpp` are part of a broader wrapper graph including `Context`, `Instruction`, `Module`, and pass infrastructure.
