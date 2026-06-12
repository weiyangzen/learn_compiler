# Research: sources/cmake/Utilities/cmzstd/lib/common/mem.h

## Purpose
`mem.h` is the low-level memory access abstraction for `cmzstd`. It standardizes integer typedefs, unaligned loads/stores, endian-aware reads/writes, and byte-swapping across compilers and architectures while remaining header-only through `MEM_STATIC` inlining.

## Important APIs/data structures
- Fundamental typedefs: `BYTE`, `U8/U16/U32/U64`, `S8/S16/S32/S64`.
- Platform probes: `MEM_32bits()`, `MEM_64bits()`, and `MEM_isLittleEndian()`.
- Native unaligned accessors: `MEM_read16/32/64/ST()` and `MEM_write16/32/64()`.
- Endian-specific accessors: `MEM_readLE16/24/32/64/ST()`, `MEM_writeLE16/24/32/64/ST()`, `MEM_readBE32/64/ST()`, and `MEM_writeBE32/64/ST()`.
- Byte-swap helpers: `MEM_swap32()`, `MEM_swap64()`, and `MEM_swapST()`.
- Validation hook: `MEM_check()` performs a compile-time width assertion for supported word sizes.

## Control flow
- The header first selects integer type definitions from `<stdint.h>` when possible, otherwise falls back to C90-compatible typedefs with width checks.
- Unaligned access implementation is then chosen by `MEM_FORCE_MEMORY_ACCESS`:
  - Mode `2` performs direct pointer casts, which is fastest but not standards-compliant.
  - Mode `1` uses compiler-supported `aligned(1)` proxy types for unaligned access.
  - The default mode uses `ZSTD_memcpy()` for strict portability.
- `MEM_isLittleEndian()` uses compile-time architecture macros when available and falls back to a runtime union probe otherwise.
- Endian-specific readers and writers branch on `MEM_isLittleEndian()` and combine native loads with `MEM_swap*()` or direct byte manipulation.
- `MEM_swap32()` and `MEM_swap64()` prefer compiler intrinsics/builtins, otherwise use explicit fallback bit-shuffling helpers.

## Dependencies
- Standard `<stddef.h>` and, where available, `<stdint.h>` or `<inttypes.h>` for base types.
- `compiler.h` supplies `__has_builtin` compatibility used in builtin-detection branches.
- `debug.h` supplies `DEBUG_STATIC_ASSERT()` used by `MEM_check()`.
- `zstd_deps.h` supplies `ZSTD_memcpy()`, keeping the implementation aligned with the project’s portability layer.
- Toolchain-specific headers such as `<intrin.h>`, `<stdlib.h>`, or `<intrinsics.h>` are pulled in for byteswap intrinsics.

## Integration points
- The rest of `cmzstd` uses this header pervasively for portable binary parsing and table layout access; examples in the listed subset include `fse.h`, `fse_decompress.c`, and `huf.h`.
- Endian helpers are essential for serialized table formats and bitstream metadata, letting higher layers stay largely endian-agnostic.
- Because the API is header-only, any translation unit including it inherits its platform and compiler specialization decisions at compile time.

## Risks
- `MEM_FORCE_MEMORY_ACCESS=2` intentionally violates standard aliasing/alignment expectations and may miscompile or fault on strict-alignment targets.
- The runtime fallback in `MEM_isLittleEndian()` is safe, but frequent dynamic branching in tight loops can matter for performance-sensitive callers if compile-time detection is unavailable.
- The header assumes 8-bit bytes and 16/32-bit primitive widths in fallback typedef mode; unsupported platforms fail at compile time rather than degrading gracefully.
- Mixing these helpers with ad hoc direct loads elsewhere can create subtle portability mismatches.

## Test/build signals
- Numerous compile-time `#error` checks validate type widths and configuration bounds before the build succeeds.
- Multiple compiler-specific paths exist for MSVC, GCC/Clang builtins, and ICCARM, so cross-toolchain builds are meaningful coverage.
- `MEM_check()` encodes the intended support boundary of 32-bit and 64-bit `size_t` targets.
