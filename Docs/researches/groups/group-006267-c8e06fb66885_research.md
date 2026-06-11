## `sources/llvm-project/llvm/lib/Bitcode/Writer/ValueEnumerator.cpp`
- Purpose: implements bitcode-writer-side numbering and ordering for LLVM IR values, types, attributes, comdats, metadata, and optional use-list shuffles so serialized bitcode can be emitted with stable IDs and minimal forward references.
- Important symbols: `OrderMap`, `orderModule()`, `predictUseListOrder()`, `ValueEnumerator::OptimizeConstants()`, `organizeMetadata()`, `incorporateFunction()`, `purgeFunction()`, `EnumerateValue/Type/Metadata/Attributes()`, and `getGlobalBasicBlockID()`. The constructor eagerly enumerates module-scope entities, then metadata and per-instruction type needs.
- Dependencies/integration: tightly coupled to LLVM IR classes (`Module`, `Function`, `Instruction`, `Metadata`, debug record APIs) and to bitcode reader/writer ordering conventions; comments repeatedly note it must match reader-side decode order and `WriteFunction()`.
- Risks: correctness depends on matching external serialization order exactly; metadata/function tagging is subtle (`dropFunctionFromMetadata()` can widen metadata scope); constant reordering is disabled when preserving use-list order because prediction becomes unreliable; numerous special cases (`ShuffleVector`, `SwitchInst`, `DIArgList`, `LocalAsMetadata`, GEP source element types) are easy regression points.
- Study notes: trace two phases separately: module constructor enumeration and `incorporateFunction()` transient function-body enumeration. The metadata traversal is deliberately near-post-order for uniqued nodes to reduce expensive forward references on readback.

## `sources/llvm-project/llvm/lib/Bitcode/Writer/ValueEnumerator.h`
- Purpose: declares `ValueEnumerator`, the stateful slot calculator used by the bitcode writer.
- Important symbols/configuration: core storage is `TypeMap/Types`, `ValueMap/Values`, `MetadataMap/MDs`, `AttributeGroupMap`, `AttributeListMap`, `Comdats`, `UseListOrders`, and per-function bookkeeping like `FunctionMDInfo`, `BasicBlocks`, `FirstFuncConstantID`, and `FirstInstID`.
- Integration role: exposes lookup APIs (`getValueID`, `getTypeID`, `getMetadataID`, attribute/comdat/instruction IDs), lifecycle APIs (`incorporateFunction`, `purgeFunction`), and metadata block slicing (`getMDStrings`, `getNonMDStrings`) used by the writer while emitting module and function blocks.
- Risks: the class mixes persistent module state with temporary function-incorporation state, so callers must respect the intended `incorporateFunction()`/`purgeFunction()` protocol. `MDIndex` and `MDRange` encode function-scoped metadata partitioning; misuse would misserialize metadata IDs.

## `sources/llvm-project/llvm/lib/Bitstream/CMakeLists.txt`
- Purpose: build wiring for the `Bitstream` library subtree.
- Important configuration: only `add_subdirectory(Reader)` is present; the comment states writer support is header-only.
- Integration role: this file makes the reader implementation a compiled subcomponent while keeping writer logic out of the library build graph.
- Study notes: any bitstream writer code changes here would likely land in headers or another higher-level CMake target, not this directory.

## `sources/llvm-project/llvm/lib/Bitstream/Reader/BitstreamReader.cpp`
- Purpose: implements `BitstreamCursor` block entry, abbreviation decoding, record skipping/reading, abbrev-definition parsing, and `BLOCKINFO_BLOCK` parsing.
- Important symbols: `EnterSubBlock()`, `skipRecord()`, `readRecord()`, `ReadAbbrevRecord()`, `ReadBlockInfoBlock()`, plus helper `readAbbreviatedField()`. Error paths use `Expected`/`Error` heavily and validate sizes/encodings.
- Dependencies/integration: depends on `llvm/Bitstream/BitstreamReader.h`, bitcode constants (`bitc::*`), `BitCodeAbbrev(Op)`, and the underlying `SimpleBitstreamCursor` read/jump APIs. `ReadBlockInfoBlock()` populates `BitstreamBlockInfo` with per-block abbrevs and optional names.
- Risks: malformed streams are handled defensively, but size plausibility and boundary checks are critical because array/blob records can jump large distances. The code assumes abbrev array/blob placement rules and treats violations as illegal byte sequences.
- Study notes: compare `skipRecord()` and `readRecord()` together; they implement nearly parallel decode logic, one discarding payload and one materializing it. Blob handling is optimized to hand out `StringRef` without copying when possible.

## `sources/llvm-project/llvm/lib/Bitstream/Reader/CMakeLists.txt`
- Purpose: defines the compiled bitstream reader component.
- Important configuration: builds `LLVMBitstreamReader` from `BitstreamReader.cpp`, exposes include roots for `llvm/Bitcode` and `llvm/Bitstream`, and links the `Support` component.
- Integration role: this is the concrete library target consumed by higher-level readers needing bitstream parsing.
- Study notes: no tests or optional sources are listed here; the component is intentionally narrow.

## `sources/llvm-project/llvm/lib/CAS/ActionCache.cpp`
- Purpose: provides minimal `ActionCache` out-of-line anchor and `CacheKey` constructors.
- Important symbols: `ActionCache::anchor()`, `CacheKey::CacheKey(const CASID&)`, and overloads from `ObjectProxy` and `(ObjectStore, ObjectRef)`.
- Dependencies/integration: turns CAS object identities into stable key strings by extracting hash bytes and converting them via `toStringRef`.
- Risks: `CacheKey` is hash-derived only; any future context-dependent semantics would need to remain compatible with this string key format.
- Study notes: this file is intentionally small; most cache behavior lives in `ActionCaches.cpp`.

## `sources/llvm-project/llvm/lib/CAS/ActionCaches.cpp`
- Purpose: implements concrete action cache backends: in-memory, standalone on-disk, and unified-on-disk-cache-backed variants.
- Important symbols: `InMemoryActionCache`, `OnDiskActionCache`, `UnifiedOnDiskActionCache`, `createResultCachePoisonedError()`, and factory functions `createInMemoryActionCache()`, `createOnDiskActionCache()`, `builtin::createActionCacheFromUnifiedOnDiskCache()`.
- Dependencies/integration: uses BLAKE3-sized entries, `ThreadSafeTrieRawHashMap` for memory cache, `OnDiskKeyValueDB` for standalone persistence, and `UnifiedOnDiskCache` to map action keys to graph object IDs.
- Risks: all backends enforce write-once semantics and treat divergent rewrites as cache poisoning. The `CanBeDistributed` flag is currently ignored in implementations shown here, which may matter if callers expect differentiated behavior.
- Study notes: compare `putImpl()` implementations; each stores an encoded result identity then verifies observed vs expected bytes/IDs to catch collisions or corrupted state.

## `sources/llvm-project/llvm/lib/CAS/BuiltinCAS.cpp`
- Purpose: implements builtin CAS ID parsing/printing, object hashing on store, object validation, and unified-cache creation helpers.
- Important symbols: `BuiltinCASContext::parseID()`, `BuiltinCAS::parseID()`, `printID()`, `getDefaultContext()`, `BuiltinCAS::store()`, `validateObject()`, `builtin::createBuiltinUnifiedOnDiskCache()`, and `builtin::hashingFunc()`.
- Dependencies/integration: relies on the builtin hash schema/prefix `llvmcas://`, `BuiltinObjectHasher`, `UnifiedOnDiskCache`, and `ObjectProxy` traversal to recompute hashes.
- Risks: ID parsing is strict about prefix and full hash length; shortened IDs are explicitly not supported. Validation recomputes the object hash from refs and data, so any schema mismatch or load failure surfaces as corruption.
- Study notes: this is the schema glue between generic `ObjectStore` APIs and the builtin BLAKE3-based content-addressed format.

## `sources/llvm-project/llvm/lib/CAS/BuiltinCAS.h`
- Purpose: declares the common base for builtin CAS implementations sharing `BuiltinCASContext`.
- Important symbols: abstract `storeImpl()`, overridable `storeFromNullTerminatedRegion()`, `getDataConst()`, default `getData()`/`getDataSize()`, corruption/unknown-object error helpers, `validateObject()`, and unified-cache factory declarations.
- Dependencies/integration: extends `ObjectStore`; concrete subclasses include in-memory and on-disk builtin CAS backends.
- Risks: the API assumes builtin objects are always null-terminated, which downstream code relies on for `getData()`. Custom subclasses must honor that contract.
- Study notes: `DefaultDirProxy` and `DefaultDir` are configuration constants for default storage location naming, not storage logic themselves.

## `sources/llvm-project/llvm/lib/CAS/BuiltinObjectHasher.cpp`
- Purpose: defines file-hashing support for builtin CAS object hashing.
- Important symbols: template method `BuiltinObjectHasher<HasherT>::hashFile()` and its explicit instantiation for `BLAKE3`.
- Dependencies/integration: reads file contents incrementally through `sys::fs`, prepends object-shape information via `updateSize(0)` and `updateSize(file_size)`, and feeds bytes to the hasher used by builtin CAS.
- Risks: the code depends on file size being stable enough to incorporate before reading; a comment notes this may be avoidable but is part of the current hash design.
- Study notes: this is a file-specific helper; normal object hashing for refs+data happens elsewhere in the `BuiltinObjectHasher` template.

## `sources/llvm-project/llvm/lib/CAS/BuiltinUnifiedCASDatabases.cpp`
- Purpose: convenience wrappers for opening paired on-disk object store and action cache backed by one `UnifiedOnDiskCache`, plus conditional validation entrypoint.
- Important symbols: `createOnDiskUnifiedCASDatabases()` and `validateOnDiskUnifiedCASDatabasesIfNeeded()`.
- Dependencies/integration: constructs builtin object and action cache adapters from a shared `UnifiedOnDiskCache`; validation delegates to `UnifiedOnDiskCache::validateIfNeeded()` with builtin hash parameters.
- Risks: all behavior behind validation/open is conditional on `LLVM_ENABLE_ONDISK_CAS`; otherwise callers get explicit unsupported errors.
- Study notes: this is composition code, not storage logic.

## `sources/llvm-project/llvm/lib/CAS/CASNodeSchema.cpp`
- Purpose: provides RTTI anchor/static ID definition for `NodeSchema`.
- Important symbols: `char NodeSchema::ID` and `NodeSchema::anchor()`.
- Integration role: supports LLVM-style RTTI/extensible schema mechanics for CAS node schemas.
- Study notes: no schema behavior is implemented here.

## `sources/llvm-project/llvm/lib/CAS/CMakeLists.txt`
- Purpose: defines the `LLVMCAS` component library and platform-specific extra link deps.
- Important configuration: on AIX, links `bsd`; sources include in-memory, on-disk, unified-cache, logging, allocator, trie DB, and schema/object-store code; links `Support` and pthreads.
- Integration role: this is the build aggregation point for the full CAS subsystem.
- Study notes: `LLVM_ENABLE_ONDISK_CAS` gating happens in source files, not here.

## `sources/llvm-project/llvm/lib/CAS/DatabaseFile.cpp`
- Purpose: implements generic mapped-file database container logic around a root table and allocator-backed region.
- Important symbols: `createTableConfigError()`, `checkTable()`, `DatabaseFile::create()`, `addTable()`, `findTable()`, and `validate()`.
- Dependencies/integration: wraps `MappedFileRegionArena`, stores a small top-level header with magic/version/root-table offset, and delegates new-file initialization to a caller-provided constructor.
- Risks: table registration is effectively single-root and not thread-safe; later attempts to add different tables fail. Validation only checks coarse structure, so table-specific validation must happen elsewhere.
- Study notes: this file defines the common outer container used by more specific on-disk structures like allocators and trie tables.

## `sources/llvm-project/llvm/lib/CAS/DatabaseFile.h`
- Purpose: declares generic on-disk database and table-handle abstractions.
- Important symbols: `TableHandle` with `TableKind`, header layout, `dyn_cast`/`cast` helpers; `DatabaseFile` with magic/version, `addTable()`, `findTable()`, `create()`, and allocator accessors.
- Dependencies/integration: used by specific backends to store one named root table inside a `MappedFileRegionArena` file.
- Risks: table headers depend on strict layout conventions (`GenericHeader` first field, exact offset checks). The top-level format assumes a single root table currently.
- Study notes: the comments document the binary layout clearly; this header is useful for understanding all on-disk CAS file envelopes.

## `sources/llvm-project/llvm/lib/CAS/InMemoryCAS.cpp`
- Purpose: implements the builtin in-memory CAS object store with hash-indexed deduplication.
- Important symbols: `InMemoryObject` hierarchy (`InMemoryRefObject`, `InMemoryInlineObject`), `InMemoryCAS`, `indexHash()`, `storeImpl()`, `storeFromNullTerminatedRegion()`, `loadIfExists()`, `getID()`, `getReference()`, `forEachRef()`, `createInMemoryCAS()`.
- Dependencies/integration: uses `ThreadSafeTrieRawHashMap` keyed by digest, `LazyAtomicPointer` to coordinate first-writer wins, and thread-safe bump allocators for objects and retained mapped-file regions.
- Risks: dedup is purely hash-based, so correctness assumes upstream hashing is collision-resistant. `storeFromNullTerminatedRegion()` retains mmapped regions only when the winning node directly references that map; lifetime handling is subtle but intentional.
- Study notes: two storage forms exist: referenced external data (`RefNode`) and inline co-allocated refs+data (`InlineNode`). Object handles/refs are raw pointer encodings.

## `sources/llvm-project/llvm/lib/CAS/MappedFileRegionArena.cpp`
- Purpose: implements a bump-pointer allocator backed by a memory-mapped file with multi-process locking and sparse-file growth support.
- Important symbols: `MappedFileRegionArena::create()`, `destroyImpl()`, `initializeHeader()`, `allocateOffset()`, helper `FileWithLock`, `FileSizeInfo`, and `createAllocatorOutOfSpaceError()`.
- Dependencies/integration: relies on filesystem locking helpers from `OnDiskCommon`, optional `OnDiskCASLogger`, and `sys::fs::mapped_file_region`. It underpins on-disk database files and allocators.
- Risks: concurrency and portability are the hard parts here: dual lock files, sparse preallocation, shrinking-on-close only when exclusive access is available, and platform-specific allocation semantics. Failure to keep `BumpPtr`, `AllocatedSize`, and mapping size consistent would corrupt all higher layers.
- Study notes: read the large file header comment first; it explains the design constraints better than the code alone.

## `sources/llvm-project/llvm/lib/CAS/NamedValuesSchema.cpp`
- Purpose: implements a CAS schema for ordered name-to-object-reference mappings.
- Important symbols: `NamedValuesSchema::create()`, `isNode()`, `construct()`, `forEachEntry()`, `lookupEntry()`, `NamedValuesProxy::getName()`, and `Builder`.
- Dependencies/integration: schema identity is an object whose contents equal `SchemaName`; actual nodes store that kind object as first reference, remaining references as payload objects, and a little-endian string-offset table in data.
- Risks: `construct()` requires unique names after stable sorting; duplicate detection is strict. `lookupEntry()` assumes sorted names and uses binary search only above a small threshold.
- Study notes: the format is compact: refs carry values, blob data carries concatenated names plus offset table.

## `sources/llvm-project/llvm/lib/CAS/ObjectStore.cpp`
- Purpose: implements generic CAS context/object-store utilities shared by all backends.
- Important symbols: anchors/dump helpers, `CASID::toString()`, `ObjectStore::load()`, `getMemoryBuffer()`, `getProxy()`, `storeFromFile()`, `exportDataToFile()`, `validateTree()`, `importObject()`, and `ObjectProxy::getMemoryBuffer()`.
- Dependencies/integration: sits below concrete CAS backends and above client-facing proxy/ref APIs; uses LLVM support utilities for files, buffers, paths, sandbox bypass, and DFS traversal.
- Risks: `importObject()` does generic DAG/tree copying without assuming a schema, but it depends on object handles and refs remaining valid during traversal. `exportDataToFile()` uses temp-file-then-rename for atomicity.
- Study notes: `importObject()` is the backend-agnostic counterpart to the more schema-aware on-disk upstream fault-in code.

## `sources/llvm-project/llvm/lib/CAS/OnDiskCAS.cpp`
- Purpose: implements the builtin on-disk `ObjectStore` adapter over `OnDiskGraphDB` or `UnifiedOnDiskCache`.
- Important symbols: `OnDiskCAS` methods `storeImpl()`, `loadIfExists()`, `getID()`, `getReference()`, `isMaterialized()`, `getDataConst()`, `storeFromFile()`, `exportDataToFile()`, `validate()`, `setSizeLimit()`, `getStorageSize()`, `pruneStorageData()`, plus factories `createOnDiskCAS()` and `builtin::createObjectStoreFromUnifiedOnDiskCache()`.
- Dependencies/integration: wraps graph DB object IDs/handles into generic `ObjectRef`/`ObjectHandle`; optimized export path preserves underlying standalone files when possible.
- Risks: handle/ref conversion is opaque integer encoding, so invariants across `OnDiskGraphDB` and `ObjectStore` must remain aligned. Feature availability is gated by `LLVM_ENABLE_ONDISK_CAS`.
- Study notes: this file is mostly adapter glue; real storage format and fault-in behavior live in `OnDiskGraphDB.cpp`.

## `sources/llvm-project/llvm/lib/CAS/OnDiskCASLogger.cpp`
- Purpose: implements optional process-safe/thread-safe text logging for on-disk CAS operations.
- Important symbols: `OnDiskCASLogger::openIfEnabled()`, `open()`, many `log*` methods, `TextLogLine`, and `Filename = "v1.log"`.
- Dependencies/integration: driven by `LLVM_CAS_LOG`; writes unbuffered append-only lines containing timestamp, pid, and thread id to a per-CAS log file.
- Risks: logging assumes each line write is atomic at OS level because it emits each formatted line in one write. It is observational only; no recovery logic depends on it.
- Study notes: allocation logging is separately toggleable by log level (`>1`).

## `sources/llvm-project/llvm/lib/CAS/OnDiskCommon.cpp`
- Purpose: provides shared on-disk CAS utilities: environment-configured mapping size override, thread-safe file locking, preallocation, boot-time lookup, tmp-file helpers, and filesystem heuristics.
- Important symbols: `getOverriddenMaxMappingSize()`, `setMaxMappingSize()`, `lockFileThreadSafe()`, `unlockFileThreadSafe()`, `tryLockFileThreadSafe()`, `preallocateFileTail()`, `useSmallMappingSize()`, `getBootTime()`, and `UniqueTempFile`.
- Dependencies/integration: abstracted by higher-level on-disk components for locking and file-copy/rename behavior; behavior is platform-specific across Unix, macOS, Linux, and Windows.
- Risks: fallback behavior on unsupported platforms/filesystems can reduce guarantees, especially around locking availability and preallocation. The mapping-size override is process-global mutable state.
- Study notes: this file is where most portability policy lives for the CAS storage layer.

## `sources/llvm-project/llvm/lib/CAS/OnDiskCommon.h`
- Purpose: declares the shared on-disk CAS support API.
- Important symbols/configuration: `CASFormatVersion = "v1"`, mapping-size override API, locking wrappers, `preallocateFileTail()`, `getBootTime()`, and RAII `UniqueTempFile`.
- Integration role: forms the common contract consumed by allocator, graph DB, key-value DB, and validation code.
- Risks: comments note some APIs are not fully cross-platform replacements for `sys::fs` locking; callers need to tolerate unsupported cases.
- Study notes: the header is the quickest map of cross-cutting on-disk CAS concerns.

## `sources/llvm-project/llvm/lib/CAS/OnDiskDataAllocator.cpp`
- Purpose: implements a file-backed allocator table for arbitrary byte ranges stored inside a `DatabaseFile`.
- Important symbols: internal `DataAllocatorHandle`, `OnDiskDataAllocator::create()`, `allocate()`, `get()`, `getUserHeader()`, `size()`, and `capacity()`.
- Dependencies/integration: uses `DatabaseFile`, `MappedFileRegionArena`, and optional `OnDiskCASLogger`; the table stores a generic table header, allocator metadata, user header bytes, and then allocated records.
- Risks: supported behavior is fully compiled out when `LLVM_ENABLE_ONDISK_CAS` is false. Bounds checking in `get()` is critical because offsets are file-relative and shared with higher-level storage records.
- Study notes: user-header support is important; `OnDiskGraphDB` uses it to persist aggregate standalone-storage size.

## `sources/llvm-project/llvm/lib/CAS/OnDiskGraphDB.cpp`
- Purpose: implements the core on-disk CAS graph/object database, including indexing by digest, storage layout selection, standalone-file handling, validation, and upstream fault-in/import.
- Important symbols: `TrieRecord`, `DataRecordHandle`, `OnDiskGraphDB::open()`, `store()`, `storeFile()`, `load()`, `validate()`, `getReference()`, `getExistingReference()`, `getObjectData()`, `getInternalRefs()`, `faultInFromUpstream()`, `importFullTree()`, `importSingleNode()`, `recordStandaloneSizeIncrease()`, and standalone-temp-file helpers.
- Dependencies/integration: combines `OnDiskTrieRawHashMap` for digest index, `OnDiskDataAllocator` for pooled records, standalone files for large leaf/object payloads, `OnDiskCASLogger`, and optional upstream DB for lazy materialization.
- Risks: this is the most storage-sensitive file. It encodes object layout bits manually, uses atomic state transitions for `TrieRecord`, mixes pooled and standalone storage, and must preserve null-termination/alignment invariants. Fault-in/import policy (`SingleNode` vs `FullTree`) affects consistency and performance tradeoffs.
- Study notes: study in layers: index record format, data-record layout, store/load paths, then upstream import/fault-in. The comments at the top document the persistent file naming and storage schema well.

## `sources/llvm-project/llvm/lib/CAS/OnDiskKeyValueDB.cpp`
- Purpose: implements a fixed-key-size/fixed-value-size on-disk trie-backed key/value database, used here for action-cache storage.
- Important symbols: `OnDiskKeyValueDB::put()`, `get()`, `open()`, `validate()`, and helper `validateOnDiskKeyValueDB()`.
- Dependencies/integration: built on `OnDiskTrieRawHashMap`, optionally paired with `UnifiedOnDiskCache` so cache misses can be faulted in from upstream and values can be validated as object IDs against an `OnDiskGraphDB`.
- Risks: value size is strict and enforced at write time. When unified-cache integration is enabled, cache correctness depends on object-ID validation across primary/upstream graph DBs.
- Study notes: compared to `OnDiskGraphDB`, this file is intentionally simple: fixed-size blobs plus optional upstream fault-in semantics.
