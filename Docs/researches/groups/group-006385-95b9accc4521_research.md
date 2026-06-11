## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_windows_gnu.S`
- Purpose: hand-written SSE4.1 Windows x86-64 implementation of BLAKE3 hot paths: `blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, and `blake3_compress_xof_sse41`.
- Important symbols/config: exports both plain and underscore-prefixed entry points for Windows toolchain compatibility; includes `llvm_blake3_prefix.h`, so symbol names are macro-renamed into LLVM-private names at preprocess time. Uses `.intel_syntax`, `.rdata` constants (`BLAKE3_IV*`, `ROT8`, `ROT16`, `ADD0/ADD1`, `CMP_MSB_MASK`).
- Dependencies: assumes Windows x64 ABI, including register argument layout and callee-saved `xmm6`-`xmm15`; depends on SSE4.1 instructions such as `pinsrd`, `pblendw`, `pshufb`.
- Integration role: this is the GNU-assembler variant of LLVM’s vendored BLAKE3 backend used when building `LLVMSupportBlake3` for MinGW/GNU-style Windows assemblers.
- Risks: very ABI-sensitive stack slot usage (`[rbp+...]` for extra args), large manually unrolled round code is hard to audit, and any symbol-prefix mismatch would break linkage silently. Tail handling has separate 4-way / 2-way / 1-way paths that are easy to regress.
- Study notes: `hash_many` processes 4 inputs in parallel, then falls back to 2 or 1 lanes; counter advancement is vectorized via `ADD0/ADD1` and `CMP_MSB_MASK`; `compress_xof` writes 64 output bytes by XORing final state with input chaining value.

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_windows_msvc.asm`
- Purpose: MASM/MSVC-assembler equivalent of the same SSE4.1 BLAKE3 routines for Windows.
- Important symbols/config: publicly exports already-prefixed LLVM names such as `llvm_blake3_hash_many_sse41` and `_llvm_blake3_hash_many_sse41`; `_TEXT` and `_RDATA` segments hold code and constants. Label names are more descriptive (`outerloop4`, `final3blocks`, `roundloop1/2`).
- Dependencies: same algorithmic constants and SSE4.1 feature set as the GNU file; same Windows x64 calling convention and callee-saved XMM preservation.
- Integration role: selected for MSVC/MASM builds where GAS syntax is unavailable; functionally mirrors the GNU assembly so LLVM gets the same optimized backend across Windows toolchains.
- Risks: source duplication with the GNU file means bug fixes must be kept in sync manually. `_RDATA` declares `CMP_MSB_MASK` as `dd 8 dup(80000000H)`, larger than the 16-byte mask actually consumed, so layout changes here need care.
- Study notes: compare against the GNU file to understand intent; this file is easier to navigate because of named labels, but the core round schedule and transpose logic are the same.

## `sources/llvm-project/llvm/lib/Support/BLAKE3/llvm_blake3_prefix.h`
- Purpose: macro-prefixes all vendored BLAKE3 public types, constants, and SIMD entry points into the `llvm_` / `_llvm_` namespace.
- Important symbols/config: renames structs (`blake3_hasher`), constants (`BLAKE3_OUT_LEN`), portable functions, and architecture-specific symbols for SSE2, SSE4.1, AVX2, AVX512, and NEON.
- Dependencies: used by BLAKE3 C/C++ and preprocessed assembly sources before compilation.
- Integration role: prevents symbol collisions if another BLAKE3 copy is linked into the same process.
- Risks: this is pure macro rewriting, so any upstream-added symbol not listed here will remain unprefixed. Assembly entry points need both prefixed and underscore-prefixed aliases kept consistent.
- Study notes: the file is a namespace shim, not algorithmic logic.

## `sources/llvm-project/llvm/lib/Support/BalancedPartitioning.cpp`
- Purpose: implements recursive balanced graph partitioning over `BPFunctionNode` objects.
- Important symbols/config: `BalancedPartitioning::run`, `bisect`, `split`, `runIterations`, `runIteration`, `moveFunctionNode`, `moveGain`, `logCost`, `log2Cached`; internal `BPThreadPool` wraps `ThreadPool` plus active-thread tracking and a condition variable.
- Dependencies: `LLVM_ENABLE_THREADS` gates threaded execution; uses `DenseMap`, `stable_sort`, `partition`, `zip`, `format`, `formatv`, `ThreadPool`, and `std::mt19937`.
- Integration role: partitions function nodes into recursively assigned buckets, preserving original order only at leaf buckets.
- Risks: `runIterations` mutates `UtilityNodes` in-place by filtering and renumbering, so callers must treat the input graph as consumable. Threading depends on careful active-thread accounting; if task spawning logic changes, `wait()` semantics can deadlock.
- Study notes: initial split is deterministic by input order, refinement is deterministic per subtree because RNG is seeded from `RootBucket`. Gain caching lives in per-signature state and is invalidated only for moved utility nodes.

## `sources/llvm-project/llvm/lib/Support/Base64.cpp`
- Purpose: decodes Base64 text into raw bytes.
- Important symbols/config: `decodeBase64Byte` uses a fixed 7-bit ASCII decode table; `decodeBase64` validates length, validates placement of `=`, decodes 4 input chars into 3 output bytes, then trims padding bytes.
- Dependencies: `llvm::Error`, `StringRef`, `createStringError`.
- Integration role: low-level support utility for consumers needing Base64 decoding without external deps.
- Risks: strictly rejects non-multiple-of-4 inputs and any whitespace; this is RFC-style strict decoding, not forgiving decoder behavior. `=` is mapped through the decode table as `0`, so correctness depends on the explicit padding validation around it.
- Study notes: the implementation is table-driven and branch-light; invalid-byte reports include byte value and index.

## `sources/llvm-project/llvm/lib/Support/BinaryStreamError.cpp`
- Purpose: defines `BinaryStreamError`, LLVM’s typed error for stream/buffer read/write failures.
- Important symbols/config: constructors from `stream_error_code` and/or context string; `log`, `getErrorMessage`, `convertToErrorCode`; static RTTI-style `ID`.
- Dependencies: `ErrorInfo`-style LLVM error infrastructure and `raw_ostream`.
- Integration role: shared error type used by binary stream readers/writers/ref wrappers.
- Risks: `convertToErrorCode()` always returns `inconvertibleErrorCode()`, so callers must propagate or stringify the rich error rather than expect a stable `std::error_code`.
- Study notes: messages are eagerly formatted in constructors, including optional appended context.

## `sources/llvm-project/llvm/lib/Support/BinaryStreamReader.cpp`
- Purpose: sequential cursor-based reader over `BinaryStreamRef` / `BinaryStream`.
- Important symbols/config: constructors from ref, stream, byte array, or string; cursor-advancing methods `readBytes`, `readLongestContiguousChunk`, `readULEB128`, `readSLEB128`, `readCString`, `readWideString`, `readFixedString`, `readStreamRef`, `readSubstream`, `skip`, `padToAlignment`, `peek`, `split`.
- Dependencies: `BinaryStreamRef`, `BinaryStreamError`, `LEB128` helpers.
- Integration role: convenience layer on top of random-access streams for parsers that consume bytes in order.
- Risks: `peek()` asserts on failure and is not error-returning; `readCString` and `readWideString` can walk chunk-by-chunk until terminator, so malformed unterminated input surfaces as read errors only when the stream ends.
- Study notes: `readCString` scans using `readLongestContiguousChunk`, then rewinds to extract the exact slice; `split` creates two independent readers from the current offset.

## `sources/llvm-project/llvm/lib/Support/BinaryStreamRef.cpp`
- Purpose: implements immutable and writable windowed views over binary streams, plus adapters for `ArrayRef` and `MutableArrayRef`.
- Important symbols/config: internal `ArrayRefImpl` and `MutableArrayRefImpl`; `BinaryStreamRef::readBytes`, `readLongestContiguousChunk`; `WritableBinaryStreamRef::writeBytes`, `commit`, and conversion to `BinaryStreamRef`.
- Dependencies: `BinaryByteStream` / `MutableBinaryByteStream`, shared ownership of the backing stream implementation.
- Integration role: bridges raw memory buffers and generic stream APIs while supporting sliced subviews.
- Risks: `readLongestContiguousChunk` requires at least one readable byte and then truncates to the subview length, so end-of-view semantics matter. Lifetime safety relies on the shared backing impl; borrowed stream wrappers must outlive references when not heap-owned.
- Study notes: subviews are implemented via `ViewOffset` and optional `Length`, not by copying data.

## `sources/llvm-project/llvm/lib/Support/BinaryStreamWriter.cpp`
- Purpose: sequential writer complement to `BinaryStreamReader`.
- Important symbols/config: constructors from writable ref/stream/mutable bytes; `writeBytes`, `writeULEB128`, `writeSLEB128`, `writeCString`, `writeFixedString`, `writeStreamRef`, `split`, `padToAlignment`.
- Dependencies: `WritableBinaryStreamRef`, `BinaryStreamReader`, `LEB128`, `arrayRefFromStringRef`.
- Integration role: serializes objects and substreams into arbitrary writable stream backends.
- Risks: `writeStreamRef` copies by contiguous chunks, so partial writes leave the destination advanced; callers must handle errors transactionally if needed. `padToAlignment` writes zeros in fixed 64-byte chunks and depends on `writeArray`.
- Study notes: `writeStreamRef` explicitly avoids assuming the source is one contiguous buffer.

## `sources/llvm-project/llvm/lib/Support/BlockFrequency.cpp`
- Purpose: implements arithmetic and printing helpers for `BlockFrequency`.
- Important symbols/config: multiply/divide by `BranchProbability`, fallible `mul(uint64_t)`, stream insertion operator, `printRelativeBlockFreq`.
- Dependencies: `BranchProbability`, `SaturatingMultiply`, `ScaledNumber`, `raw_ostream`.
- Integration role: supports block frequency analysis and diagnostics in higher-level optimizer/codegen passes.
- Risks: `mul()` returns `std::optional` and reports overflow by empty optional, while `operator*=` / `/=` use `BranchProbability` scaling semantics directly; callers need to choose the right API.
- Study notes: relative printing handles zero-frequency and zero-entry-frequency as special diagnostic cases.

## `sources/llvm-project/llvm/lib/Support/BranchProbability.cpp`
- Purpose: implements normalized branch probability storage, formatting, scaling, and exponentiation.
- Important symbols/config: printable `N/D` representation with percent, constructors from integer and `double`, `getBranchProbability` overloads, internal templated `scale<ConstD>`, `scale`, `scaleByInverse`, `pow`.
- Dependencies: `format`, debug support, `<cmath>` for rounding.
- Integration role: central probability primitive used by CFG analyses and frequency computations.
- Risks: `scale()` saturates overflow to `UINT64_MAX`; probabilities are stored against fixed denominator `D`, so construction may round. `pow()` is linear in exponent.
- Study notes: the custom scaling routine avoids 128-bit arithmetic by splitting the 64-bit multiplicand into 32-bit pieces.

## `sources/llvm-project/llvm/lib/Support/BuryPointer.cpp`
- Purpose: intentionally leaks a small bounded number of pointers to suppress destructor/leak-detector issues for shutdown-only objects.
- Important symbols/config: `BuryPointer`, fixed `kGraveYardMaxSize = 16`, static `GraveYard` and atomic `GraveYardSize`.
- Dependencies: `LLVM_ATTRIBUTE_USED`, `std::atomic`.
- Integration role: utility for “burying” pointers that should survive until process exit.
- Risks: after 16 calls, new pointers are not retained, intentionally allowing leak detectors to report unexpected repeated use. No memory ordering beyond atomic increment is needed because exact ordering is irrelevant.
- Study notes: this is a deliberate leak-control mechanism, not a general ownership tool.

## `sources/llvm-project/llvm/lib/Support/CMakeLists.txt`
- Purpose: build script for `LLVMSupport` and related support subcomponents, including BLAKE3 and LSP.
- Important symbols/config: enforces no global constructors when possible; configures zlib/zstd imports, platform system libs, delay-load flags for Windows, optional integrated CRT allocator, AIX define handling, and `add_llvm_component_library(LLVMSupport ...)` with the full source list and `$<TARGET_OBJECTS:LLVMSupportBlake3>`.
- Dependencies: CMake feature tests, platform variables, imported compression/Z3 targets, `add_subdirectory(BLAKE3)` and `add_subdirectory(LSP)`.
- Integration role: central link/config surface for LLVM’s support library.
- Risks: it mutates global `CMAKE_CXX_FLAGS` during the global-constructor probe, and allocator integration contains strict path/runtime assumptions with `FATAL_ERROR` exits. Windows-specific delay-load handling has special cases for Swift and IntelLLVM.
- Study notes: this file is where the BLAKE3 assembly object target is pulled into `LLVMSupport`, so ABI/toolchain issues there surface here first.

## `sources/llvm-project/llvm/lib/Support/COM.cpp`
- Purpose: platform dispatch unit for COM support helpers.
- Important symbols/config: includes `llvm/Support/COM.h`, then selects `Unix/COM.inc` or `Windows/COM.inc` via `LLVM_ON_UNIX` / `_WIN32`.
- Dependencies: platform config macros and the corresponding `.inc` implementation file.
- Integration role: keeps the public COM utility interface stable while deferring implementation to per-platform include fragments.
- Risks: behavior is entirely hidden in the included `.inc`; unsupported platforms would get no implementation from this TU.
- Study notes: this file is just a compile-time selector.

## `sources/llvm-project/llvm/lib/Support/CRC.cpp`
- Purpose: provides CRC-32 and JamCRC computation.
- Important symbols/config: when `LLVM_ENABLE_ZLIB` is off, uses a built-in 256-entry CRC table and Sarwate table-lookup algorithm; when on, delegates to `zlib`’s `crc32` in `UINT32_MAX`-sized slices. `JamCRC::update` flips init/xorout around `crc32`.
- Dependencies: `ArrayRef`, config macros, optional zlib.
- Integration role: checksum primitive used across support and tooling code without forcing zlib.
- Risks: zlib path depends on runtime zlib semantics and slices for >4 GiB inputs; fallback and zlib implementations must stay behaviorally identical.
- Study notes: JamCRC reuse is implemented by inverting standard CRC-32’s init/final XOR steps rather than duplicating the core loop.

## `sources/llvm-project/llvm/lib/Support/CSKYAttributeParser.cpp`
- Purpose: parses and pretty-prints CSKY ELF attributes.
- Important symbols/config: static `displayRoutines[]` maps attribute tags to parser/display member functions; `handler` dispatches by tag; specialized handlers decode DSP/VDSP/FPU enums and `fpuHardFP` bitmasks.
- Dependencies: `CSKYAttrs` tag constants, `ELFCompactAttrParser` helpers like `stringAttribute`, `integerAttribute`, `parseStringAttribute`, plus `de.getULEB128(cursor)`.
- Integration role: target-specific extension of the generic ELF compact attribute parser.
- Risks: unknown `fpuHardFP` value `0` prints an empty description and returns an error; handler dispatch is linear over the table. Parsing depends on the current extractor cursor state.
- Study notes: `fpuHardFP` describes independent Half/Single/Double support bits using `ListSeparator`.

## `sources/llvm-project/llvm/lib/Support/CSKYAttributes.cpp`
- Purpose: defines the static mapping from CSKY attribute numeric tags to printable tag names.
- Important symbols/config: `tagData[]`, `constexpr TagNameMap CSKYAttributeTags`, and `getCSKYAttributeTags()`.
- Dependencies: `CSKYAttributes.h` types and `llvm::CSKYAttrs` enum constants.
- Integration role: lookup table shared by parsers/printers for CSKY ELF attributes.
- Risks: `CSKY_CPU_NAME` appears twice in `tagData`, which looks redundant and could be accidental if uniqueness is expected by downstream code.
- Study notes: otherwise this file is pure metadata.

## `sources/llvm-project/llvm/lib/Support/CachePruning.cpp`
- Purpose: parses cache-pruning policies and prunes cache directories by age, size, and file count using LRU-ish last-access ordering.
- Important symbols/config: `parseDuration`, `parseCachePruningPolicy`, `pruneCache`; policy keys are `prune_interval`, `prune_after`, `cache_size`, `cache_size_bytes`, `cache_size_files`. Uses `llvmcache.timestamp` to rate-limit pruning.
- Dependencies: filesystem/path APIs, `WithColor` warnings, `MemoryBuffer` list from current link job, debug logging.
- Integration role: backing implementation for ThinLTO/local cache maintenance.
- Risks: pruning only considers filenames starting with `llvmcache-` or `Thin-`, so wrong naming skips cleanup. Timestamp writes ignore errors, atime-based expiration can be unreliable on some mounts, and file removals ignore remove failures.
- Study notes: pruning happens in phases: validate directory, rate-limit via timestamp, delete expired files immediately, then optionally prune by file count and/or total size based on oldest access time first.

## `sources/llvm-project/llvm/lib/Support/Caching.cpp`
- Purpose: implements `localCache`, a file-backed cache wrapper that handles lookup, miss creation, and final commit.
- Important symbols/config: returns `Expected<FileCache>` whose callable first probes `llvmcache-<Key>`, then on miss returns an `AddStreamFn` creating a temp file named `<TempFilePrefix>-%%%%%%.tmp.o`. Internal `CacheStream` overrides `commit()`.
- Dependencies: filesystem, temp files, `MemoryBuffer`, `raw_fd_ostream`, `CachedFileStream`, and caller-provided `AddBuffer`.
- Integration role: convenience layer used by codegen/link flows that want persistent object caching without hand-rolling filesystem logic.
- Risks: Windows rename may fail with `permission_denied`; code handles that by copying the just-written buffer instead of using the destination file. Partial failures after data generation still leave temp-file lifecycle complexity. No pruning is done here; that is a separate concern.
- Study notes: cache hits open with `OF_UpdateAtime`, which feeds the pruning heuristics in `CachePruning.cpp`.

## `sources/llvm-project/llvm/lib/Support/Chrono.cpp`
- Purpose: formatting utilities for LLVM time-point abstractions.
- Important symbols/config: defines unit suffix strings for ratios; `operator<<(TimePoint<>)`; internal `getStructTM` / `getStructTMUtc`; generic `format` helper adds `%L`, `%f`, `%N` extensions; `format_provider` specializations for `UtcTime<seconds>` and `TimePoint<>`.
- Dependencies: platform time conversion APIs (`localtime_r`, `localtime_s`, `gmtime_r`, `gmtime_s`), `raw_ostream`, `format`.
- Integration role: standardizes time formatting for diagnostics and user-facing output.
- Risks: formatting falls back to `"BAD-DATE-FORMAT"` if `strftime` returns 0; unsupported custom format verbs are passed through to libc `strftime`, whose behavior can vary.
- Study notes: default style is `%Y-%m-%d %H:%M:%S.%N`; local time and UTC are handled separately.

## `sources/llvm-project/llvm/lib/Support/CodeGenCoverage.cpp`
- Purpose: tracks covered codegen rule IDs, parses serialized coverage blobs, and emits per-process coverage files.
- Important symbols/config: `setCovered`, `isCovered`, `covered`, `parse`, `emit`, `reset`; file format is repeated blocks of `backend-name\0`, `uint64_t rule IDs`, terminated by `~0ull`.
- Dependencies: endian helpers, filesystem, memory buffers, `SmartMutex`, `Process::getProcessId`, `ToolOutputFile`.
- Integration role: lets LLVM backends record which codegen rules fired and merge/report them offline.
- Risks: serialized rule IDs use native endianness and have minimal framing, so the format is host-specific and brittle if consumed cross-platform. `emit()` only serializes when prefix and coverage data are non-empty.
- Study notes: intra-process writes are mutex-protected; inter-process collisions are avoided by suffixing the output filename with the PID.
