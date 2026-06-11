## `sources/llvm-project/llvm/unittests/BinaryFormat/MsgPackReaderTest.cpp`
- Purpose: exercises `llvm::msgpack::Reader` against raw MessagePack byte sequences and checks decoded `Object` state.
- Important symbols: fixture `MsgPackReader` owns reusable `Buffer` and decoded `Object Obj`; every test calls `Reader::read(Obj)` and inspects `ContinueOrErr`, `Obj.Kind`, and payload fields like `Int`, `UInt`, `Float`, `Raw`, `Length`, `Extension`.
- Coverage in the visible chunk: sequential reads, nil/bool, signed and unsigned integer width boundaries, floats, strings/binary blobs, arrays/maps, and extension formats including fixed-size and variable-size ext headers.
- Dependencies: `llvm/BinaryFormat/MsgPackReader.h`, `llvm/BinaryFormat/MsgPack.h`, and GoogleTest.
- Integration role: this is the main conformance net for the reader’s wire-format decoding and EOF behavior, especially width-selection and big-endian header interpretation.
- Risks: tests are largely “happy path” and visible code does not cover malformed/truncated input, error payloads, nesting semantics, or container element streaming beyond header lengths.
- Study notes: the boolean-like `ContinueOrErr` protocol is important: success + `true` means one object decoded, success + `false` means clean end of stream.

## `sources/llvm-project/llvm/unittests/BinaryFormat/MsgPackWriterTest.cpp`
- Purpose: validates that `llvm::msgpack::Writer` emits canonical MessagePack encodings into a `raw_string_ostream`.
- Important symbols: fixture `MsgPackWriter` wires `Buffer`, `raw_string_ostream OStream`, and `Writer MPWriter`; tests call overloads like `write(...)`, `writeNil()`, `writeArraySize()`, `writeMapSize()`, and `writeExt(...)`.
- Coverage: exact byte encodings for scalar values, string/bin length class transitions, array/map size transitions, ext formats, and compatibility mode behaviors (`Writer CompatWriter(OStream, true)`).
- Dependencies: `MsgPackWriter.h`, `MsgPack.h`, `MemoryBufferRef`, and GTest death tests for forbidden binary emission in compatibility mode.
- Integration role: locks down encoder selection rules so writer output stays readable by the paired reader and by external MessagePack consumers.
- Risks: the fixture reuses the same `raw_string_ostream`; tests relying on `Buffer.clear()` assume stream state remains valid. Visible tests do not cover nested object composition or malformed API usage beyond the compatibility-mode death test.
- Study notes: thresholds are explicit and educational: fixint/fixstr/fixarray/fixmap cutovers are encoded as boundary-value tests.

## `sources/llvm-project/llvm/unittests/BinaryFormat/SFrameTest.cpp`
- Purpose: validates ABI-facing layout and flag bitfield helpers for SFrame record structs in both little- and big-endian instantiations.
- Important symbols: templated fixture `SFrameTest<EndianT>`, `Preamble`, `Header`, `FuncDescEntry`, `FrameRowEntryAddr*`, `FDE.Info`, and `FREInfo`.
- Dependencies: `llvm/BinaryFormat/SFrame.h`, `<type_traits>`, typed GoogleTest suites.
- Integration role: protects binary compatibility by asserting triviality and exact `sizeof(...)` for on-disk/on-wire structures, then verifies getter/setter bit packing for FDE/FRE metadata.
- Risks: tests only cover size/triviality and selected flag combinations, not full serialization, reserved bits, or cross-struct parsing.
- Study notes: the typed test suite makes endianness part of the API contract; any padding or bitfield change will trip these assertions immediately.

## `sources/llvm-project/llvm/unittests/BinaryFormat/TestFileMagic.cpp`
- Purpose: checks `identify_magic` classification of many binary/container signatures and a few negative cases.
- Important symbols: custom `ASSERT_NO_ERROR` macro, fixture `MagicTest`, test-local `types[]` table pairing raw magic bytes with expected `file_magic`.
- Dependencies: `llvm/BinaryFormat/Magic.h`, filesystem/path support, `raw_fd_ostream`, `StringRef`.
- Integration role: regression suite for LLVM’s file-type sniffing used before heavier parsers are invoked.
- Risks: the test writes temp files but ultimately asserts on `identify_magic(magic)` from the in-memory bytes, so filesystem interaction is mostly setup noise here. Coverage is signature-based only, not full file validation.
- Study notes: several cases intentionally collapse multiple concrete formats to the same enum, e.g. big and z/OS archives both map to `file_magic::archive`.

## `sources/llvm-project/llvm/unittests/Bitcode/BitReaderTest.cpp`
- Purpose: exercises lazy bitcode materialization, metadata/type-upgrade callbacks, and bitcode reader edge cases.
- Important symbols: helpers `parseAssembly`, `writeModuleToBuffer`, `getLazyModuleFromAssembly`, metadata pretty-printer `mdToString`, recursive type extractor `getTypeMetadataEntry`, and `ParserCallbacks`.
- Dependencies: AsmParser, Bitcode reader/writer, IR classes (`Module`, `Function`, `Metadata`, `PoisonValue`), verifier, `BitReaderTestCode.h`.
- Integration role: validates that bitcode loading preserves semantic correctness during lazy materialization and during typed-pointer-to-opaque-pointer upgrades, including callback hooks that expose old type information.
- Risks: helper failures call `report_fatal_error`, so buggy tests abort hard. Metadata stringification uses `llvm_unreachable` for unsupported shapes, which makes the test intentionally narrow.
- Study notes: the most interesting path is callback-based recovery of legacy type information during parsing; this is not generic metadata printing but a targeted probe of upgrade internals.

## `sources/llvm-project/llvm/unittests/Bitcode/BitReaderTestCode.h`
- Purpose: embeds golden bitcode byte arrays used by `BitReaderTest.cpp`.
- Important symbols: `AccessFunctionTypeInfoBc[]` and `AccessMetadataTypeInfoBc[]`, with source IR sketches in comments.
- Dependencies: none beyond inclusion guards; consumed directly as `StringRef` binary payloads.
- Integration role: provides stable, compiler-independent fixtures for upgrade tests that need exact legacy bitcode encodings rather than regenerated current IR.
- Risks: the arrays are opaque and hard to audit manually; accidental regeneration with a newer producer could silently change the upgrade scenario if comments and bytes diverge.
- Study notes: comments above each blob are essential; they describe the intended legacy typed-pointer structure the tests reconstruct.

## `sources/llvm-project/llvm/unittests/Bitcode/CMakeLists.txt`
- Purpose: defines the `BitcodeTests` unit test target.
- Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `AsmParser`, `BitReader`, `BitWriter`, `Core`, `Support`; sources are `BitReaderTest.cpp` and `DataLayoutUpgradeTest.cpp`.
- Dependencies: LLVM’s unittest CMake helpers from the parent tree.
- Integration role: keeps bitcode tests linked only against the components they exercise.
- Risks: missing link components would fail at build/link time rather than runtime; this file is also the visibility boundary for which tests land in the `BitcodeTests` binary.
- Study notes: `BitReaderTestCode.h` is header-only fixture data and therefore not listed as a compilation unit.

## `sources/llvm-project/llvm/unittests/Bitcode/DataLayoutUpgradeTest.cpp`
- Purpose: regression-tests `UpgradeDataLayoutString` across many target triples and legacy layout spellings.
- Important symbols: three tests split into upgrade cases, no-op cases, and empty-layout behavior.
- Dependencies: `llvm/IR/AutoUpgrade.h`.
- Integration role: protects IR/bitcode compatibility by ensuring old datalayout strings are normalized for modern targets without mutating already-correct inputs.
- Risks: coverage is target-string driven and table-like; it proves expected string rewrites but not downstream semantic effects in codegen.
- Study notes: AMDGPU, SPIR/SPIR-V, PowerPC/AIX, SystemZ, RISC-V, LoongArch, SPARC, MIPS, WebAssembly, and AArch64 all have target-specific upgrade rules visible here.

## `sources/llvm-project/llvm/unittests/Bitstream/BitstreamReaderTest.cpp`
- Purpose: validates low-level bitstream cursor behavior and blob record reading.
- Important symbols: `BitstreamCursor`, `SimpleBitstreamCursor`, `BitstreamEntry`, streaming test `readRecordWithBlobWhileStreaming`.
- Dependencies: bitstream reader/writer headers, `BitCodeAbbrev`, `SmallVector`, GTest.
- Integration role: guards primitive cursor APIs that underpin LLVM bitcode/container readers.
- Risks: tests emphasize correct reads and cursor position tracking; malformed abbreviation streams and many error paths are not exercised here.
- Study notes: `readRecordWithBlobWhileStreaming` is the key interoperability test, building a real block + abbrev + blob record and reading it back without assuming full materialization.

## `sources/llvm-project/llvm/unittests/Bitstream/BitstreamWriterTest.cpp`
- Purpose: tests `BitstreamWriter` blob emission and file-backed flushing behavior.
- Important symbols: direct blob tests plus parameterized `BitstreamWriterFlushTest` over flush thresholds `0` and `1`.
- Dependencies: bitstream reader/writer, temp-file helpers, memory buffers, gmock/gtest.
- Integration role: verifies that writer buffering/flush strategy preserves bitstream correctness for plain writes, subblocks, and raw blob emission.
- Risks: file-based flush tests validate content but not performance or partial-failure behavior.
- Study notes: the `emitBlobWithSize` test reconstructs the exact expected encoding manually with another `BitstreamWriter`, showing how size prefix + word alignment should work.

## `sources/llvm-project/llvm/unittests/Bitstream/CMakeLists.txt`
- Purpose: defines the `BitstreamTests` unittest target.
- Important symbols/configuration: links `BitstreamReader`; sources are `BitstreamReaderTest.cpp` and `BitstreamWriterTest.cpp`.
- Dependencies: parent unittest macros resolve the rest.
- Integration role: packages bitstream read/write tests into one binary.
- Risks: `BitstreamWriterTest.cpp` also uses writer APIs; any transitive link dependency on writer support is expected to come through linked libraries or object structure.
- Study notes: minimal link set suggests these tests are intended to stay close to the foundational bitstream layer.

## `sources/llvm-project/llvm/unittests/CAS/ActionCacheTest.cpp`
- Purpose: verifies basic `ActionCache` semantics under the shared `CASTest` parameterization.
- Important symbols: tests `ActionCacheHit`, `ActionCacheMiss`, `ActionCacheRewrite`; helpers come from `CASTestConfig`.
- Dependencies: `ActionCache`, `ObjectStore`, test error matchers, parameterized CAS environments.
- Integration role: checks cache key/value behavior independently of the concrete backend, because `CASTest` instantiations cover in-memory and optionally on-disk variants.
- Risks: semantics tested are intentionally narrow: hit, miss, and rewrite policy. No concurrency, persistence, or eviction logic here.
- Study notes: rewrite semantics are strict: changing an existing key to a different value is expected to fail.

## `sources/llvm-project/llvm/unittests/CAS/BuiltinObjectHasherTest.cpp`
- Purpose: ensures buffer hashing and file hashing agree for the built-in object hasher.
- Important symbols: `BuiltinObjectHasher<HasherT>` with `HasherT = BLAKE3`, `hashObject`, `hashFile`.
- Dependencies: BLAKE3 support, temp-file helpers, `MemoryBuffer`.
- Integration role: validates that file-backed CAS ingestion and in-memory CAS hashing produce identical digests.
- Risks: only checks one backend hasher and one large-file scenario; no reference-list hashing coverage here.
- Study notes: the test deliberately writes repeated binary-ish data to avoid trivial short-input cases.

## `sources/llvm-project/llvm/unittests/CAS/BuiltinUnifiedCASDatabasesTest.cpp`
- Purpose: checks a subtle persistence contract in unified on-disk CAS databases: a materialization check should pin data against garbage collection.
- Important symbols: `createOnDiskUnifiedCASDatabases`, `ObjectStore::setSizeLimit`, `isMaterialized`, `pruneStorageData`.
- Dependencies: on-disk CAS support via `OnDiskCASTest`, action cache/object store APIs.
- Integration role: protects GC behavior when clients query object materialization before pruning.
- Risks: single-object scenario only; does not explore multiple references or cache interactions.
- Study notes: the test repeatedly reopens the databases to ensure the protection survives process/database lifecycle boundaries.

## `sources/llvm-project/llvm/unittests/CAS/CASTestConfig.cpp`
- Purpose: provides CAS test backend instantiation and custom-hasher utilities.
- Important symbols: `CustomHasherOnDiskCASTest::{store,digest}`, `createInMemory`, `createOnDisk`, and `INSTANTIATE_TEST_SUITE_P(...)` calls for in-memory, on-disk, builtin, and SHA1 variants.
- Dependencies: `OnDiskCommonUtils`, `ObjectStore`, `ActionCache`, `SHA1`, `BuiltinObjectHasher`.
- Integration role: centralizes backend matrix setup so individual CAS tests stay backend-agnostic.
- Risks: on-disk coverage is compiled out under `!LLVM_ENABLE_ONDISK_CAS`; test breadth therefore depends on build configuration.
- Study notes: `setMaxOnDiskCASMappingSize()` uses `std::call_once`, making the reduced test mapping size a global shared knob.

## `sources/llvm-project/llvm/unittests/CAS/CASTestConfig.h`
- Purpose: declares shared CAS test fixtures, environment structs, and helper APIs.
- Important symbols: `CASTestingEnv`, `OnDiskCASTest`, `CustomHasherParam`, `CustomHasherOnDiskCASTest`, and parameterized `CASTest`.
- Dependencies: CAS interfaces, temp-dir helpers, GTest, Windows version helpers.
- Integration role: this is the abstraction layer that lets the same test bodies run against multiple CAS implementations and skip unsupported platforms cleanly.
- Risks: `CASTest::createObjectStore()` and `createActionCache()` each advance `NextCASIndex`, so paired objects may come from separate environment instances by design.
- Study notes: Windows gating skips CAS tests on pre-Windows 11 builds, which matters when interpreting test absence in CI.

## `sources/llvm-project/llvm/unittests/CAS/CMakeLists.txt`
- Purpose: configures the `CASTests` target and optional on-disk CAS source set.
- Important symbols/configuration: `ONDISK_CAS_TEST_SOURCES`, `LLVM_OPTIONAL_SOURCES`, conditional `unset(...)` when `LLVM_ENABLE_ONDISK_CAS` is off, `LLVM_LINK_COMPONENTS` = `Support`, `CAS`, `TestingSupport`.
- Dependencies: parent unittest macros and `LLVMTestingSupport`.
- Integration role: compile-time feature gating for the large on-disk CAS test surface.
- Risks: optional sources disappear entirely when on-disk CAS is disabled, so missing runtime coverage is configuration-driven, not necessarily a regression.
- Study notes: `OnDiskCommonUtils.cpp` is built unconditionally because even non-optional tests include it.

## `sources/llvm-project/llvm/unittests/CAS/NamedValuesSchemaTest.cpp`
- Purpose: exercises the CAS-backed `NamedValuesSchema` as a deterministic map/tree schema.
- Important symbols: `NamedValuesSchema`, `NamedValuesEntry`, `NamedValuesProxy`, `Builder`, `lookup`, `forEachEntry`.
- Dependencies: in-memory `ObjectStore`, CAS IDs/refs, error matchers.
- Integration role: validates schema determinism across CAS instances, sorted construction, traversal, lookup, nested trees, and duplicate-name rejection.
- Risks: tests lean on CAS ID stability across stores with identical content; that is core to the schema contract, but if hashing behavior changes many assertions will fail noisily.
- Study notes: the large “Basic” test is both functional and cross-store determinism coverage; it is the best entry point for understanding schema semantics.

## `sources/llvm-project/llvm/unittests/CAS/ObjectStoreTest.cpp`
- Purpose: broad coverage for `ObjectStore` blob/node creation, retrieval, validation, file APIs, parallel access, and on-disk sizing behavior.
- Important symbols: parameterized `CASTest`, helpers `testBlobsParallel*`, many tests for `createProxy`, `store`, `getProxy`, `validateObject`, `storeFromFile`, `exportDataToFile`.
- Dependencies: CAS core, `OnDiskCommonUtils`, thread pool/random/file helpers, build flag `LLVM_ENABLE_THREADS`.
- Integration role: this is the primary behavior suite for CAS object identity, content-address stability, persistence boundaries between stores, and basic concurrency.
- Risks: some parallel tests busy-wait on shared state; acceptable in tests but worth noting. On-disk multi-CAS tests intentionally subvert normal shared mapping assumptions with symlinked paths.
- Study notes: there is a useful distinction between “blob” APIs (`createProxy`) and generic node APIs (`store` with refs); both are tested for stable identity.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskCASLoggerTest.cpp`
- Purpose: validates formatting and robustness of the on-disk CAS event logger under multi-thread and multi-process writes.
- Important symbols: fixture `OnDiskCASLoggerTest`, helpers `writeToLog`, `checkLog`, command-line option `cas-log-dir`.
- Dependencies: `OnDiskCASLogger`, process/thread helpers, UTF conversion for Windows env handling, line iteration, temp dirs.
- Integration role: protects diagnostic logging infrastructure used for on-disk CAS debugging and postmortem analysis.
- Risks: disabled on Windows in this file. `checkLog` validates structure, not semantic completeness of each event payload.
- Study notes: the test filters out `GTEST_` environment variables before spawning child processes to avoid contaminating subprocess test selection.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskCommonUtils.cpp`
- Purpose: implements shared temp-file generators for CAS on-disk tests.
- Important symbols: `createSmallFile`, `createLargeFile`, `createLargePageAlignedFile`.
- Dependencies: alignment/process/filesystem helpers, `TempFile`.
- Integration role: normalizes test inputs for file-backed object storage and page-alignment-sensitive behavior.
- Risks: contents are synthetic and repetitive; good for storage mechanics, not for parser realism.
- Study notes: `createLargePageAlignedFile` explicitly checks the file size is page-size aligned, which downstream tests use to probe nul-termination behavior of mapped files.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskCommonUtils.h`
- Purpose: header-only helper library for on-disk CAS tests.
- Important symbols: aliases `HasherT`, `HashType`, `ValueType`; digest helpers for strings/files; `store`, `cachePut`, `cacheGet`, `printTree`; declarations for temp-file creators.
- Dependencies: on-disk CAS DB classes, `BuiltinObjectHasher`, BLAKE3, testing error helpers.
- Integration role: small convenience layer that turns low-level graph/key-value APIs into deterministic testing operations.
- Risks: helpers often use `EXPECT_THAT_ERROR`, so they embed test assertions inside utility code; convenient but less reusable outside GTest.
- Study notes: `printTree` is the recursive tree visualizer many on-disk graph tests compare against.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskDataAllocatorTest.cpp`
- Purpose: validates basic allocation semantics for `OnDiskDataAllocator`.
- Important symbols: `OnDiskDataAllocator::create`, `allocate`, `get`, `capacity`, `size`, and `MappedFileRegionArena::getAlign()`.
- Dependencies: enabled only under `LLVM_ENABLE_ONDISK_CAS`.
- Integration role: low-level correctness check for the file-backed data pool used by higher on-disk CAS structures.
- Risks: only a small single-process scenario; no reopen, persistence, or fragmentation behavior tested.
- Study notes: alignment is part of the contract, and the test enforces it on every small allocation.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskGraphDBTest.cpp`
- Purpose: heavy coverage of `OnDiskGraphDB` storage, lookup, validation, upstream fault-in policies, file-backed objects, and storage accounting.
- Important symbols: `OnDiskGraphDB::open`, `FaultInPolicy::{SingleNode,FullTree}`, `store`, `digest`, `load`, `containsObject`, `getStorageSize`, `getInternalFileBackedObjectData`.
- Dependencies: `CASTestConfig`, `OnDiskCommonUtils`, memory buffers, optional `EXPENSIVE_CHECKS`.
- Integration role: core regression suite for the persistent graph database that underpins on-disk CAS.
- Risks: many tests depend on deterministic hashing and exact fault-in policy persistence. Some scenarios are configuration-gated and may not run everywhere.
- Study notes: the fault-in tests clearly show the difference between copying only the requested node versus recursively importing an entire reachable tree.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskKeyValueDBTest.cpp`
- Purpose: checks basic put/get/idempotence/validation/storage-growth behavior of `OnDiskKeyValueDB`.
- Important symbols: `OnDiskKeyValueDB::open`, `get`, `put`, `validate`, `getStorageSize`, `getHardStorageLimitUtilization`.
- Dependencies: `CASTestConfig`, `OnDiskCommonUtils`.
- Integration role: validates the persistent key-value side of unified CAS storage.
- Risks: update semantics are “first write wins” in the tested scenario; conflict/error policies beyond that are not explored.
- Study notes: the test explicitly confirms that a second `put` with the same key returns the original value rather than overwriting it.

## `sources/llvm-project/llvm/unittests/CAS/OnDiskTrieRawHashMapTest.cpp`
- Purpose: tests the raw on-disk trie used as a hash map for fixed-size hash/data pairs.
- Important symbols: parameterized fixture over hash byte width, `insert`, `find`, `recoverFromFileOffset`, `validate`, `capacity`, `size`.
- Dependencies: `OnDiskTrieRawHashMap`, alignment helpers, optional on-disk CAS build.
- Integration role: validates the storage primitive likely used by higher-level on-disk indices.
- Risks: mutation-after-insert is exercised by writing directly through returned mapped data, so correctness depends on shared mapped memory visibility.
- Study notes: the test intentionally opens multiple instances on the same trie file to verify that persisted inserts are visible across handles.

## `sources/llvm-project/llvm/unittests/CAS/ProgramTest.cpp`
- Purpose: process-level tests for `MappedFileRegionArena` shared-file behavior.
- Important symbols: fixture `CASProgramTest`, helper `emptyConstructor`, tests `MappedFileRegionArenaTest` and `MappedFileRegionArenaSizeTest`.
- Dependencies: process spawning, environment propagation, thread pool, exponential backoff, filesystem.
- Integration role: validates that the arena works correctly across processes, not just within one address space.
- Risks: enabled only with `LLVM_ENABLE_ONDISK_CAS`; uses environment variables and subprocess self-invocation, which can be fragile in unusual test harnesses.
- Study notes: `MappedFileRegionArenaSizeTest` asserts that reopening with a larger requested capacity does not silently resize an existing mapping.

## `sources/llvm-project/llvm/unittests/CAS/UnifiedOnDiskCacheTest.cpp`
- Purpose: end-to-end test of `UnifiedOnDiskCache` combining graph DB, key-value DB, validation, size-limit tracking, and garbage collection.
- Important symbols: `UnifiedOnDiskCache::open`, `getGraphDB`, `getKeyValueDB`, `validateIfNeeded`, `hasExceededSizeLimit`, `needsGarbageCollection`, `collectGarbage`.
- Dependencies: custom-hasher parameterized fixture, `OnDiskCommonUtils`, recursive file-size counter `countFileSizes`.
- Integration role: highest-level persistence/GC regression suite for unified CAS storage.
- Risks: GC expectations are scenario-specific: some objects/keys survive because they remain roots, others are intentionally collected. Changing root policy would affect many assertions.
- Study notes: this test is a good map of retention semantics: root graph objects and cache entries can keep data alive across GC cycles.

## `sources/llvm-project/llvm/unittests/CGData/CMakeLists.txt`
- Purpose: defines `CGDataTests`.
- Important symbols/configuration: links `${LLVM_TARGETS_TO_BUILD}`, `CGData`, `CodeGen`, `Core`, `Support`; sources cover outlined hash trees and stable function maps.
- Dependencies: LLVMTestingSupport is linked privately.
- Integration role: packages codegen-data serialization/data-structure tests separately from general CodeGen tests.
- Risks: inclusion of `${LLVM_TARGETS_TO_BUILD}` makes this target broad in target dependencies.
- Study notes: all four CGData sources focus on deterministic structures and record serialization.

## `sources/llvm-project/llvm/unittests/CGData/OutlinedHashTreeRecordTest.cpp`
- Purpose: tests the record wrapper around `OutlinedHashTree`, including human-readable and serialized forms.
- Important symbols: `OutlinedHashTreeRecord`, `HashTree->insert`, `print`, `serialize`, `deserialize`, `serializeYAML`, `deserializeYAML`.
- Dependencies: CGData record class, YAML I/O, gmock/gtest.
- Integration role: ensures a persisted outlined-hash tree can round-trip through binary and YAML representations while remaining stable under insertion-order changes.
- Risks: test compares textual dumps, so formatting changes are API-visible to this suite.
- Study notes: the `Stable` test shows determinism is expected at print/serialization level, not just at lookup semantics.

## `sources/llvm-project/llvm/unittests/CGData/OutlinedHashTreeTest.cpp`
- Purpose: validates the underlying trie-like `OutlinedHashTree` container.
- Important symbols: `insert`, `clear`, `find`, `merge`, `size`, `depth`.
- Dependencies: `llvm/CGData/OutlinedHashTree.h`.
- Integration role: basic correctness suite for the structure consumed by `OutlinedHashTreeRecord`.
- Risks: tests cover small integer sequences only; no stress or serialization here.
- Study notes: duplicate inserts accumulate terminal counts rather than creating duplicate nodes.

## `sources/llvm-project/llvm/unittests/CGData/StableFunctionMapRecordTest.cpp`
- Purpose: tests record-level printing and round-tripping for `StableFunctionMap`.
- Important symbols: `StableFunctionMapRecord`, `StableFunction`, `CGDataPatchItem`, `CGDataOStream::patch`, YAML serialization helpers.
- Dependencies: codegen data writer, YAML, gmock/gtest.
- Integration role: preserves stable persisted form for mergeability metadata about functions.
- Risks: binary serialization requires a patch phase after initial write; forgetting that in real code would break offsets, and this test specifically models the intended usage.
- Study notes: ordering is defined by hash, then module name, then function name.

## `sources/llvm-project/llvm/unittests/CGData/StableFunctionMapTest.cpp`
- Purpose: tests the in-memory stable-function map’s naming, insertion, merge, and finalize filtering logic.
- Important symbols: `StableFunctionMap`, `StableFunction`, `getIdOrCreateForName`, `merge`, `finalize`, `SizeType`.
- Dependencies: gmock matchers are used heavily for map/content assertions.
- Integration role: validates the pre-serialization semantics that identify potentially mergeable functions.
- Risks: `finalize()` aggressively drops entries deemed non-mergeable or redundant; tests only cover a few mismatch patterns.
- Study notes: hash collisions are expected and meaningful here; mergeability is refined later by instruction-count and operand-hash compatibility.

## `sources/llvm-project/llvm/unittests/CMakeLists.txt`
- Purpose: top-level unittest aggregation and helper definitions.
- Important symbols/configuration: custom target `UnitTests`, helper functions `add_llvm_unittest`, `add_llvm_unittest_with_input_files`, `add_llvm_target_unittest`, GCC-specific `-Wno-dangling-else`, and the long `add_subdirectory(...)` list.
- Dependencies: CMake unittest infrastructure.
- Integration role: root entry point for LLVM unittests; every subdirectory here becomes part of the overall test build.
- Risks: the comment explains why GCC’s dangling-else warning is suppressed globally for unittests; changing macro style or warning policy would affect many test files.
- Study notes: unittests always link static LLVM libs to avoid hidden-symbol issues with `libLLVM.so`.

## `sources/llvm-project/llvm/unittests/CodeGen/AMDGPUMetadataTest.cpp`
- Purpose: verifies that AMDGPU PAL metadata attached at IR pass time survives through object emission into the generated ELF.
- Important symbols: custom `ModulePass` `AddMetadataPass`, named metadata key `amdgpu.pal.metadata.msgpack`, fixture `AMDGPUSelectionDAGTest`.
- Dependencies: target initialization, target lookup via `TargetRegistry`, `TargetMachine`, legacy pass manager.
- Integration role: regression test across pass pipeline and asm/object emission boundaries, not just IR metadata attachment.
- Risks: target availability is environment-dependent; the test skips when `amdgcn--amdpal` is unavailable.
- Study notes: the encoded metadata string is MessagePack bytes, but the assertion just checks that `"Vulkan"` appears in the emitted ELF payload.

## `sources/llvm-project/llvm/unittests/CodeGen/AllocationOrderTest.cpp`
- Purpose: tests register allocation ordering logic from the internal `AllocationOrder` utility.
- Important symbols: helper `loadOrder`, constructor inputs `Hints`, `Order`, and `HardHints`, plus iterator method `isHint()` and `getOrderLimitEnd`.
- Dependencies: private header `../lib/CodeGen/AllocationOrder.h`.
- Integration role: protects allocator heuristics around hint precedence, duplicate suppression, and limit-based truncation.
- Risks: because it includes a private library header, structural refactors in `lib/CodeGen` directly affect this test.
- Study notes: “hard hints” mean the iteration domain collapses to hints only; ordinary hints are prefixed but still fall through to the full order.

## `sources/llvm-project/llvm/unittests/CodeGen/AsmPrinterDwarfTest.cpp`
- Purpose: fine-grained API tests for `AsmPrinter` DWARF emission helpers and handler callbacks.
- Important symbols: fixture hierarchy built around `TestAsmPrinter`, tests for `emitDwarfSymbolReference`, `emitDwarfStringOffset`, `emitDwarfOffset`, `emitDwarfLengthOrOffset`, `emitDwarfUnitLength`, `getUnitLengthFieldByteSize`, and `AsmPrinterHandler`.
- Dependencies: codegen/MC/DWARF classes, gmock expectations on mock streamer methods.
- Integration role: validates backend-independent DWARF emission plumbing without needing full object-file parsing.
- Risks: these tests are tightly coupled to implementation details like emitted expression shape and byte widths; harmless refactors can require test updates.
- Study notes: the suite explicitly distinguishes COFF sec-rel emission from ELF symbol/value emission and also covers DWARF32 vs DWARF64 width differences.

## `sources/llvm-project/llvm/unittests/CodeGen/CCStateTest.cpp`
- Purpose: tests negative stack offset allocation behavior in `CCState`.
- Important symbols: `CCState Info(..., /*NegativeOffsets=*/true)`, repeated `AllocateStack`, `getStackSize`, `getAlignedCallFrameSize`.
- Dependencies: calling-convention lowering machinery and shared machine-function setup from `MFCommon.inc`.
- Integration role: protects stack slot placement rules for targets/ABIs that grow argument areas using negative offsets.
- Risks: only one mode is tested; positive-offset/default behavior is not covered here.
- Study notes: alignment effects are the whole point of the sequence; the offsets step by aligned boundaries, not just raw sizes.

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/CMakeLists.txt`
- Purpose: builds the `CGPluginTest` unittest and its companion plugin subtree.
- Important symbols/configuration: broad `LLVM_LINK_COMPONENTS`, `EXPORT_SYMBOLS` on the unittest target, then `unset(LLVM_LINK_COMPONENTS)` before adding the plugin subdirectory.
- Dependencies: plugin support and `LLVMTestingSupport`.
- Integration role: sets up both the host test executable and the plugin artifact needed for dynamic loading tests.
- Risks: `EXPORT_SYMBOLS` is essential here; without exported test-side symbols/plugin interaction may fail at runtime.
- Study notes: this is a specialized build setup distinct from ordinary unit tests because it exercises dynamic plugin loading.

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/Plugin/CMakeLists.txt`
- Purpose: builds the `CGTestPlugin` shared module on supported platforms.
- Important symbols/configuration: guarded out on Windows/Cygwin, uses `add_llvm_library(... MODULE BUILDTREE_ONLY ...)`, depends on generated intrinsics/tablegen outputs.
- Dependencies: plugin source files `CodeGenTestPass.cpp` and `Plugin.cpp`.
- Integration role: produces the dynamically loaded codegen plugin used by `PluginTest.cpp`.
- Risks: platform guard means plugin tests are effectively non-portable from this CMake definition alone.
- Study notes: `add_dependencies(CGPluginTest CGTestPlugin)` ensures the test executable is built after the plugin module.

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/Plugin/CodeGenTestPass.cpp`
- Purpose: implements a minimal machine-function pass used to prove plugin registration and execution.
- Important symbols: `CodeGenTest`, static `ID`, static `RunCallback`, `runOnMachineFunction`, `getPassName`, `INITIALIZE_PASS`.
- Dependencies: `MachineFunctionPass`, `MachineFrameInfo` include, standard pass registration macros.
- Integration role: this is the observable plugin payload; it both prints a lit-friendly message and triggers a callback for unit-test assertions.
- Risks: global static `RunCallback` is test-convenient but shared mutable state.
- Study notes: the pass always returns `true`, so it claims to modify the machine function even though the visible logic only prints/calls a callback.

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/Plugin/CodeGenTestPass.h`
- Purpose: declares the plugin test pass interface.
- Important symbols: `initializeCodeGenTestPass`, class `CodeGenTest`, static `RunCallback`.
- Dependencies: `MachineFunctionPass.h`; uses `using namespace llvm;` in a header.
- Integration role: shared contract between the plugin module and the host-side test executable.
- Risks: header-level `using namespace llvm;` is broad and would be undesirable in production headers, though acceptable in tightly scoped test code.
- Study notes: the include guard is a simple macro `CODEGEN_TEST_PASS`, not an LLVM-style path-qualified guard.

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/Plugin/Plugin.cpp`
- Purpose: registers the plugin’s target-pass-config callback and initializes the pass at load time.
- Important symbols: static `RegisterTargetPassConfigCallback X`, insertion point `&GCLoweringID`, constructor function `initCodeGenPlugin()`.
- Dependencies: codegen pass plumbing and pass registry.
- Integration role: glues the plugin into target pipelines so loading the shared object actually affects codegen pass scheduling.
- Risks: constructor-based initialization is platform/toolchain sensitive; the CMake guard avoids Windows here.
- Study notes: the callback inserts `CodeGenTest` before `GCLowering`, giving the test a deterministic hook point.

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/PluginTest.cpp`
- Purpose: verifies plugin loadability and that pass-config callbacks execute across targets.
- Important symbols: fixture `CGPluginTests`, tests `LoadPlugin` and `ExecuteCallback`, `DynamicLibrary::getLibrary`, `RegisterTargetPassConfigCallback`, `CodeGenTest::RunCallback`.
- Dependencies: target initialization, dynamic library support, legacy pass manager, target registry.
- Integration role: end-to-end confirmation that a codegen plugin can be discovered, loaded, and injected into codegen pipelines.
- Risks: guarded by `LLVM_ENABLE_PLUGINS`; target iteration skips entries that cannot emit MC, so coverage depends on configured targets.
- Study notes: the test closes the library after loading, then separately tests callback execution through an in-process registration path.

## `sources/llvm-project/llvm/unittests/CodeGen/CMakeLists.txt`
- Purpose: defines the main `CodeGenTests` target and includes subdirectories for `GlobalISel` and `CGPluginTest`.
- Important symbols/configuration: large `LLVM_LINK_COMPONENTS` set spanning analysis, asm, codegen, MC, passes, targets, etc.; long source list for core codegen unit tests.
- Dependencies: `LLVMTestingSupport` privately linked.
- Integration role: central build manifest for LLVM codegen unit coverage.
- Risks: this target has a very broad dependency surface; link or configuration churn in many subsystems can affect it.
- Study notes: plugin tests are separated into a subdirectory rather than folded into the main source list because they require extra build artifacts and dynamic-loading setup.
