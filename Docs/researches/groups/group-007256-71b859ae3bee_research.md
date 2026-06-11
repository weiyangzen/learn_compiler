## `sources/llvm-project/llvm/unittests/SandboxIR/TrackerTest.cpp`
- Purpose: regression suite for `sandboxir::Context` / tracker checkpoint semantics across IR mutation APIs: operand rewrites, instruction motion, insertion/removal, flag/metadata-like setters, EH terminators, globals, and debug-only snapshot checking.
- Important symbols: `TrackerTest` fixture with `parseIR()` and `getBasicBlockByName()`; repeated `Ctx.save()`, `Ctx.revert()`, `Ctx.accept()` usage; helper `checkCmpInst()`; debug-only `sandboxir::IRSnapshotChecker`.
- Dependencies: LLVM IR parser and core IR classes, `llvm/SandboxIR/*` wrappers, `gtest`, `gmock` matchers, and raw LLVM IR strings used as minimal programs.
- Integration role: validates that SandboxIR wrapper mutators stay reversible through the tracker, including control-flow objects (`CondBrInst`, `InvokeInst`, `SwitchInst`, funclet pads), memory/atomic instructions, globals/aliases/ifuncs, and instruction list editing.
- Risks: coverage is broad but highly example-driven; several `TODO` comments note missing multi-instruction pattern tests; many assertions only check local state after revert, not deeper invariants like use-lists across more complex CFGs.
- Study notes: this file is the best catalog of mutable SandboxIR APIs and expected transactional behavior; note nested checkpoint tests under `#ifndef NDEBUG`, and that some tests call `Tracker.save()` directly while others use `Ctx.save()`.

## `sources/llvm-project/llvm/unittests/SandboxIR/TypesTest.cpp`
- Purpose: validates SandboxIR type wrappers against LLVM type behavior, including predicates, factory helpers, scalar/vector/byte type conversions, and wrapper identity reuse through `sandboxir::Context`.
- Important symbols: `SandboxTypeTest` fixture; `sandboxir::Type` predicate coverage via `CHK` macro; specialized tests for `PointerType`, `ArrayType`, `StructType`, `VectorType`, `FixedVectorType`, `ScalableVectorType`, `IntegerType`, and custom `ByteType`.
- Dependencies: LLVM `Type`, `DataLayout`, constants, IR parser; SandboxIR `Context`, `Function`, and `Constant`; `SmallPtrSet` for `isSized()` visitation.
- Integration role: confirms SandboxIR type objects mirror LLVM type APIs and can be created/retrieved canonically from a context, which matters for any pass or IR transform using typed SandboxIR values.
- Risks: mainly API-parity tests, not ABI/layout tests; behavior depends on LLVM’s underlying type factories, so failures likely indicate wrapper drift rather than standalone logic bugs.
- Study notes: `ByteType` is the most SandboxIR-specific area here, including `getMask()`, byte/int conversion helpers, and `isByteTy(bitwidth)` checks.

## `sources/llvm-project/llvm/unittests/SandboxIR/UtilsTest.cpp`
- Purpose: tests `sandboxir::Utils` helpers for memory-location extraction, pointer-distance reasoning, expected-value/type derivation, bit-width queries, and base-pointer grouping.
- Important symbols: `UtilsTest` fixture; `memoryLocationGetOrNone`, `getPointerDiffInBytes`, `atLowerAddress`, `getExpectedValue`, `getExpectedType`, `getNumBits`, `getMemInstructionBase`.
- Dependencies: LLVM analyses (`DominatorTree`, `TargetLibraryInfo`, `BasicAAResult`, `AAResults`, `LoopInfo`, `ScalarEvolution`, `AssumptionCache`) plus SandboxIR wrappers.
- Integration role: bridges SandboxIR objects to analysis-heavy LLVM utilities; especially relevant for memory dependence, vectorization-style address reasoning, and instruction classification.
- Risks: pointer-difference tests only exercise structured GEP/load cases with `float`; behavior for opaque/non-affine pointer arithmetic is not covered here.
- Study notes: `GetExpected` shows helper intent clearly: stores map to stored value, returns map to return value, and void returns yield `nullptr`.

## `sources/llvm-project/llvm/unittests/Support/ARMAttributeParser.cpp`
- Purpose: verifies parsing of ARM ELF build attributes from synthetic `.ARM.attributes`-like byte blobs.
- Important symbols: `AttributeSection::write()` builds a minimal AEABI attribute section; helpers `testBuildAttr`, `testParseError`, and `testTagString`; many tests map raw numeric tag/value pairs to `ARMBuildAttrs` enums.
- Dependencies: `ARMAttributeParser`, `ARMBuildAttributes`, `ELFAttributes`, `gtest`, `raw_string_ostream`.
- Integration role: regression coverage for toolchain metadata parsing that affects ARM target feature/ABI interpretation from object files.
- Risks: writer hardcodes a tiny section shape and little-endian parsing only; tests emphasize accepted enum mappings more than malformed-layout robustness.
- Study notes: `UnknownCPU_arch` is the explicit negative-path test; the rest serve as an enum compatibility matrix.

## `sources/llvm-project/llvm/unittests/Support/AddressRangeTest.cpp`
- Purpose: tests `AddressRange`, `AddressRanges`, and `AddressRangesMap` semantics for containment, ordering, intersection, merging, and mapped-value preservation.
- Important symbols: `AddressRange::contains`, `intersects`, `isContiguousWith`; `AddressRanges::insert/contains/clear`; `AddressRangesMap::insert/getRangeThatContains`.
- Dependencies: `llvm/ADT/AddressRanges.h`, `gtest`, `gmock`, and LLVM error test helpers.
- Integration role: validates generic range bookkeeping utilities used by address-based tooling or binary analysis layers.
- Risks: random tests use `std::srand(std::time(nullptr))`, so failures could be data-dependent and non-reproducible unless inputs are captured; mapped-range behavior is subtle and asserted via many exact layout expectations.
- Study notes: the map tests are the most informative part, showing that overlapping inserts can split ranges instead of coalescing when mapped values differ.

## `sources/llvm-project/llvm/unittests/Support/AlignOfTest.cpp`
- Purpose: stress-tests `AlignedCharArrayUnion` size/alignment calculations across primitive, array, inheritance-heavy, and virtual-inheritance-heavy C++ types.
- Important symbols: numerous intentionally odd test structs (`D*`, `V*`), template `T<M>`, and one large `BasicAlignedArray` test.
- Dependencies: `llvm/Support/AlignOf.h`, `Compiler.h`, `gtest`; compiler-specific warning pragmas.
- Integration role: validates low-level storage utility correctness for placement-buffer patterns used across LLVM support code.
- Risks: highly compiler-sensitive; file intentionally suppresses warnings and explicitly exempts some MSVC cases where compiler `alignof`/`sizeof` behavior is known problematic.
- Study notes: this is portability coverage more than algorithmic logic; the file mostly documents edge-type shapes that previously broke alignment utilities.

## `sources/llvm-project/llvm/unittests/Support/AlignmentTest.cpp`
- Purpose: verifies `Align`, `MaybeAlign`, and alignment helper functions/macros for creation, arithmetic, encoding, comparison, rounding, and debug assertions.
- Important symbols: `Align::Of`, `Align::Constant`, `alignTo`, `alignAddr`, `isAligned`, `offsetToAlignment`, `encode/decodeMaybeAlign`, `assumeAligned`; death tests for invalid constructors and overflow.
- Dependencies: `llvm/Support/Alignment.h`, `STLExtras`, `gtest`; optional MSVC warning suppression.
- Integration role: regression suite for the central alignment abstraction used by allocators, streams, and target-independent memory/layout code.
- Risks: death tests only compile in debug builds; coverage assumes power-of-two alignment model exclusively, which is the API contract.
- Study notes: the test set is a compact spec for `Align` semantics, especially saturation/validation around zero and non-power-of-two inputs.

## `sources/llvm-project/llvm/unittests/Support/AllocatorTest.cpp`
- Purpose: tests `BumpPtrAllocator` slab allocation, move semantics, reset behavior, alignment handling, zero-sized allocations, growth policies, object identification, and large-alignment edge cases.
- Important symbols: `BumpPtrAllocator`, `BumpPtrAllocatorImpl`, `identifyObject`, `MockSlabAllocator`, slab-count and memory-size assertions.
- Dependencies: `llvm/Support/Allocator.h`, `gtest`, `cstdlib`, support alignment helpers via allocator internals.
- Integration role: validates one of LLVM’s core arena allocators, which underpins many higher-level data structures and parsing pipelines.
- Risks: tests inspect slab counts and memory totals, so changes to allocator growth heuristics can legitimately break them; `TestBigAlignment` relies on a custom slab allocator trick to force alignment behavior.
- Study notes: `TestZero` explains the non-null contract for zero-byte allocations; `identifyObject` distinguishes normal slabs vs custom slabs by sign of returned index.

## `sources/llvm-project/llvm/unittests/Support/ArrayRecyclerTest.cpp`
- Purpose: validates `ArrayRecycler<T>` bucket sizing and reuse behavior when paired with a `BumpPtrAllocator`.
- Important symbols: `Object`, `ARO::Capacity`, `allocate`, `deallocate`, `clear`, `Capacity::get`, `Capacity::getNext`.
- Dependencies: `llvm/Support/ArrayRecycler.h`, `Allocator.h`, `gtest`.
- Integration role: covers a small pooling utility that reuses fixed-capacity arrays without individual frees.
- Risks: tests assume current LIFO-ish recycling order, though the file notes reverse deallocation order is not a formal requirement.
- Study notes: capacity bucketing is intentionally monotonic and rounded up; deallocation does not destroy/overwrite payloads.

## `sources/llvm-project/llvm/unittests/Support/BLAKE3Test.cpp`
- Purpose: verifies LLVM’s BLAKE3 hashing wrapper against fixed test vectors, repeated-update behavior, truncated outputs, keyed hashing, and `HashBuilder` integration.
- Important symbols: helper `TestBLAKE3Sum`, `BLAKE3::update/final/hash`, `TruncatedBLAKE3<16>`, `HashBuilder<BLAKE3,...>`, `toHex`.
- Dependencies: `llvm/Support/BLAKE3.h`, `HashBuilder.h`, `StringExtras.h`, `gtest`.
- Integration role: regression coverage for cryptographic hashing utilities used in content hashing, caches, or identity generation.
- Risks: test vectors are deterministic and good for regression, but performance and streaming edge cases beyond repeated identical blocks are not exercised.
- Study notes: keyed-hash test proves distinct keys change output; `result()` and `final()` on `HashBuilder` are expected to agree.

## `sources/llvm-project/llvm/unittests/Support/BalancedPartitioningTest.cpp`
- Purpose: tests `BalancedPartitioning` assignment of `BPFunctionNode`s to buckets and the `moveGain` scoring helper.
- Important symbols: `BalancedPartitioningTest` fixture, `BalancedPartitioningConfig`, `BalancedPartitioning::run`, `BPFunctionNode`, `SignaturesT`, custom `PrintTo`.
- Dependencies: `llvm/Support/BalancedPartitioning.h`, LLVM testing helpers, `gmock`.
- Integration role: validates a partitioning utility that groups function nodes based on utility-node overlap and scoring.
- Risks: algorithmic quality is only lightly constrained here; the large random test checks only “every node got some bucket” and ID preservation, not optimality or stability.
- Study notes: `MoveGain` is the clearest localized semantic test, showing how signature fields contribute positive gain for moves.

## `sources/llvm-project/llvm/unittests/Support/Base64Test.cpp`
- Purpose: verifies Base64 encode/decode against RFC 4648 examples, non-printable payloads, full-byte-range round-trips, and error diagnostics.
- Important symbols: `encodeBase64`, `decodeBase64`, helpers `TestBase64` and `TestBase64Decode`, explicit invalid-input cases.
- Dependencies: `llvm/Support/Base64.h`, `StringRef`, LLVM error-testing helpers, `gtest`.
- Integration role: regression coverage for a utility commonly used in serialization, diagnostics, or transport encoding.
- Risks: decode error checks are string-literal exact, so wording changes in diagnostics will break tests.
- Study notes: full-byte-range round-trip is especially useful because it ensures decode is byte-safe, not just text-safe.

## `sources/llvm-project/llvm/unittests/Support/BinaryStreamTest.cpp`
- Purpose: extensive coverage of LLVM binary stream abstractions for contiguous and non-contiguous storage, endianness, readers/writers, arrays, strings, LEB128, appending streams, and item streams.
- Important symbols: `BrokenStream` simulates wraparound/non-contiguous storage; `BinaryStreamTest` fixture builds combinations of contiguous/broken input/output across three endiannesses; tests exercise `BinaryStreamRef`, `BinaryStreamReader`, `BinaryStreamWriter`, `FixedStreamArray`, `VarStreamArray`, `BinaryItemStream`.
- Dependencies: allocator, binary stream headers, LLVM error test helpers, `gtest`; uses endian-aware integral wrapper types from `llvm::support`.
- Integration role: this is foundational infrastructure coverage for binary/object/debug-info readers and writers that must handle both raw buffers and abstract streams.
- Risks: very stateful test fixture; broken-stream behavior depends on alignment-aware partitioning and temporary allocator-backed buffers, so changes to contiguous-chunk semantics can ripple widely.
- Study notes: `BrokenStream` is the key research artifact here because it defines the non-contiguous contract the rest of the API must tolerate.

## `sources/llvm-project/llvm/unittests/Support/BlockFrequencyTest.cpp`
- Purpose: tests `BlockFrequency` arithmetic with `BranchProbability`, especially truncation, saturation, subtraction floor-at-zero behavior, division, and saturating shifts.
- Important symbols: `BlockFrequency`, `BranchProbability`, `operator*=`, `operator/=`, `operator>>=`.
- Dependencies: `BlockFrequency.h`, `BranchProbability.h`, integer headers, `gtest`.
- Integration role: validates profile/frequency math used by optimization heuristics and CFG analyses.
- Risks: numeric edge behavior is the whole point; any implementation change in rounding or saturation policy will surface immediately.
- Study notes: several tests duplicate an operation after reinitializing `Freq`, effectively checking no hidden state/caching exists.

## `sources/llvm-project/llvm/unittests/Support/BranchProbabilityTest.cpp`
- Purpose: validates normalized fixed-denominator branch probability representation, comparisons, arithmetic, complements, scaling, inverse scaling, normalization, and brute-force numeric correctness.
- Important symbols: `BranchProbability` alias `BP`, custom `PrintTo`, `getZero/getOne/getUnknown`, `scale`, `scaleByInverse`, `normalizeProbabilities`.
- Dependencies: `BranchProbability.h`, `raw_ostream`, `gtest`.
- Integration role: provides the numerical contract for branch-likelihood math consumed by profile-guided and static heuristics.
- Risks: brute-force tables lock in exact arithmetic behavior and rounding; this is good for regressions but brittle against intended algorithm changes.
- Study notes: the `scaleBruteForce` table is the strongest evidence of careful overflow-avoidance logic in the underlying implementation.

## `sources/llvm-project/llvm/unittests/Support/CMakeLists.txt`
- Purpose: defines the `SupportTests` unit-test target, its source inventory, linked LLVM components/libraries, subdirectories, and per-file compiler-flag exceptions.
- Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `Support` and `TargetParser`; `add_llvm_unittest(SupportTests ...)`; dependency on `intrinsics_gen`; `target_link_libraries(SupportTests PRIVATE LLVMTestingSupport)`; conditional `-w` for `AlignOfTest.cpp`; MSVC-specific warning suppression for `ErrorTest.cpp`.
- Dependencies: CMake/LLVM test infrastructure; pthread linkage via `${LLVM_PTHREAD_LIB}` for `ManagedStatic.cpp`; optional `DynamicLibrary` subdir gated by `LLVM_INTEGRATED_CRT_ALLOC`.
- Integration role: authoritative build manifest for the Support unittest suite, including all files in this subset and special compiler/platform handling.
- Risks: file-specific warning suppression can hide newly introduced issues in those tests; platform conditionals mean some coverage only exists on certain toolchains/configurations.
- Study notes: useful for confirming these sources are built into one `SupportTests` target rather than standalone executables.

## `sources/llvm-project/llvm/unittests/Support/CRCTest.cpp`
- Purpose: verifies `llvm::crc32` against known vectors, all 256 table entries, empty input, and optionally very large inputs.
- Important symbols: `crc32`, `arrayRefFromStringRef`, loop reconstructing table values with Hacker’s Delight logic, `LargeCRC32` guarded by `(SIZE_MAX > UINT32_MAX) && defined(EXPENSIVE_CHECKS)`.
- Dependencies: `llvm/Support/CRC.h`, `StringExtras`, `gtest`, `stdlib.h`.
- Integration role: regression coverage for checksum utilities used in binary formats and cache/integrity workflows.
- Risks: large test allocates `UINT32_MAX + 42` bytes and is skipped if allocation fails; thus some high-size coverage is configuration-dependent.
- Study notes: the per-byte loop doubles as a white-box validation of the internal CRC lookup table semantics.

## `sources/llvm-project/llvm/unittests/Support/CSKYAttributeParserTest.cpp`
- Purpose: tests parsing of CSKY ELF attributes from synthetic little-endian attribute sections, including both integer-valued and string-valued tags.
- Important symbols: `CSKYAttributeSection` with `writeInt()` / `writeString()`, helpers `testAttributeInt`, `testAttributeString`, `testParseError`, `testTagString`.
- Dependencies: `CSKYAttributeParser`, `ARMBuildAttributes` for shared enum naming, `ELFAttributes`, `gtest`, `raw_string_ostream`.
- Integration role: regression coverage for CSKY object-file metadata decoding, similar in role to the ARM attribute parser tests.
- Risks: byte writers hardcode minimal section layout and only test little-endian parsing; negative testing is limited to unknown enum values.
- Study notes: unlike the ARM test file, this suite also covers string attribute extraction via `getAttributeString`.

## `sources/llvm-project/llvm/unittests/Support/CachePruningTest.cpp`
- Purpose: validates parsing of cache-pruning policy strings into structured retention/size settings and error diagnostics.
- Important symbols: `parseCachePruningPolicy`, fields `Interval`, `Expiration`, `MaxSizePercentageOfAvailableSpace`, `MaxSizeBytes`.
- Dependencies: `llvm/Support/CachePruning.h`, `Error.h`, `gtest`.
- Integration role: defines the accepted text configuration surface for cache eviction policy in LLVM support tooling.
- Risks: error tests are exact-string comparisons, so wording changes are ABI-like for this test; no actual pruning execution is tested here, only parsing.
- Study notes: empty string establishes defaults: 1200s interval, 7-day expiration, 75% size cap.

## `sources/llvm-project/llvm/unittests/Support/Caching.cpp`
- Purpose: tests local file-cache behavior for cache hits/misses, commit semantics, and enforcement that cached file streams must be committed before destruction.
- Important symbols: `localCache`, `FileCache`, `AddStreamFn`, `CachedFileStream`, local `ASSERT_NO_ERROR` macro, lambda `AddBuffer` capturing cached `MemoryBuffer`.
- Dependencies: `llvm/Support/Caching.h`, `Error.h`, `MemoryBuffer.h`, `Path.h`, LLVM error test helpers, `gtest`.
- Integration role: validates the Support-layer disk cache abstraction that can either return cached buffers or expose a stream for population.
- Risks: file-system based tests rely on temporary directory creation/removal; `NoCommit` uses `EXPECT_DEATH`, so behavior depends on assertions/fatal checks being enabled in the underlying code path.
- Study notes: `WriteAfterCommit` establishes that `commit()` nulls the stream handle, and `Normal` shows the two-phase protocol: first call populates, second call reads from cache.
