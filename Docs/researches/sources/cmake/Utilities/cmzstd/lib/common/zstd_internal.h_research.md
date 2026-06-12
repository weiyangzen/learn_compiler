# Research: sources/cmake/Utilities/cmzstd/lib/common/zstd_internal.h

## Purpose
This header is the shared internal contract for zstd compression and decompression code. Within the subset it defines core constants, default coding tables, buffer and block metadata, and performance-critical inline helpers such as the custom copy routines and overlap-aware wildcopy primitive.

## Important APIs/Data Structures
- Shared enums and constants:
  - `blockType_e`
  - `SymbolEncodingType_e`
  - `ZSTD_overlap_e`
  - `ZSTD_bufferMode_e`
  - limits such as `MaxLL`, `MaxML`, `MaxOff`, `ZSTD_MAX_HUF_HEADER_SIZE`, `ZSTD_MAX_FSE_HEADERS_SIZE`
- Static tables used across sequence/literal coding:
  - `repStartValue`
  - `LL_bits`, `LL_defaultNorm`, `ML_bits`, `ML_defaultNorm`, `OF_defaultNorm`
- Inline helpers:
  - `ZSTD_copy8()`
  - `ZSTD_copy16()`
  - `ZSTD_wildcopy()`
  - `ZSTD_limitCopy()`
  - `ZSTD_cpuSupportsBmi2()`
- Metadata structs:
  - `ZSTD_frameSizeInfo`
  - `blockProperties_t`
- Forward-declared integration APIs:
  - `ZSTD_invalidateRepCodes()`
  - `ZSTD_getcBlockSize()`
  - `ZSTD_decodeSeqHeaders()`

## Control Flow
Most content is declarative. The active logic is concentrated in copy helpers:
- `ZSTD_copy8()` and `ZSTD_copy16()` choose architecture-specific paths, using NEON or SSE2 when enabled and falling back to memcpy or memmove-safe copies.
- `ZSTD_wildcopy()` performs an intentionally overreading/overwriting bulk copy for decoder and compressor hot paths. It chooses a short-offset path when overlap is permitted and otherwise uses a fast 16-byte unrolled loop.
- `ZSTD_limitCopy()` clamps a copy length to destination capacity.
- `ZSTD_cpuSupportsBmi2()` delegates to `cpu.h` CPUID helpers and returns true only when both BMI1 and BMI2 are present.

## Dependencies
- Internal common headers: `compiler.h`, `cpu.h`, `mem.h`, `debug.h`, `error_private.h`.
- Public/internal interfaces: `../zstd.h`, `fse.h`, `huf.h`, `xxhash.h`.
- Optional tracing: `zstd_trace.h` unless `ZSTD_NO_TRACE` is set.
- Architecture-specific intrinsics are used indirectly through feature macros from the include stack.

## Integration Points
- `zstd_common.c` includes this header to obtain public version macros and shared error conventions.
- Compression code such as `huf_compress.c` and `fse_compress.c` relies on constants and tables defined here through transitive includes.
- The BMI2 probe is the bridge to dynamic dispatch decisions in compression routines.
- Block and sequence declarations connect this common header to decompression and benchmarking code outside the subset.

## Risks
- This header mixes portability, ABI-facing declarations, and hot-path inline code, so mistakes have wide blast radius.
- `ZSTD_wildcopy()` deliberately allows bounded over-read/over-write; callers must honor its spacing and tail-room preconditions.
- Architecture-specific fast paths depend on feature macros being consistent with actual compilation flags.
- Static tables encode format assumptions; accidental changes would alter compressed stream compatibility.

## Test/Build Signals
- Compilation on multiple architectures is important because the copy helpers have architecture-specialized branches.
- Assertions in `ZSTD_wildcopy()` and table-size constants act as debug-time invariants.
- Any compressor/decompressor tests that exercise literal copies, sequence headers, or BMI2 dispatch indirectly validate this header.
