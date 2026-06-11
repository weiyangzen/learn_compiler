## `sources/llvm-project/llvm/include/llvm/Support/ARMBuildAttributes.h`
Defines ARM ELF `.ARM.attributes` tag IDs and legal encoded values from the ARM ABI, plus `getARMAttributeTags()` for tag-name lookup. Important symbols are `AttrType`, `CPUArch`, `CPUArchProfile`, and the large anonymous enum of per-tag values; these are consumed by assemblers, object writers/parsers, and diagnostics that must agree on ABI-stable numeric encodings. Main risk is accidental misuse of overlapping legacy/current tag values (`ABI_align*`, `MPextension_use_old`) or treating convenience values as interchangeable across tags.

## `sources/llvm-project/llvm/include/llvm/Support/ARMEHABI.h`
Collects ARM EHABI constants: exception index entry kinds, `EXIDX_CANTUNWIND`, unwind opcode bit patterns, and predefined personality routine indices. It has no behavior, but its numeric constants are integration glue for unwind table emitters/parsers and must exactly match ARM EHABI encodings. Study note: `UNWIND_OPCODE_REFUSE` and `UNWIND_OPCODE_POP_REG_MASK_R4` share `0x8000`; the actual meaning depends on full bit-pattern constraints.

## `sources/llvm-project/llvm/include/llvm/Support/ARMWinEH.h`
Models Windows-on-ARM/ARM64 unwind metadata layouts for `.pdata` and `.xdata`, with bitfield accessors on `RuntimeFunction`, `RuntimeFunctionARM64`, `EpilogueScope`, and `ExceptionDataRecord`. Dependencies are `ArrayRef`, little-endian integer wrappers, and `Compiler.h`; the integration role is binary inspection/emission for WinEH and tools like `llvm-readobj`. Risks are layout-sensitive asserts, architecture-specific field interpretations, and subtle helper semantics like folded stack adjust encoding and ARM-only fragment support.

## `sources/llvm-project/llvm/include/llvm/Support/AdvisoryLock.h`
Declares a weak mutual-exclusion abstraction for cross-thread/process coordination where validation may still be required after locking. Key API is `AdvisoryLock::tryLock`, `waitForUnlockFor`, `unsafeUnlock`, and `WaitForUnlockResult`; it depends on `llvm::Error` and `std::chrono`. Risk is semantic: this is intentionally not a strong lock, so callers must tolerate duplicate ownership and recheck work results.

## `sources/llvm-project/llvm/include/llvm/Support/AlignOf.h`
Provides `AlignedCharArrayUnion<T, Ts...>`, a compile-time buffer sized and aligned for the largest listed type. It depends only on `<algorithm>` and is a low-level utility for placement-new storage in ADTs and allocators. Study note: alignment is computed via `std::max({alignof(...)...})` as a GCC 7.5 workaround instead of `alignas(Ts...)`.

## `sources/llvm-project/llvm/include/llvm/Support/Alignment.h`
Defines LLVM’s typed alignment model: `Align` for guaranteed power-of-two nonzero alignments and `MaybeAlign` for optional alignments, plus helpers like `alignTo`, `alignAddr`, `commonAlignment`, and compact encode/decode routines. It depends on `MathExtras`, `optional`, and debug-only string helpers; this header is foundational for allocators, binary readers, and layout code that must preserve invariants. Main risks are silent misuse of raw integers, overflow assumptions around `alignAddr`, and the deliberately deleted relational operators involving `MaybeAlign`.

## `sources/llvm-project/llvm/include/llvm/Support/AllocToken.h`
Declares allocation-token modes and stateless token derivation APIs used by allocation instrumentation or optimization passes. Important symbols are `AllocTokenMode`, `DefaultAllocTokenMode`, `AllocTokenMetadata`, and `getAllocToken*` conversion helpers; dependencies are `SmallString`, `StringRef`, and `optional`. Integration role is stable ID generation, with risk around mode-dependent behavior: stateful modes intentionally return `nullopt` here and only work in dedicated passes.

## `sources/llvm-project/llvm/include/llvm/Support/Allocator.h`
Implements LLVM’s slab-based bump allocator family: `BumpPtrAllocatorImpl`, alias `BumpPtrAllocator`, and typed wrapper `SpecificBumpPtrAllocator<T>`. Dependencies include `SmallVector`, `AllocatorBase`, `Alignment`, `MathExtras`, and sanitizer hooks; it is core infrastructure for fast arena allocation across LLVM. Risks include lifetime semantics (no per-object free), custom-slab negative IDs in `identifyObject`, sanitizer red-zone interactions, and typed destruction logic that assumes objects densely pack slabs at `sizeof(T)` spacing.

## `sources/llvm-project/llvm/include/llvm/Support/AllocatorBase.h`
Defines the LLVM allocator concept via CRTP `AllocatorBase`, the default `MallocAllocator`, and `detail::AllocatorHolder` for value/reference allocator storage. It is the abstraction layer beneath `BumpPtrAllocator` and similar components, depending on `MemAlloc.h` and type traits. Study note: Clang-only static assertions catch derived allocators that forget to implement the core `Allocate/Deallocate` overloads.

## `sources/llvm-project/llvm/include/llvm/Support/AlwaysTrue.h`
Provides `getNonFoldableAlwaysTrue()`, a tiny utility that yields a runtime truthy value meant to resist constant folding even under LTO. It only depends on `<cstdlib>` and is used where code wants a predicate that is semantically always true but not provably so to the optimizer. Risk is portability/optimizer subtlety: the guarantee is heuristic, based on compiler ignorance about `getenv()`.

## `sources/llvm-project/llvm/include/llvm/Support/ArrayRecycler.h`
Implements recycling of fixed-capacity power-of-two arrays allocated from LLVM allocators, using per-capacity freelists. Important pieces are `ArrayRecycler<T, Align>`, its `Capacity` mini-type, and allocator-aware `clear/allocate/deallocate`; it depends on `Allocator.h`, `MathExtras`, and sanitizer hooks. Risks are strict size/alignment assumptions (`T` must fit freelist node), capacity bookkeeping by bucket index, and the expectation that clients call `clear()` before destruction.

## `sources/llvm-project/llvm/include/llvm/Support/Atomic.h`
Legacy declaration header for `llvm::sys::MemoryFence` and `CompareAndSwap`, with platform-specific `cas_flag`. It depends on `Compiler.h` and `DataTypes.h` and exists mainly for older code or platform shims. Study note: the banner explicitly says not to use this in new code; `std::atomic` is the intended replacement.

## `sources/llvm-project/llvm/include/llvm/Support/AtomicOrdering.h`
Defines LLVM’s atomic ordering enums for both C ABI interoperability (`AtomicOrderingCABI`) and LLVM IR semantics (`AtomicOrdering`), plus lattice helpers and conversions. Integration role is central to IR parsing/printing, memory-model reasoning, and ABI interaction; deleted relational operators prevent naïve total-order comparisons on enums. Risk points are the reserved hole at numeric value `3` in `AtomicOrdering` and the custom lattice behavior in `isStrongerThan`/`getMergedAtomicOrdering`.

## `sources/llvm-project/llvm/include/llvm/Support/AutoConvert.h`
Wraps z/OS ASCII/EBCDIC auto-conversion and file-tagging facilities, exposing C hooks and C++ helpers guarded by `__MVS__`. Dependencies include `_Ccsid.h`, `Twine`, `Error`, and system errors; the integration role is platform-specific I/O correctness for text/binary tagging on z/OS. Risks are heavily conditional semantics: on non-z/OS builds most helpers become no-op success/falsy stubs, so callers must not assume conversion actually occurred.

## `sources/llvm-project/llvm/include/llvm/Support/Automaton.h`
Provides a runtime driver for TableGen-generated DFAs, with optional NFA-path transcription through `internal::NfaTranscriber`. Important symbols are `Automaton<ActionT>`, `NfaStatePair`, `NfaPath`, and the transcription machinery built on `SpecificBumpPtrAllocator`; dependencies include `ArrayRef`, `DenseMap`, `SmallVector`, and `std::map/shared_ptr`. Risks are performance and semantics: the DFA transition table is eagerly cached in a `std::map`, transcription is explicitly much heavier than acceptance-only mode, and copied automata intentionally duplicate transcriber state for thread safety.

## `sources/llvm-project/llvm/include/llvm/Support/BCD.h`
Implements inline packed-BCD decoding into signed/unsigned integer results, with an overload that decodes from a POD value by reinterpret-casting its bytes. It is binary-format utility code with hard limits: up to 9 bytes because results are returned as `int64_t`. Risks are endianness/representation assumptions in the templated overload and limited validation of digit nibbles or sign nibbles beyond the documented cases.

## `sources/llvm-project/llvm/include/llvm/Support/BLAKE3.h`
Thin C++ wrapper over the `llvm-c/blake3.h` C API, exposing incremental hashing, keyed init, and typed fixed-size outputs via `BLAKE3Result<N>`. Dependencies are `ArrayRef`, `StringRef`, and the C hasher struct; integration role is straightforward hashing inside LLVM utilities and containers that want a C++ façade. Study note: `final()` is non-destructive, and `TruncatedBLAKE3<N>` exists mainly to make fixed output sizes ergonomic for generic hashing code.

## `sources/llvm-project/llvm/include/llvm/Support/BalancedPartitioning.h`
Declares a recursive graph partitioning algorithm for ordering `BPFunctionNode`s based on shared utility nodes, with configurable recursion depth, iteration count, and thread-pool splitting. Important pieces are `BPFunctionNode`, `BalancedPartitioningConfig`, `BalancedPartitioning`, and nested `BPThreadPool`; dependencies include `raw_ostream`, atomics, condition variables, RNG, and a `ThreadPoolInterface`. Risks center on heuristic behavior and concurrency: quality depends on config tuning/randomness, and the thread-pool wrapper exists because recursive spawning must coexist with blocking waits.

## `sources/llvm-project/llvm/include/llvm/Support/Base64.h`
Contains a generic inline encoder template and declares `decodeBase64`. It depends on `Compiler.h`, `Error`, and standard string/vector types, serving generic text/binary conversion for tooling and diagnostics. Risk is asymmetric implementation visibility: encoding is header-only, but decoding behavior and validation live elsewhere.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryByteStream.h`
Implements concrete `BinaryStream`/`WritableBinaryStream` types backed by contiguous buffers, memory buffers, growable vectors, and file output buffers. Important symbols are `BinaryByteStream`, `MemoryBufferByteStream`, `MutableBinaryByteStream`, `AppendingBinaryByteStream`, and `FileBufferByteStream`; they depend on `BinaryStream*`, `FileOutputBuffer`, `MemoryBuffer`, and endian support. Main risk is correctness around offset validation and ownership: these classes deliberately split non-owning and owning variants, and `AppendingBinaryByteStream::readBytes` appears to validate using `Buffer.size()` before `Buffer` is populated, which merits inspection in the `.cpp` or tests.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryItemStream.h`
Adapts an external sequence of variable-length serialized items into the `BinaryStream` interface through a traits class. Key pieces are `BinaryItemTraits<T>` and `BinaryItemStream<T, Traits>`; it computes cumulative end offsets to map stream offsets to item indices. Risks are trait correctness and semantics: `readBytes` only returns a prefix of a single item, so consumers cannot transparently span item boundaries.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryStream.h`
Defines the abstract binary stream interfaces and flags: `BinaryStream`, `WritableBinaryStream`, `BinaryStreamFlags`, and shared offset validation helpers. This is the base contract for LLVM’s binary readers/writers and PDB/object tooling, depending on `ArrayRef`, `BitmaskEnum`, errors, and endianness. Study note: the design explicitly discourages copy-on-read and treats appendability as a stream capability flag.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryStreamArray.h`
Provides lazy array views over `BinaryStreamRef`: `VarStreamArray` for variable-length records using extractor specializations, and `FixedStreamArray` for fixed-size trivially readable elements. Dependencies include `BinaryStreamRef`, `Alignment`, iterator utilities, and `Error`; integration role is zero-copy-ish parsing of large binary datasets. Risks include extractor-defined validity, offset skew handling for variable streams, and alignment assumptions when reinterpreting fixed records directly from byte storage.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryStreamError.h`
Declares `stream_error_code` and the `BinaryStreamError` `ErrorInfo` subclass used throughout binary stream utilities. It depends on `Error`, `Compiler.h`, and `StringRef`, providing structured parse/I/O failures such as `stream_too_short` and `invalid_offset`. Integration role is uniform error plumbing across readers, writers, and stream refs.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryStreamReader.h`
Defines the high-level read cursor over `BinaryStreamRef`, with helpers for integers, enums, LEB128, strings, stream slices, raw objects, and `VarStreamArray`/`FixedStreamArray` extraction. Dependencies include stream-array/ref headers, endian helpers, UTF conversion, and alignment checks; this is a core parsing façade for many binary formats. Risks are unchecked reinterpret-cast semantics for `readObject/readArray`, caller responsibility for POD safety, and offset statefulness that can make error recovery tricky.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryStreamRef.h`
Implements copyable read/write views over streams with offset/length windows, via `BinaryStreamRefBase`, `BinaryStreamRef`, `WritableBinaryStreamRef`, and `BinarySubstreamRef`. It depends on `BinaryStream`, `BinaryStreamError`, shared ownership, and `optional`; its integration role is to pass polymorphic stream slices by value instead of by virtual base pointer. Risks are append-stream length tracking semantics, subtle borrowed-vs-shared ownership modes, and the distinction between view length and underlying stream length.

## `sources/llvm-project/llvm/include/llvm/Support/BinaryStreamWriter.h`
Defines the write cursor counterpart to `BinaryStreamReader`, with helpers for bytes, integers, enums, LEB128, strings, raw objects, arrays, and stream-to-stream copying. Dependencies include `WritableBinaryStreamRef`, stream-array helpers, endian support, and `BinaryStreamError`; it is the central serialization façade for LLVM binary emitters. Study note: like the reader, it assumes memcpy-safe object representations and uses offset advancement as its core state model.

## `sources/llvm-project/llvm/include/llvm/Support/BlockFrequency.h`
Wraps 64-bit block execution frequencies with saturating arithmetic and multiplication/division by `BranchProbability`. Important symbols are `BlockFrequency`, `max()`, arithmetic operators, `mul(uint64_t)`, and printing helpers; it depends on `BranchProbability` and debug streams. Risk is semantic, not structural: `operator>>=` asserts nonzero despite default construction yielding zero, so callers must respect the “frequency can never be 0 by design” convention when shifting.

## `sources/llvm-project/llvm/include/llvm/Support/BranchProbability.h`
Implements a fixed-denominator branch probability type with unknown-state support, arithmetic, scaling, normalization, and formatted printing. Dependencies are minimal plus `raw_ostream`; it is shared between IR and machine-level profiling/heuristics, so numeric behavior is ABI-like within LLVM. Risks include special `UnknownN == UINT32_MAX` handling, saturation in arithmetic, and normalization logic that mutates inputs and treats unknown probabilities specially.

## `sources/llvm-project/llvm/include/llvm/Support/BuryPointer.h`
Declares `BuryPointer` helpers to intentionally leak objects while suppressing leak-detector false positives by storing globally visible references. It depends only on `Compiler.h` and `<memory>` and is aimed at short-lived tools that prefer exit-time OS cleanup. Risk is obvious operational debt: this is sanctioned leaking and should not bleed into long-lived processes.

## `sources/llvm-project/llvm/include/llvm/Support/CBindingWrapping.h`
Provides macros that generate `wrap`/`unwrap` helpers for LLVM’s C API handles. Important macros are `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`, `DEFINE_ISA_CONVERSION_FUNCTIONS`, and `DEFINE_STDCXX_CONVERSION_FUNCTIONS`; dependencies are `llvm-c/Types.h` and `Casting.h`. Risks are the usual reinterpret-cast hazards and assertion-only validation in the “stdcxx” variant.

## `sources/llvm-project/llvm/include/llvm/Support/CFGDiff.h`
Defines `GraphDiff<NodePtr, InverseGraph>` to represent a CFG snapshot as legalized insert/delete edge deltas layered over an existing graph. Dependencies are graph traits, iterators, `CFGUpdate`, and dense containers; integration role is incremental CFG analyses such as dominator-tree updates that need “what-if” children/predecessors. Risks are graph-not-multigraph semantics, reverse-application complexity, and child ordering that mixes underlying graph traversal with legalized update order.

## `sources/llvm-project/llvm/include/llvm/Support/CFGUpdate.h`
Defines edge update records (`cfg::Update`) and `LegalizeUpdates`, which canonicalizes a batch of insert/delete operations by canceling opposing updates and enforcing deterministic order. Dependencies include `ArrayRef`, `DenseMap`, `PointerIntPair`, debug streams, and sorting. Main risk is assumption-heavy legalization: repeated inserts or deletes on the same edge are asserted as unbalanced rather than tolerated.

## `sources/llvm-project/llvm/include/llvm/Support/CMakeLists.txt`
CMake logic for generating `VCSRevision.h` from version-control metadata via `GenerateVersionFromVCS.cmake`, optionally forcing regeneration with a fake output when sources are not writable. Integration role is build-time provenance stamping through target `llvm_vcsrevision_h`. Risk/study note: behavior depends on `LLVM_APPEND_VC_REV`, detected VCS files, and force variables; the fake header exists purely to keep regeneration working in read-only source trees.

## `sources/llvm-project/llvm/include/llvm/Support/COM.h`
Declares a small RAII wrapper, `sys::InitializeCOMRAII`, for COM initialization and teardown with selectable threading mode and an optional speed-over-memory flag. It is Windows-host support glue, depending only on `Compiler.h` here. The behavior is hidden in the implementation, so consumers must treat construction/destruction as effectful OS calls.

## `sources/llvm-project/llvm/include/llvm/Support/CRC.h`
Declares CRC-32 helpers and a stateful `JamCRC` class with documented Rocksoft parameters. Dependencies are `Compiler.h`, `DataTypes.h`, and `ArrayRef`; integration role is checksum computation in object/file tooling. Study note: `JamCRC` differs from standard CRC-32 only by `XorOut = 0`, and it permits custom initial state for consumers that need it.

## `sources/llvm-project/llvm/include/llvm/Support/CSKYAttributeParser.h`
Declares `CSKYAttributeParser`, a compact ELF attribute parser specialized for CSKY attributes. Important symbols are the `DisplayHandler` dispatch table, per-attribute formatting helpers like `dspVersion`/`fpuABI`, and the overridden `handler`; dependencies are `CSKYAttributes.h` and `ELFAttrParserCompact.h`. Integration role is object-file inspection/pretty-printing for CSKY ELF metadata.

## `sources/llvm-project/llvm/include/llvm/Support/CSKYAttributes.h`
Defines CSKY ELF attribute tag numbers and enumerated value spaces for ISA flags, extensions, DSP/VDSP/FPU versions, ABI modes, and hard-FP capabilities, plus `getCSKYAttributeTags()`. It parallels the ARM attribute header as ABI-stable numeric metadata consumed by parsers and emitters. Risks are bitmask interpretation correctness and keeping parser display logic synchronized with these numeric definitions.

## `sources/llvm-project/llvm/include/llvm/Support/CachePruning.h`
Declares cache-pruning policy data and APIs for parsing policy strings and pruning cache directories. Important pieces are `CachePruningPolicy`, `parseCachePruningPolicy`, and `pruneCache`; dependencies include `MemoryBuffer`, `Expected`, and chrono/optional. Risks are policy interaction subtleties and safety constraints: pruning deliberately ignores files not matching `llvmcache-*` to avoid catastrophic deletion of the wrong directory.

## `sources/llvm-project/llvm/include/llvm/Support/Caching.h`
Defines the local file-cache abstraction around streamed file production/consumption: `CachedFileStream`, `AddStreamFn`, `FileCacheFunction`, `FileCache`, `AddBufferFn`, and `localCache`. Dependencies are `Error`, `MemoryBuffer`, and LLVM raw streams; integration role is ThinLTO and other pipelines that want atomic on-disk caching with callback-based production. Risks include commit discipline (`CachedFileStream` destructor fatals if not committed) and thread-safety expectations on callbacks.

## `sources/llvm-project/llvm/include/llvm/Support/Capacity.h`
Very small utility header that computes container memory usage as `capacity() * sizeof(value_type)`. It serves as a generic fallback for ADT memory accounting with no LLVM-specific dependencies. Risk is that it measures reserved element storage only, not container object overhead or specialized internal layouts.

## `sources/llvm-project/llvm/include/llvm/Support/Casting.h`
LLVM’s core checked-casting framework: `isa`, `cast`, `dyn_cast`, `_if_present` variants, `CastInfo`, `CastIsPossible`, smart-pointer/optional support, and function-object wrappers like `CastTo`/`IsaPred`. Dependencies are `Compiler.h`, LLVM type traits, `optional`, and `<memory>`; it is pervasive infrastructure for LLVM’s RTTI-without-RTTI style. Main risks are template complexity and semantic sharp edges: custom `CastInfo` specializations must implement a coherent set of `isPossible/doCast/castFailed/doCastIfPossible`, and “presence” handling intentionally differs between `dyn_cast` and `dyn_cast_if_present`.
