## `sources/llvm-project/llvm/lib/ProfileData/InstrProf.cpp`
- Purpose: central implementation for instrumentation-profile naming, section naming, symbol-table population, compressed name strings, value-profile serialization/deserialization, record merge/scale/overlap logic, metadata annotation, and indexed-header parsing.
- Important symbols/configuration: hidden `cl::opt` flags for static-function path prefixes and name compression, vtable profiling toggles, `ProfOStream`, `getIRPGOFuncName`/`getPGOFuncName`, `InstrProfSymtab`, `InstrProfRecord`/`InstrProfValueSiteRecord`, `ValueProfData`, `OverlapStats`, and `IndexedInstrProf::Header::{readFromBuffer,size}`.
- Dependencies/integration/risks/study notes: tightly coupled to LLVM IR `Module`/`Function`/metadata APIs, zlib, `InstrProfReader`, and `SampleProf` canonicalization; high-risk areas are manual endianness/offset handling, LTO-specific metadata fallbacks, and subtle value deduplication done only when annotating metadata; study flow is name generation -> symtab creation -> name-string encoding -> value remap -> metadata attachment.

## `sources/llvm-project/llvm/lib/ProfileData/InstrProfCorrelator.cpp`
- Purpose: reconstructs profile metadata from external artifacts when raw profiles need correlation against DWARF debug info or object-file sections instead of embedded covdata/covname payloads.
- Important symbols/configuration: `getInstrProfSection` normalizes COFF names, `InstrProfCorrelator::Context::get` loads counters/data/name sections plus Mach-O chained fixups, factory `get(...)` selects debug-info vs binary mode and 32/64-bit correlator implementations, `DwarfInstrProfCorrelator` scans `DW_TAG_variable` probes and LLVM annotations, and `BinaryInstrProfCorrelator` walks `RawInstrProf::ProfileData`.
- Dependencies/integration/risks/study notes: depends on `ObjectFile`, Mach-O, DWARF, and `collectGlobalObjectNameStrings`; it feeds the raw reader’s correlation path; risks are partial format support only, warning-only drops of incomplete probes, and absolute-to-relative counter conversions; study by comparing how DWARF mode and binary mode both end up calling `addDataProbe`.

## `sources/llvm-project/llvm/lib/ProfileData/InstrProfReader.cpp`
- Purpose: unified reader entrypoint for indexed, raw, and text instrumentation profiles, including header parsing, temporal traces, binary IDs, name remapping, and indexed MemProf accessors.
- Important symbols/configuration: `getProfileKindFromVersion` decodes variant masks, `TextInstrProfReader` parses header flags/value profiles/traces, `RawInstrProfReader` handles raw-layout offsets plus optional correlator/build-ID correlation, `IndexedInstrProfReader` parses summaries/hash tables/vtable names/temporal traces, and `IndexedMemProfReader` converts indexed memprof payloads into higher-level records.
- Dependencies/integration/risks/study notes: depends on VFS/memory buffers, `InstrProfCorrelator`, on-disk hash tables, `ProfileSummary`, `SymbolRemappingReader`, and MemProf tables; risky code paths are version-gated pointer arithmetic, mixed in-file vs external-correlation raw layouts, and permissive text parsing edges; study by following `create()` dispatch, then raw vs indexed `readHeader()`.

## `sources/llvm-project/llvm/lib/ProfileData/InstrProfWriter.cpp`
- Purpose: accumulates and merges profiling records, builds summaries, and writes indexed or text instrumentation profiles plus binary IDs, vtable names, temporal traces, and indexed MemProf sections.
- Important symbols/configuration: `InstrProfRecordWriterTrait` serializes per-function records into the on-disk hash table, `InstrProfWriter::{addRecord,overlapRecord,mergeRecordsFromWriter}`, `writeHeader`, `writeBinaryIds`, `writeVTableNames`, `writeImpl`, and `validateRecord`.
- Dependencies/integration/risks/study notes: depends on `OnDiskHashTable`, `ProfileSummary`, zlib, `writeMemProf`, and `ProfOStream` patching; risks include tight coupling to profile-version constants/backpatch layout and late validation, and `addMemProfData` visibly uses `if (addMemProfFrame/CallStack(...)) return false;`, which appears inverted relative to helper success returns; study `writeImpl` in write order and compare offsets with the indexed reader.

## `sources/llvm-project/llvm/lib/ProfileData/ItaniumManglingCanonicalizer.cpp`
- Purpose: canonicalizes Itanium-demangler AST fragments so equivalent manglings can share stable keys and user-specified equivalences can be recorded safely.
- Important symbols/configuration: `FoldingSetNodeIDBuilder`, `profileCtor`/`profileNode`, `FoldingNodeAllocator` for AST interning, `CanonicalizerAllocator` for tracked-node/remapping policy, `addEquivalence`, and `canonicalize`/`lookup`.
- Dependencies/integration/risks/study notes: depends on `llvm::itanium_demangle` node/parser types and `FoldingSet`; risks are explicit non-support for `ForwardTemplateReference`, strict rejection on trailing junk, and remap safety that relies on “most recently created” and tracked-use heuristics; study `addEquivalence` first, then `parseMaybeMangledName`.

## `sources/llvm-project/llvm/lib/ProfileData/MemProf.cpp`
- Purpose: core indexed MemProf serialization/deserialization helpers, schema selection, GUID canonicalization, and conversion from indexed call-stack IDs to expanded `MemProfRecord` form.
- Important symbols/configuration: `getFullSchema`, `getHotColdSchema`, versioned `serializedSize`/`serialize`/`deserialize` for `IndexedAllocationInfo` and `IndexedMemProfRecord`, `toMemProfRecord`, `getGUID`, and `readMemProfSchema`.
- Dependencies/integration/risks/study notes: depends on `PortableMemInfoBlock`, endian helpers, IR GUID generation, and sample-profile canonical naming; risks are version-specific layout differences, especially V2 vs V3/V4 call-stack representation and V4’s extra callee-GUID lists; study by contrasting the three versioned serialization paths.

## `sources/llvm-project/llvm/lib/ProfileData/MemProfCommon.cpp`
- Purpose: shared MemProf heuristics for hot/cold classification and stable full-stack hashing.
- Important symbols/configuration: hidden `cl::opt` thresholds for cold lifetime-access density, cold average lifetime, hot minimum average density, `MemProfUseHotHints`, `getAllocType`, and `computeFullStackId`.
- Dependencies/integration/risks/study notes: used by summary builders and MemProf consumers; depends on `BLAKE3` and `HashBuilder`; risk is semantic sensitivity to runtime-configurable thresholds and the density scaling-by-100 convention; study alongside `MemProfSummaryBuilder.cpp`.

## `sources/llvm-project/llvm/lib/ProfileData/MemProfRadixTree.cpp`
- Purpose: compresses MemProf call stacks into a radix-array encoding with shared prefixes and reversible linear call-stack IDs.
- Important symbols/configuration: `CallStackRadixTreeBuilder::encodeCallStack`, `build`, `RadixArray`, `CallStackPos`, `Indexes`, and `computeFrameHistogram`.
- Dependencies/integration/risks/study notes: depends on `MapVector`, frame-index maps, and MemProf linear ID types; risks are the intentionally non-obvious negative-parent-offset encoding, reverse-order build/reverse pass, and strict reliance on leaf-to-root vs root-to-leaf conventions; study with a tiny worked example before reading `build`.

## `sources/llvm-project/llvm/lib/ProfileData/MemProfReader.cpp`
- Purpose: reads raw or YAML MemProf profiles, validates/merges repeated dumps, symbolizes stack PCs against the profiled binary, filters runtime frames, and produces indexed MemProf records.
- Important symbols/configuration: raw helpers `checkBuffer`, `readSegmentEntries`, versioned `readMemInfoBlocksV3/V4/V5`, `readStackInfo`, `mergeStackMap`, `RawMemProfReader::{initialize,setupForSymbolization,mapRawProfileToRecords,symbolizeAndFilterStackFrames}`, and `YAMLMemProfReader::parse`.
- Dependencies/integration/risks/study notes: depends on ELF/DWARF/symbolizer APIs, sample-profile canonicalization, MemProf YAML/data-access types; risks are narrow platform assumptions (ELF64/x86, one executable segment), manual histogram ownership with `malloc/free`, and profile loss when symbolization drops addresses or whole stacks; study the `initialize` pipeline end-to-end.

## `sources/llvm-project/llvm/lib/ProfileData/MemProfSummary.cpp`
- Purpose: prints, serializes, and deserializes compact MemProf summary metadata.
- Important symbols/configuration: `printSummaryYaml`, `write`, `deserialize`, and `buildDataAccessSummary`.
- Dependencies/integration/risks/study notes: used by indexed MemProf writing/reading and YAML output; forward compatibility is handled by storing a field count and skipping extras, but backward compatibility currently relies on an assert that enough fields exist, and data-access summary fields are not serialized yet; study it with the writer’s MemProf section emission.

## `sources/llvm-project/llvm/lib/ProfileData/MemProfSummaryBuilder.cpp`
- Purpose: accumulates unique MemProf allocation contexts into summary counts and maximum-size statistics.
- Important symbols/configuration: `getSummary`, `addRecord(uint64_t, PortableMemInfoBlock)`, and overloads for `IndexedMemProfRecord` and expanded `MemProfRecord`.
- Dependencies/integration/risks/study notes: depends directly on `getAllocType` from `MemProfCommon` and `computeFullStackId`; risk is that uniqueness is keyed by context ID/full-stack hash, so inconsistent call-stack identity across inputs changes totals, and warm contexts track only max size, not a separate count; study this as the bridge from raw allocation payloads to persisted summary fields.
