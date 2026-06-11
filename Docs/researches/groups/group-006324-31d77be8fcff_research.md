## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFVerifier.cpp`
- Purpose: core DWARF consistency checker for `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_names`, Apple accelerator tables, string-offset tables, and various DIE/range/reference invariants.
- Important symbols: `DWARFVerifier`, nested `DieRangeInfo`, `verifyUnitHeader`, `verifyUnitContents`, `verifyDieRanges`, `verifyDebugInfoAttribute`, `verifyDebugInfoForm`, `verifyDebugNames*`, `verifyDebugStrOffsets`, and `OutputCategoryAggregator`.
- Dependencies: high-level DWARF model types (`DWARFContext`, `DWARFUnit`, `DWARFDie`, `DWARFDebugLine`, `DWARFDebugNames`, `DWARFExpression`), `DataExtractor`/`DWARFDataExtractor`, `IntervalMap`, `Parallel`, JSON/file output, and colorized diagnostics.
- Integration role: this is the semantic validation layer over parsed DWARF; it relies on parser APIs to extract DIEs/tables and reports categorized failures, optionally aggregated or serialized as JSON.
- Risks: concurrency requires careful locking only around shared error aggregation; some code paths intentionally suppress/consume parser errors for DWO/object-file cases, so detail can be lost. A visible typo/logic smell exists in the `DW_AT_call_line`/`DW_AT_decl_line` error-category strings, and `verifyNameIndexEntries` dereferences a `CUOffsetsToDUMap.find()` result without an explicit end-check.
- Study notes: range logic is split cleanly into “intra-DIE overlap”, “sibling overlap”, and “parent containment”; `.debug_names` verification is the most complex path because it spans split DWARF, foreign TUs, hash-table integrity, and completeness checks.

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/CMakeLists.txt`
- Purpose: defines the low-level DWARF component library `LLVMDebugInfoDWARFLowLevel`.
- Important configuration: sources are `DWARFCFIProgram.cpp`, `DWARFExpression.cpp`, and `DWARFUnwindTable.cpp`; headers come from `llvm/DebugInfo/DWARF/LowLevel`.
- Dependencies: intentionally minimal `LINK_COMPONENTS` set: `BinaryFormat`, `Support`, `TargetParser`.
- Integration role: this library is positioned below the higher-level `DebugInfo/DWARF` layer; the comment explicitly treats dependency minimization as a design constraint.
- Risks: adding parser or context-heavy dependencies here would violate the intended layering.

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFCFIProgram.cpp`
- Purpose: maps DWARF call-frame opcodes to operand kinds and provides typed accessors for decoded instruction operands.
- Important symbols: `CFIProgram::callFrameString`, `operandTypeString`, `Instruction::getOperandAsUnsigned`, `Instruction::getOperandAsSigned`, and static `getOperandTypes()`.
- Dependencies: DWARF opcode constants/stringifiers from `dwarf`, LLVM `Expected`/`createStringError`, and architecture-aware naming via `Arch`.
- Integration role: this is the decoding metadata layer consumed by unwind-row construction code; it turns raw opcode/operand storage into semantically typed values.
- Risks: operand semantics depend on alignment factors from the surrounding `CFIProgram`; zero `codeAlign()`/`dataAlign()` is treated as an error. The opcode table is lazily initialized via function-local statics and must stay aligned with DWARF opcode space.
- Study notes: `OT_FactoredCodeOffset` expands with code alignment in the unsigned accessor, while signed data-offset flavors expand in the signed accessor.

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFExpression.cpp`
- Purpose: declarative opcode-description table plus extraction logic for low-level DWARF expressions, including LLVM vendor sub-ops.
- Important symbols: `DWARFExpression::Operation::Description`, `getOpDescriptions`, `getSubOpDescriptions`, `Operation::extract`, and `Operation::getSubCode`.
- Dependencies: DWARF opcode definitions, `DataExtractor`, optional `DwarfFormat`, and `Dwarf.def` for LLVM user op enumeration sizing.
- Integration role: this is the bytecode parser used by higher-level DWARF validation and unwind logic to iterate expression ops with typed operands/end offsets.
- Risks: malformed ops fail by returning `false` rather than rich `Error`; correct interpretation of `SizeRefAddr` requires `Format`, and `DW_OP_LLVM_user` depends on sub-op descriptions staying synchronized with `Dwarf.def`.
- Study notes: `SizeBlock` stores the block’s starting offset rather than copying bytes, and `WasmLocationArg` has special operand decoding keyed by the first operand.

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFUnwindTable.cpp`
- Purpose: interprets parsed CFI instructions into unwind-table rows and register/CFA location rules.
- Important symbols: `UnwindLocation` factory helpers, `UnwindLocation::operator==`, and `parseRows`.
- Dependencies: `CFIProgram`, `UnwindRow`, register-location containers, DWARF call-frame opcodes, target architecture via `Triple`, and LLVM `Expected/Error`.
- Integration role: this is the semantic execution engine for CFI programs after instruction decoding; it produces row snapshots suitable for consumers of unwind info.
- Risks: behavior is architecture-sensitive for `DW_CFA_GNU_window_save`; invalid state transitions are hard errors (`restore_state` without stack entry, `def_cfa_offset` before a register-based CFA). Unsupported opcodes/architectures return explicit errors instead of partial results.
- Study notes: row materialization happens on address-advancing ops and `set_loc`; remember/restore state snapshots both CFA and full register rules.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/CMakeLists.txt`
- Purpose: defines the `LLVMDebugInfoGSYM` component and its compilation/link surface.
- Important configuration: includes GSYM readers/writers/creators, DWARF transformer, range extraction, line/inline/callsite support, and v1/v2 format support.
- Dependencies: `LLVMMC` build dependency, pthreads in `LINK_LIBS`, and `LINK_COMPONENTS` including `MC`, `Object`, `Support`, `TargetParser`, and `DebugInfoDWARF`.
- Integration role: this library bridges object/DWARF inputs to GSYM output and runtime lookup APIs.
- Risks: explicit dependency on `DebugInfoDWARF` means GSYM conversion paths are tightly coupled to DWARF parsing behavior.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/CallSiteInfo.cpp`
- Purpose: encodes/decodes GSYM call-site metadata and loads extra call-site annotations from YAML.
- Important symbols: `CallSiteInfo::{encode,decode}`, `CallSiteInfoCollection::{encode,decode}`, YAML mapping structs/traits, and `CallSiteInfoLoader::{loadYAML,buildFunctionMap,processYAMLFunctions}`.
- Dependencies: `FileWriter`, `GsymDataExtractor`, `FunctionInfo`, `GsymCreator`, LLVM YAML I/O, `StringMap`, and interleaved output helpers.
- Integration role: extends `FunctionInfo` with per-callsite relative return offsets, regex-based callee matching, and simple flags.
- Risks: YAML loading is strict and stops on the first unknown function or flag. The loader prefers the first function name encountered, intentionally favoring dSYM-sourced symbols over symbol-table entries.
- Study notes: binary encoding stores string-table offsets, not inline strings; YAML `return_offset` is already treated as relative and copied directly.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/DwarfTransformer.cpp`
- Purpose: converts DWARF compile-unit/subprogram data into `FunctionInfo`, line tables, inline trees, and optional call-site collections for GSYM.
- Important symbols: `CUInfo`, `getQualifiedNameIndex`, `hasInlineInfo`, `parseInlineInfo`, `convertFunctionLineTable`, `DwarfTransformer::handleDie`, `parseCallSiteInfoFromDwarf`, `convert`, and `verify`.
- Dependencies: DWARF compile units/line tables/DIE APIs, `GsymCreator`, `FunctionInfo`, `InlineInfo`, `OutputAggregator`, `ThreadPool`, and `DIContext` lookup APIs.
- Integration role: this is the main DWARF-to-GSYM ingestion path; it normalizes per-CU file tables into global GSYM file IDs and emits warnings/errors for malformed but recoverable DWARF.
- Risks: thread mode requires eager DIE extraction because LLVM DWARF parsing is not thread-safe. Split-DWARF handling is subtle, and line-table fallback behavior can mask missing sequence data by falling back to declaration file/line. Several warnings intentionally drop malformed inline/callsite data rather than aborting conversion.
- Study notes: qualified-name generation prefers linkage names, otherwise reconstructs namespace/class context; functions with discontiguous DWARF ranges become multiple GSYM `FunctionInfo` entries.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/ExtractRanges.cpp`
- Purpose: compact range serialization helpers for GSYM address ranges.
- Important symbols: `encodeRange`, `decodeRange`, `encodeRanges`, `decodeRanges`, `skipRange`, `skipRanges`, and streamers for `AddressRange`/`AddressRanges`.
- Dependencies: `FileWriter`, `GsymDataExtractor`, and ULEB128-based encoding.
- Integration role: shared utility used by higher-level GSYM structures such as inline info and function-range-related payloads.
- Risks: encoding assumes `Range.start() >= BaseAddr`; decoding trusts the extractor and does not enforce ordering/non-overlap.
- Study notes: format is delta-from-base plus size, with a leading range count for collections.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/FileWriter.cpp`
- Purpose: endian-aware binary writer for GSYM serialization.
- Important symbols: `writeStringOffset`, `writeSLEB`, `writeULEB`, fixed-width integer writers, `writeUnsigned`, `fixup32`, `writeData`, `writeNullTerminated`, `tell`, and `alignTo`.
- Dependencies: `raw_ostream`, endian helpers, and LLVM LEB128 encoders.
- Integration role: foundational output primitive used by all GSYM encoders and fixup-based layouts.
- Risks: many constraints are enforced only with `assert`, especially `writeUnsigned` truncation checks; misuse in release builds could silently serialize bad data if upstream invariants fail.
- Study notes: `writeUnsigned` is the key routine for variable-width fixed integers such as string offsets and address deltas.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/FunctionInfo.cpp`
- Purpose: encodes, decodes, caches, and query-evaluates the per-function payload in GSYM.
- Important symbols: `InfoType` enum, `FunctionInfo::{decode,cacheEncoding,encode,lookup}`, and the stream operator.
- Dependencies: `FileWriter`, `GsymDataExtractor`, `GsymReader`, `LineTable`, `InlineInfo`, `MergedFunctionsInfo`, and `CallSiteInfoCollection`.
- Integration role: central GSYM record format; optional chunks are multiplexed as typed length-prefixed records terminated by `EndOfList`.
- Risks: decode/lookup must stay in lockstep with `InfoType` numbering and chunk layout. `lookup` is optimized and less diagnostic than `decode`, so corruption may surface as generic truncation/invalid errors.
- Study notes: `cacheEncoding` precomputes native-endian bytes for segmentation, and `lookup` can also surface call-site regexes when lookup address matches a stored relative return offset.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GlobalData.cpp`
- Purpose: serializes and parses V2+ global section directory entries.
- Important symbols: `GlobalData::{encode,decode}` and `getNameForGlobalInfoType`.
- Dependencies: `FileWriter`, `GsymDataExtractor`, and `GlobalInfoType`.
- Integration role: this is the metadata directory for the V2 container layout, describing offsets/sizes of major sections.
- Risks: `decode` only checks for 20 available bytes and trusts the enum value; semantic validation happens later in `GsymReader`.
- Study notes: current known section types include address tables, string/file tables, function info, UUID, and terminator.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymContext.cpp`
- Purpose: `DIContext` adapter backed by a `GsymReader`.
- Important symbols: `fillLineInfoFromLocation`, `getLineInfoForAddress`, `getLineInfoForAddressRange`, `getInliningInfoForAddress`, and stubs for unsupported locals/data-address queries.
- Dependencies: `GsymReader`, `DIContext`/`DILineInfo*`, and `sys::path`.
- Integration role: exposes GSYM as a debugger-style line/inlining lookup provider.
- Risks: `getLineInfoForAddressRange` is visibly incomplete; it iterates line entries but never populates the returned `DILineInfoTable`. Several APIs intentionally return empty results because GSYM lacks the needed data model.
- Study notes: file-path behavior is mostly “absolute if possible”; relative-path requests degrade to absolute because GSYM stores only dir/base pairs.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreator.cpp`
- Purpose: mutable builder for GSYM files, including string/file interning, function collection, dedup/finalization, and segmented output support.
- Important symbols: `insertFile`, `insertString`, `prepareMergedFunctions`, `finalize`, `encodeFileTable`, `copyFunctionInfo`, `saveSegments`, and `createSegment`.
- Dependencies: `StringTableBuilder`, `FileWriter`, `FunctionInfo`, `LineTable`, `OutputAggregator`, path utilities, and internal locking via `Mutex`.
- Integration role: central assembly point for all GSYM-producing workflows, including DWARF transformation and optional YAML callsite augmentation.
- Risks: many invariants are deferred until `finalize`; before that, functions may overlap or duplicate. Name replacement logic for mangled vs short names is heuristic. Segmentation relies on cached encodings and copied string/file tables staying consistent.
- Study notes: `finalize` performs the important pruning/ordering pass, including overlap warnings, symbol-table-vs-debug-info replacement, and last-zero-size-function fixup using valid text ranges.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreatorV1.cpp`
- Purpose: version-1 GSYM encoder using the original fixed-layout format.
- Important symbols: `calculateHeaderAndTableSize` and `encode`.
- Dependencies: `Header`, `FileWriter`, `FunctionInfo` encoding, and the base `GsymCreator` state.
- Integration role: writes `[Header][AddrOffsets][AddrInfoOffsets][FileTable][StringTable][FunctionInfo...]`, with `AddrInfoOffsets` backpatched after function encoding.
- Risks: v1 uses 32-bit `StrtabOffset`, `StrtabSize`, and address-info offsets, so large outputs fail explicitly. Layout correctness depends on exact alignment and fixup offsets.
- Study notes: string-offset size is taken from the creator before file-table/function-info emission.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreatorV2.cpp`
- Purpose: version-2 GSYM encoder with an explicit global-data directory and 64-bit address-info offsets.
- Important symbols: `calculateHeaderAndTableSize` and `encode`.
- Dependencies: `HeaderV2`, `GlobalData`, `FileWriter`, `MathExtras::alignTo`, and base creator state.
- Integration role: pre-encodes all `FunctionInfo` into a temporary buffer, computes section directory entries, then emits UUID/address/file/string/function sections in the new layout.
- Risks: string-offset size is hardcoded to `8` for file-table sizing here, so reader/writer expectations must remain aligned. V2’s relative `AddrInfoOffsets` must match reader-side rebasing to the `FunctionInfo` section.
- Study notes: compared to v1, section boundaries are explicit and the function-info payload is emitted in one contiguous buffered write.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReader.cpp`
- Purpose: version-dispatching GSYM parser plus common lookup/dump utilities.
- Important symbols: `checkMagicAndDetectVersionEndian`, `openFile`, `create`, `parse`, `parseGlobalDataEntries`, `parseAddrOffsets`, `getAddress[Index|InfoOffset]`, `getFunctionInfo*`, `lookup`, `lookupAll`, and multiple `dump` helpers.
- Dependencies: `MemoryBuffer`, `GsymReaderV1/V2`, `Header/HeaderV2`, `GlobalData`, `FunctionInfo`, `MergedFunctionsInfo`, `InlineInfo`, `LineTable`, and `GsymDataExtractor`.
- Integration role: shared runtime reader for both on-disk formats; subclasses supply header/global-data parsing, while this file owns most section validation and address/function lookup behavior.
- Risks: V1/V2 differences are normalized late, so section-directory correctness is critical. Lookup tolerates zero-sized functions specially, which is necessary for Darwin symbols but can complicate range reasoning.
- Study notes: endianness detection is done by comparing magic against `GSYM_MAGIC`/`GSYM_CIGAM`; v2 `AddrInfoOffsets` are rebased by the `FunctionInfo` section offset, while v1 offsets are absolute.

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReaderV1.cpp`
- Purpose: version-1 reader specialization that reconstructs logical section metadata from the fixed v1 layout and provides a human-readable dump.
- Important symbols: `parseHeaderAndGlobalDataEntries` and `dump`.
- Dependencies: `Header`, `GsymDataExtractor`, `FileEntry`, formatting helpers, and base `GsymReader`.
- Integration role: adapts legacy v1 files into the common `GlobalDataSections` abstraction used by the base reader.
- Risks: file-table size is inferred by reading `NumFiles` from the computed offset, so any earlier layout corruption cascades. Function-info section is treated as “rest of file”.
- Study notes: the dump routine is useful for understanding v1 structure: address table, address-info offsets, files, string table, then decoded `FunctionInfo` records.
