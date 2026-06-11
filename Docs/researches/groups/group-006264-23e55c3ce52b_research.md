## `sources/llvm-project/llvm/lib/AsmParser/Parser.cpp`
- Purpose: thin public entry layer from `llvm/AsmParser/Parser.h` into `LLParser`; builds `Module`, `ModuleSummaryIndex`, `Type`, `Constant`, and debug-expression parse helpers from textual LLVM assembly.
- Important symbols: static `parseAssemblyInto(...)` centralizes `SourceMgr` + `MemoryBuffer` setup and invokes `LLParser::Run`; public wrappers include `parseAssembly`, `parseAssemblyFile`, `parseAssemblyWithIndex`, `parseSummaryIndexAssembly*`, `parseConstantValue`, `parseType`, `parseTypeAtBeginning`, `parseDIExpressionBodyAtBeginning`.
- Dependencies: `LLParser`, `MemoryBuffer`, `SourceMgr`, `SMDiagnostic`, `Module`, `ModuleSummaryIndex`, `LLVMContext`, `DebugInfoMetadata`; `DataLayoutCallbackTy` and optional `AsmParserContext` let callers influence parsing/track state.
- Integration role: this is the stable façade used by higher layers and C++ clients; it decides whether parsing targets a full module, summary index only, or standalone IR fragments.
- Risks: ownership and context behavior differ by entry point; some paths create a temporary `LLVMContext` when no `Module` exists; wrappers return `nullptr`/`{nullptr,nullptr}` on parse failure rather than rich `Error`; `parseType` explicitly errors on trailing junk while `parseTypeAtBeginning` does not.
- Study notes: follow `LLParser::Run` and the standalone parse methods to understand actual grammar/diagnostics; note the explicit `UpgradeDebugInfo` toggles for compatibility-sensitive callers.

## `sources/llvm-project/llvm/lib/BinaryFormat/AMDGPUMetadataVerifier.cpp`
- Purpose: schema verifier for AMDGPU HSA metadata V3 stored as MsgPack documents.
- Important symbols: `MetadataVerifier::verifyScalar`, `verifyInteger`, `verifyArray`, `verifyEntry`, `verifyScalarEntry`, `verifyIntegerEntry`, plus domain-specific `verifyKernelArgs`, `verifyKernel`, and top-level `verify`.
- Dependencies: `msgpack::DocNode`/`MapDocNode`, `StringSwitch`, `function_ref`; validator logic is string-enum based and relies on in-place `DocNode::fromString` coercion when `Strict` is false.
- Integration role: validates metadata structure and enumerated values before downstream AMDGPU consumers trust the document.
- Risks: non-strict mode mutates nodes during verification by coercing strings into typed scalars; accepted keys are hardcoded, so schema drift requires code edits; verification only checks shape/value membership, not cross-field semantic consistency.
- Study notes: the accepted `.value_kind`, `.address_space`, access-mode, language, and required kernel fields are effectively the visible V3 schema.

## `sources/llvm-project/llvm/lib/BinaryFormat/CMakeLists.txt`
- Purpose: declares the `LLVMBinaryFormat` component library and its compilation units.
- Important configuration: source list includes format helpers for COFF, ELF, Mach-O, Wasm, XCOFF, MsgPack, DXContainer, SFrame, and AMDGPU metadata; `ADDITIONAL_HEADER_DIRS` points at `llvm/BinaryFormat`; `LINK_COMPONENTS` are `Support` and `TargetParser`.
- Dependencies: build-time aggregation point for all files in this subset.
- Integration role: determines what code lands in the `LLVMBinaryFormat` library and what LLVM components it may depend on.
- Risks: missing a new source here silently excludes functionality from the library; link component list constrains allowable dependencies.
- Study notes: this file is the quickest map of the BinaryFormat subsystem surface.

## `sources/llvm-project/llvm/lib/BinaryFormat/COFF.cpp`
- Purpose: encodes COFF long section-name string-table offsets into the fixed-width section name field.
- Important symbols: `Max7DecimalOffset`, `MaxBase64Offset`, internal `encodeBase64StringEntry`, public `llvm::COFF::encodeSectionName`.
- Dependencies: `COFF::NameSize`, `SmallVector`, `Twine`, `memcpy`; behavior depends on COFF section-name encoding rules.
- Integration role: utility for writers/emitters that must serialize section names referencing the COFF string table.
- Risks: caller must provide an adequately sized output buffer; the function does not null-terminate; offsets above `MaxBase64Offset` are rejected; partial overwrite semantics mean caller should initialize the destination if full padding matters.
- Study notes: encoding is decimal for offsets up to 7 digits, then `//` plus 6 base64 chars.

## `sources/llvm-project/llvm/lib/BinaryFormat/DXContainer.cpp`
- Purpose: validation and enum-name tables for DirectX container/DXIL-related constants.
- Important symbols: `isValidParameterType`, `isValidRangeType`, `isValidShaderVisibility`, sampler/address/comparison/border validators, generic `isValidFlags`, `parsePartType`, `isDebugProgramPart`, `getProgramPartName`, `ShaderHash::isPopulated`, and many `get*()` enum-table accessors.
- Dependencies: generated constant lists from `DXContainerConstants.def`, `StringSwitch`, `EnumEntry`, `NextPowerOf2`, DXIL/DXBC enum types.
- Integration role: shared helper layer for parsers, printers, validators, and tooling that need symbolic DXContainer names and lightweight validity checks.
- Risks: validity checks are mostly range/bitmask based and may accept reserved combinations; correctness is tightly coupled to the `.def` file contents; `ShaderHash::isPopulated` treats any nonzero flags or digest bytes as “present”.
- Study notes: most of this file is macro-driven table generation; inspect the `.def` file for the real authoritative enum inventory.

## `sources/llvm-project/llvm/lib/BinaryFormat/Dwarf.cpp`
- Purpose: central DWARF enum/string/metadata utility implementation for tags, attributes, forms, ops, languages, CFA ops, address spaces, and size/version/vendor queries.
- Important symbols: many bidirectional mappers such as `TagString/getTag`, `AttributeString`, `FormEncodingString`, `OperationEncodingString/getOperationEncoding`, `LanguageString/getLanguage`, `AttributeValueString`, `getFixedFormByteSize`, `isValidFormForVersion`, `AddressSpaceString`; `EnumTraits<...>::StringFn` exports common stringifiers.
- Dependencies: `Dwarf.def` drives most switch expansion; uses `StringSwitch`, `Triple`, `llvm_unreachable`, `std::optional`.
- Integration role: foundational lookup layer for DWARF readers, writers, assemblers, printers, verifiers, and debug-info diagnostics across LLVM.
- Risks: correctness is definition-file driven; many unknown/default paths return empty strings or `0`, so callers must distinguish “invalid” from “not printable”; some logic is target-sensitive (`CallFrameString`, `AddressSpaceString`) and depends on `Triple`.
- Study notes: `LanguageDescription(Name, Version)` embeds notable policy for versioned language branding; `getFixedFormByteSize` is a compact summary of fixed-vs-variable DWARF form storage behavior.

## `sources/llvm-project/llvm/lib/BinaryFormat/ELF.cpp`
- Purpose: maps between ELF machine/OSABI encodings and human/triple-derived names.
- Important symbols: `convertArchNameToEMachine`, `convertTripleArchTypeToEMachine`, `convertEMachineToArchName`, `convertNameToOSABI`, `convertOSABIToName`.
- Dependencies: `ELF.h`, `StringSwitch`, `Triple::ArchType`.
- Integration role: shared normalization for assemblers, object writers/readers, and CLI tooling that need textual/encoded ELF architecture and OSABI conversions.
- Risks: mapping tables are hand-maintained and asymmetric in places; `convertTripleArchTypeToEMachine` maps `ppc64` to `EM_PPC` rather than `EM_PPC64`; defaults collapse to `EM_NONE`/`none`, so silent fallback is possible.
- Study notes: architecture-name parsing lowercases input first, while reverse mapping sometimes emits mixed-case strings such as `"AArch64"`.

## `sources/llvm-project/llvm/lib/BinaryFormat/MachO.cpp`
- Purpose: derives Mach-O CPU type and subtype values from LLVM `Triple`.
- Important symbols: subtype helpers `getX86SubType`, `getARMSubType`, `getARM64SubType`, `getPowerPCSubType`, `getRISCVSubType`; error helper `unsupported`; public `MachO::getCPUType`, `getCPUSubType`, and pointer-auth overload of `getCPUSubType`.
- Dependencies: `MachO.h`, `Triple`, `ARMTargetParser`, LLVM `Expected`/`Error`.
- Integration role: canonical triple-to-header encoding logic for Mach-O emitters and tools.
- Risks: support is intentionally narrow; non-Mach-O triples are rejected; ARM defaults unknown variants to `CPU_SUBTYPE_ARM_V7`; pointer-auth ABI versioning is only allowed on `arm64e` and restricted to 4 bits.
- Study notes: subtype selection depends on parsed ARM architecture strings rather than only broad triple arch classes.

## `sources/llvm-project/llvm/lib/BinaryFormat/Magic.cpp`
- Purpose: file-type sniffing from leading bytes or a file path, returning `file_magic`.
- Important symbols: local `startswith`, overloaded `identify_magic(StringRef)` and `identify_magic(const Twine&, file_magic&)`.
- Dependencies: binary format headers for COFF/Mach-O constants, endian helpers, `MemoryBuffer`, platform `unistd.h`/`io.h`.
- Integration role: common front door for format auto-detection used across object/bitcode/archive tooling.
- Risks: heuristics are intentionally shallow and prefix-based; some formats overlap and require extra disambiguation; unsupported or truncated inputs return `unknown`; Mach-O `type` extraction appears byte-assembled manually, so correctness depends on exact header layout assumptions.
- Study notes: recognizes LLVM-specific artifacts too: bitcode, clang AST, offload bundles/binaries, DXBC, TAPI, PDB, minidump, SPIR-V, Wasm, XCOFF.

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackDocument.cpp`
- Purpose: in-memory MsgPack DOM implementation with mutation, deep-copy, read-from-blob, and write-to-blob support.
- Important symbols: `DocNode::convertToArray/Map`, `MapDocNode::find` and `operator[]` overloads, `ArrayDocNode::operator[]`, scalar assignment operators, recursive `operator==`, `Document::copyNode`, `Document::readFromBlob`, `Document::writeToBlob`.
- Dependencies: `MsgPackDocument.h`, `MsgPackWriter.h`, `msgpack::Reader`, `SmallVector`, `function_ref`.
- Integration role: shared document abstraction for AMDGPU metadata and YAML bridging; supports low-allocation parsing/editing/serialization compared with older MsgPack types.
- Risks: string nodes may alias source blob memory for the document lifetime; merge callback in `readFromBlob` must preserve container kind invariants; unsupported MsgPack kinds (`Raw`/`Extension`) fail reads; map key/value handling depends on `DocNode` comparison semantics across documents.
- Study notes: `readFromBlob` can accumulate multiple top-level objects into an array when `Multi` is true; `copyNode` forces copy-on-string/binary to detach from the source document.

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackDocumentYAML.cpp`
- Purpose: YAML I/O adapter for `msgpack::Document` and scalar conversion/tagging logic.
- Important symbols: `DocNode::toString`, `DocNode::fromString`, `ScalarDocNode::getYAMLTag`, YAML trait specializations for `PolymorphicTraits<DocNode>`, `TaggedScalarTraits<ScalarDocNode>`, `CustomMappingTraits<MapDocNode>`, `SequenceTraits<ArrayDocNode>`, plus `Document::toYAML` and `fromYAML`.
- Dependencies: `YAMLTraits`, `MsgPackDocument`; scalar parsing relies on LLVM YAML scalar traits.
- Integration role: lets MsgPack documents round-trip through human-readable YAML for testing, tooling, or schema inspection.
- Risks: tag resolution is policy-heavy; untagged booleans use JSON-schema-style `"true"/"false"` only; `fromString` copies strings into document storage but other scalar conversions mutate node type aggressively; binary values are not specially represented here beyond generic scalar trait handling.
- Study notes: ambiguity avoidance is handled by emitting YAML tags only when plain `toString()` would round-trip to a different scalar kind.

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackReader.cpp`
- Purpose: low-level streaming MessagePack decoder producing `msgpack::Object`.
- Important symbols: constructors from `MemoryBufferRef`/`StringRef`, `Reader::read`, templated helpers `readRaw`, `readInt`, `readUInt`, `readLength`, `readExt`, and raw/ext constructors `createRaw`, `createExt`.
- Dependencies: `MsgPack.h`, endian helpers, LLVM `Expected`/`StringError`.
- Integration role: binary parser underpinning the higher-level MsgPack document reader.
- Risks: error strings are coarse and some wording is reused inaccurately (`readUInt` reports `"Invalid Int..."`); reader exposes raw `StringRef`/payload slices into the input buffer, so caller must manage lifetime; unsupported first bytes produce hard failure.
- Study notes: fixint/fixstr/fixarray/fixmap handling is done via bit masks after the explicit opcode switch, matching MsgPack wire layout.

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackWriter.cpp`
- Purpose: low-level MessagePack encoder for scalars, strings, binaries, containers, and extensions.
- Important symbols: `Writer::writeNil`, overloads for `bool`, `int64_t`, `uint64_t`, `double`, `StringRef`, `MemoryBufferRef`, plus `writeArraySize`, `writeMapSize`, `writeExt`.
- Dependencies: `MsgPack.h`, endian writer wrapper, `<cmath>`.
- Integration role: serializer used by `Document::writeToBlob` and any other code needing LLVM’s MsgPack emission.
- Risks: float emission chooses `Float32` whenever the value lies in the `float` range, despite the comment claiming “no loss of precision”; compatible mode forbids bin format and changes string opcode selection; oversized payloads assert rather than returning recoverable errors.
- Study notes: integer encoding follows compactest fitting opcode; container size methods choose fix/16/32 encodings by length thresholds.

## `sources/llvm-project/llvm/lib/BinaryFormat/SFrame.cpp`
- Purpose: exposes enum-name tables for SFrame metadata constants.
- Important symbols: `getVersions`, `getFlags`, `getABIs`, `getFRETypes`, `getFDETypes`, `getAArch64PAuthKeys`, `getFREOffsets`, `getBaseRegisters`.
- Dependencies: `SFrame.h`, `ScopedPrinter`, and `SFrameConstants.def`.
- Integration role: supports pretty-printing/inspection of SFrame unwind metadata and related ABI fields.
- Risks: this is table-only code; behavior quality entirely tracks the `.def` inventory and consumers’ interpretation.
- Study notes: `getBaseRegisters` is the only non-generated table here and currently exposes just `FP` and `SP`.

## `sources/llvm-project/llvm/lib/BinaryFormat/Wasm.cpp`
- Purpose: stringification and small property helpers for Wasm symbol, relocation, and section enums.
- Important symbols: `toString(WasmSymbolType)`, `relocTypetoString`, `sectionTypeToString`, `relocTypeHasAddend`.
- Dependencies: `Wasm.h` and `WasmRelocs.def`.
- Integration role: shared descriptive layer for Wasm object readers/writers/dumpers.
- Risks: unknown values call `llvm_unreachable`, so callers must only pass validated enums; `relocTypeHasAddend` is a curated whitelist that must stay synced with relocation definitions.
- Study notes: section names are emitted without the `WASM_SEC_` prefix, unlike symbol names.

## `sources/llvm-project/llvm/lib/BinaryFormat/XCOFF.cpp`
- Purpose: XCOFF stringification and traceback/CPU helper logic for AIX/PowerPC object metadata.
- Important symbols: `getMappingClassString`, `getRelocationTypeString`, `getNameForTracebackTableLanguageId`, `getCpuID`, `getTCPUString`, `parseParmsType`, `getExtendedTBTableFlagString`, `parseParmsTypeWithVecInfo`, `parseVectorParmsType`.
- Dependencies: `XCOFF.h`, `PPCTargetParser`, `StringSwitch`, `Error` utilities.
- Integration role: used by XCOFF assemblers, readers, and dumpers to decode traceback tables and architecture identifiers.
- Risks: parameter-type parsers encode ABI-specific bitfield assumptions and reject mismatched counts; some mappings intentionally coalesce many CPU names to common IDs; unknown enums often stringify as `"Unknown"`/`"INVALID"` rather than erroring.
- Study notes: the traceback parameter parsing functions are especially ABI-relevant and worth reading alongside the bitmask constants in `TracebackTable`.

## `sources/llvm-project/llvm/lib/Bitcode/CMakeLists.txt`
- Purpose: declares Bitcode library subdirectories.
- Important configuration: only `Reader` and `Writer` are added from this level.
- Dependencies: build-graph entry point for the Bitcode subtree visible here.
- Integration role: separates bitcode implementation into dedicated reader/writer components rather than one monolithic target at this directory level.
- Risks: structural only; omissions here prevent subcomponents from building.
- Study notes: for this work item, only the `Reader` subtree source is visible.

## `sources/llvm-project/llvm/lib/Bitcode/Reader/BitReader.cpp`
- Purpose: C API shims for parsing LLVM bitcode eagerly or lazily into `Module`.
- Important symbols: `LLVMParseBitcode*`, `LLVMParseBitcodeInContext*`, `LLVMGetBitcodeModule*`, `LLVMGetBitcodeModuleInContext*`; these bridge `LLVMMemoryBufferRef`/`LLVMModuleRef`/`LLVMContextRef` to C++ `MemoryBuffer`, `Module`, and `LLVMContext`.
- Dependencies: C API headers, `BitcodeReader.h`, `Module`, `MemoryBuffer`, `Expected`, `ErrorOr`, `expectedToErrorOrAndEmitErrors`, `strdup`.
- Integration role: ABI-stable frontend used by external C consumers and bindings.
- Risks: old-style APIs allocate error strings with `strdup`, so callers must free them per C API conventions; lazy APIs transfer/conditionally release memory-buffer ownership carefully; error fidelity differs between `*2` variants and older message-returning variants.
- Study notes: the `*2` functions suppress explicit message strings and use `expectedToErrorOrAndEmitErrors`, while the older forms capture the first formatted error message manually.

## `sources/llvm-project/llvm/lib/Bitcode/Reader/BitcodeAnalyzer.cpp`
- Purpose: structural analyzer/dumper for LLVM bitstreams, including statistics, symbolic names, optional blob decoding, and module-hash verification.
- Important symbols: `GetBlockName`, `GetCodeName`, `ReadSignature`, `analyzeHeader`, `decodeMetadataStringsBlob`, `BitcodeAnalyzer::analyze`, `printStats`, `parseBlock`; helper `reportError`, `printSize`, `canDecodeBlob`.
- Dependencies: `BitcodeAnalyzer.h`, `BitcodeReader.h`, `LLVMBitCodes.h`, `BitstreamReader`, `SHA1`, `Format`, `BitstreamBlockInfo`.
- Integration role: diagnostic/tooling layer for inspecting raw bitcode structure, block/record frequencies, embedded blockinfo, and wrapper headers.
- Risks: symbolic decoding is heavily table-driven and incomplete outside known stream types; many malformed conditions return generic string errors; blob decoding is special-cased only for metadata strings; hash checking depends on exact byte-range reconstruction around `MODULE_CODE_HASH`.
- Study notes: `parseBlock` is the core traversal engine; it tracks per-block stats, abbreviations, nested blocks, printable blob dumps, metadata index offset validation, and optional symbolic names from both built-in tables and external blockinfo streams.
