# Research: sources/cmake/Utilities/cmlibrhash/librhash/byte_order.h

## Purpose
Defines architecture/endian detection, byte-swap helpers, memory-copy macros, alignment checks, rotation macros, and optional CPU-feature hooks for librhash.

## Important APIs/data structures
- Platform/endian macros:
  - `CPU_IA32`, `CPU_X64`
  - `CPU_LITTLE_ENDIAN`, `CPU_BIG_ENDIAN`
  - `IS_BIG_ENDIAN`, `IS_LITTLE_ENDIAN`
- Alignment helpers: `IS_ALIGNED_32`, `IS_ALIGNED_64`, `ALIGN_ATTR`.
- Inline/utility macros: `RHASH_INLINE`, `I64`.
- Optional builtin/function selection for `rhash_ctz`.
- Function declarations:
  - byte-order copy/swap helpers
  - `has_cpu_feature()` when CPUID support exists
- Byte-swap definitions `bswap_32`, `bswap_64` plus endian-conversion/copy macros like `le32_copy`, `be32_copy`, `me64_to_be_str`.
- Rotation macros `ROTL32`, `ROTR32`, `ROTL64`, `ROTR64`.

## Control flow
No runtime flow in the header itself, but it drives most of librhash’s low-level portability behavior via preprocessor selection. Callers use the macros to choose efficient endian-correct loads/stores without hard-coding architecture assumptions.

## Dependencies
- Includes `ustd.h`, `<stdlib.h>`, selected system headers, and `<cm3p/kwiml/abi.h>` for endianness detection.

## Integration points
- Included by `algorithms.h`, `md5.c`, and other hash implementations.
- The copy and conversion macros wrap the concrete helpers implemented in `byte_order.c`.

## Risks
- This header is a portability choke point; mistakes in architecture or endianness detection would corrupt all dependent hash implementations.
- Several large blocks of alternative detection logic are preserved under `#if 0`, which documents upstream history but also increases maintenance noise.
- Macros like `ROTL32` rely on caller discipline around shift widths.

## Test/build signals
- Build signal: KWIML ABI endianness is the active detection mechanism in this bundled copy.
- Runtime-related signal: optional `has_cpu_feature()` exposure shows some hash implementations may specialize for SSE4.2 or similar features outside this subset.
