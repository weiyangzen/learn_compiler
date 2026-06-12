# Chunk Research: chunk_0a17559efdac_0002

Source path: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 5936-12499

## Scope

This chunk spans the tail of the inlined `zstd.h` static/experimental API declarations and the beginning-to-middle of the inlined `xxhash.h` public API plus implementation. It starts inside the documentation block for `ZSTD_compressSequencesAndLiterals()`, includes the rest of `ZSTD_H_ZSTD_STATIC_LINKING_ONLY`, then switches through `FSE_STATIC_LINKING_ONLY`, skipped `fse.h`/`huf.h` markers, and begins the `xxhash.h` inline implementation. The range ends inside the XXH3 SSE2 vector accumulate helper, so the XXH3 implementation is not complete in this chunk.

Most zstd content here is declarations, typedefs, comments, and experimental parameter aliases. The executable code in this range belongs primarily to xxHash: memory helpers, endian/load helpers, XXH32/XXH64 one-shot and streaming implementations, canonical conversions, and the first part of XXH3 short/mid/long-input support and SIMD helper selection.

## APIs And Data Defined

- Zstd static APIs declared here include `ZSTD_compressSequencesAndLiterals()`, skippable-frame helpers, memory-size estimators, static context/dictionary initializers, custom-memory creation APIs, thread-pool APIs, CDict/DDict advanced constructors, advanced compression/decompression setters, deprecated streaming APIs, buffer-less streaming APIs, raw block APIs, and block-level sequence producer registration.
- Zstd experimental compression parameter macros map public names to `ZSTD_c_experimentalParam*`, including rsyncable mode, format selection, max-window behavior, dictionary attachment, literal compression mode, source-size hint, dedicated dictionary search, stable input/output buffers, sequence block delimiters, sequence validation, block splitters, row match finder, deterministic prefix behavior, CDict prefetch, external sequence producer fallback, max block size, and repcode resolution.
- Zstd experimental decompression parameter macros map public names to `ZSTD_d_experimentalParam*`, including format, stable output buffer, checksum-ignore behavior, multiple DDict references, Huffman assembly disable, and max block size.
- `ZSTD_customMem` and allocator/free function pointer typedefs are declared, with `ZSTD_defaultCMem` initialized to `{ NULL, NULL, NULL }`.
- `ZSTD_frameProgression` is defined for compression progress accounting, with ingested/consumed/produced/flushed counters and multithreaded job/worker fields.
- `ZSTD_sequenceProducer_F` and `ZSTD_SEQUENCE_PRODUCER_ERROR` define the block-level external sequence producer callback contract.
- The xxHash public API declared here covers `XXH_versionNumber()`, XXH32/XXH64 one-shot hashing, streaming state create/free/copy/reset/update/digest calls, canonical big-endian conversions, XXH3 64-bit and 128-bit one-shot variants, XXH3 streaming reset/update/digest variants, `XXH128_*` comparison/canonical helpers, and static-link-only XXH3 secret generation and with-secret-and-seed APIs.
- Static-link-only xxHash state layouts are exposed for `struct XXH32_state_s`, `struct XXH64_state_s`, and `struct XXH3_state_s`. The comments explicitly warn callers not to access these fields directly and note the XXH3 64-byte alignment requirement.
- xxHash implementation data includes prime constants for XXH32 and XXH64, `PRIME_MX1`, `PRIME_MX2`, the 192-byte aligned default XXH3 secret `XXH3_kSecret`, vector-selection constants, alignment constants, prefetch settings, and numerous compiler/attribute/tuning macros.
- Valgrind-local adaptation is visible in the xxHash implementation: allocation, free, copy, and zeroing use `VG_(malloc)`, `VG_(free)`, `VG_(memcpy)`, and `VG_(memset)` rather than raw libc calls.

## Control Flow

The zstd portion has no function bodies in this chunk. Its control-flow content is contractual documentation: callers configure contexts, dictionaries, streaming sessions, or sequence producer callbacks through declared APIs, and implementations elsewhere perform the actual compression/decompression behavior.

The xxHash implementation contains concrete hashing flow:

- Memory access helpers select between packed/direct/`memcpy`/byteshift reads based on `XXH_FORCE_MEMORY_ACCESS`, target endianness, and alignment checks.
- `XXH32()` optionally delegates to streaming mode for size-optimized builds, otherwise selects aligned or unaligned input handling and calls `XXH32_endian_align()`.
- `XXH32_endian_align()` initializes four lanes for inputs at least 16 bytes, loops over 16-byte stripes with `XXH32_round()`, combines lanes, adds length, and finalizes remaining bytes through `XXH32_finalize()`.
- `XXH32_update()` maintains incremental state by filling a 16-byte temporary buffer, consuming full stripes into four accumulators, and saving any tail bytes. `XXH32_digest()` derives the final hash without mutating the state.
- `XXH64()` mirrors the XXH32 structure with 32-byte stripes, four 64-bit accumulators, `XXH64_round()`, `XXH64_mergeRound()`, `XXH64_finalize()`, and streaming state update/digest functions.
- XXH3 setup detects compiler features and vector backends, then implements short-key paths for lengths 0-16, 17-128, and 129-240 using secret-derived bit flips, folded 64x128 multiplies, and avalanche stages.
- XXH3 long-key support begins here by defining stripe size, accumulator count, prefetching, `XXH3_ACCUMULATE_TEMPLATE`, `XXH_writeLE64()`, vector-specific accumulate/scramble/custom-secret helpers for AVX512 and AVX2, and the start of the SSE2 accumulate helper.

## State And Data Effects

- Zstd declarations operate on externally allocated or library-created `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, `ZSTD_DDict`, `ZSTD_CCtx_params`, and stream aliases. This chunk declares the state-manipulating APIs but does not implement their mutations.
- Zstd static initialization APIs place objects in caller-provided aligned workspaces. Their documented state invariant is that zstd will not resize or allocate when using static buffers.
- Zstd by-reference dictionary/prefix APIs create lifetime dependencies on caller-owned buffers. The referenced dictionary or prefix must outlive the compression/decompression operation.
- Zstd experimental stable-buffer parameters shift state ownership to caller-owned input or output buffers; violation of pointer/size/immutability constraints is documented as an error or data corruption risk.
- External sequence producer registration stores a callback and opaque user state in a compression context or parameter object until advanced parameters are reset.
- XXH32 and XXH64 streaming state tracks total length, accumulator lanes, buffered tail bytes, and temporary buffers. Update mutates these fields; digest reads them without consuming buffered data.
- XXH3 streaming state layout includes aligned accumulators, internal/custom secret buffers, a 256-byte input buffer, stripe counters, total length, seed, secret limits, and an optional external secret pointer.
- `XXH3_kSecret` is immutable shared data used by default and seeded XXH3 paths. Custom secret generation writes into caller-provided buffers outside this chunk's complete implementation.
- SIMD XXH3 helpers mutate accumulator arrays in place and expect accumulator alignment matching the selected backend: 64 bytes for AVX512, 32 for AVX2, and 16 for SSE2.

## Dependencies

- All zstd declarations depend on types, enums, error conventions, and macros defined earlier in the inlined `zstd.h`, including `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, `ZSTD_DDict`, `ZSTD_CCtx_params`, `ZSTD_Sequence`, `ZSTD_parameters`, `ZSTD_compressionParameters`, `ZSTD_frameParameters`, `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_EndDirective`, and the experimental parameter enum values.
- The zstd declarations in this chunk depend on implementation bodies later or elsewhere in `zstddeclib.c`; this range provides API contracts but not the compressor/decompressor algorithms.
- The transition after `zstd.h` sets `FSE_STATIC_LINKING_ONLY`, skips `fse.h` and `huf.h`, then starts `xxhash.h`. Later zstd code depends on xxHash symbols for checksum/hash functionality.
- xxHash public type selection depends on C/C++ standard macros and platform headers such as `<stdint.h>`, `<stddef.h>`, `<limits.h>`, and, in the implementation section, `<string.h>` and `<stdlib.h>`.
- The implementation uses Valgrind allocator and memory wrappers: `VG_(malloc)`, `VG_(free)`, `VG_(memcpy)`, and `VG_(memset)`, which must be provided by Valgrind's surrounding build environment.
- Architecture-specific code depends on compiler-defined feature macros and intrinsic headers: ARM SVE/NEON, AVX512, AVX2, SSE2, VSX/ZVector, MSVC intrinsics, GCC/Clang attributes, and optional x86 dispatch macros.
- The chunk relies on neighboring xxHash implementation code after line 12499 to finish SSE2, scalar/vector XXH3 long-input processing, public XXH3 functions, streaming XXH3 functions, and canonical 128-bit helpers.

## Risks And Invariants

- Zstd APIs here include many deprecated, experimental, static-link-only, or explicitly unstable declarations. External users should not treat their ABI or semantics as stable unless the comments say so.
- Several zstd APIs transfer buffer lifetime requirements to callers. By-reference dictionaries, prefixes, external sequence producer state, and stable input/output buffers can produce use-after-free, stale-read, or data-corruption failures if their documented lifetimes are violated.
- `ZSTD_compressSequencesAndLiterals()` trusts sequences when validation is disabled and requires exact consistency among literals, sequence lengths, and decompressed size. The comment identifies checksum incompatibility and incompressible-block failure as expected limitations.
- Sequence producer fallback, validation, long-distance matching incompatibility, dictionary/history limitations, and multithreading restrictions are controlled by parameters declared here but enforced elsewhere. These cross-parameter interactions are easy to misconfigure.
- Static workspace APIs require 8-byte alignment and sufficient sizes derived from matching estimate functions. Wrong estimates or alignment failures return null/error rather than reallocating.
- xxHash is non-cryptographic. The chunk documents known seed-dependent XXH3 multicollision considerations for 17-240 byte inputs and warns that unseeded hashes are not attack-resistant.
- `XXH_FORCE_MEMORY_ACCESS` modes 1 and 2 trade portability for speed and can rely on implementation-defined or undefined behavior on targets without safe unaligned access. The default in this Valgrind build can select GCC packed-aligned access.
- Hash functions assume non-null input for nonzero lengths. They assert `len == 0` when `input == NULL`; in release configurations those assertions may not protect misuse.
- XXH3 state alignment is a hard invariant. Heap allocation must use `XXH3_createState()` or another properly aligned mechanism; ordinary `malloc()` is explicitly called out as insufficient for the exposed struct.
- SIMD helper correctness depends on compile-time vector selection, accumulator alignment, secret size, and target-specific intrinsic semantics. The VSX/ZVector and NEON code contains compatibility workarounds for compiler and endian differences.
- This chunk ends mid-function-family. Any audit of XXH3 behavior must join this report with the following chunk before drawing conclusions about complete long-input hashing behavior.

## Unresolved Cross-Chunk References

- The documentation block for `ZSTD_compressSequencesAndLiterals()` begins before line 5936. This chunk contains its tail and declaration but not the full preceding context.
- Foundational zstd type/enum definitions and stable API declarations are before this range.
- Implementations for all zstd APIs declared in this range are outside this chunk.
- The inlined `fse.h` and `huf.h` bodies are skipped at this point, so any FSE/HUF static-link-only declarations or implementations are not visible here.
- The `xxhash.h` implementation continues after line 12499. The range stops inside `XXH3_accumulate_512_sse2()`, before the remaining SSE2 helper body, scalar/NEON/VSX/SVE helpers, long-input finalization, public XXH3 function bodies, streaming XXH3 implementation, and closing include guards.
- Several macros used in this chunk, such as `VG_`, `ZSTDLIB_STATIC_API`, `ZSTD_DEPRECATED`, `ZSTD_CONTENTSIZE_UNKNOWN`, `ZSTD_BLOCKSIZE_MAX`, and zstd experimental parameter enum values, are defined outside the assigned range.
