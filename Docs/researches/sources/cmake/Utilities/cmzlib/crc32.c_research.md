# Research: sources/cmake/Utilities/cmzlib/crc32.c

## Purpose
This file implements zlib's CRC-32 engine, including table generation, fast braided CRC execution, optional ARM hardware acceleration, and operators for combining CRCs over concatenated streams.

## Important APIs/Data Structures
- Core public APIs: `crc32_z`, `crc32`, `get_crc_table`, `crc32_combine64`, `crc32_combine`, `crc32_combine_gen64`, `crc32_combine_gen`, and `crc32_combine_op`.
- Polynomial/math helpers: `multmodp()` and `x2nmodp()`.
- Optional dynamic tables: `crc_table`, `crc_big_table`, `crc_braid_table`, `crc_braid_big_table`, `x2n_table`.
- One-time initialization support via `once_t`, `once()`, and `made = ONCE_INIT`.
- Compile-time tuning knobs: `N`, `W`, `DYNAMIC_CRC_TABLE`, `MAKECRCH`, `ARMCRC32`, `Z_TESTN`, and `Z_TESTW`.

## Control Flow
The file first selects a processing strategy at compile time. When `DYNAMIC_CRC_TABLE` is enabled, `make_crc_table()` lazily generates the byte-wise tables, powers-of-x table, and, when word braiding is enabled, braid tables. `get_crc_table()` and the public CRC functions ensure one-time initialization through `once()`, using C11 atomics when available and a weaker fallback otherwise.

At runtime, `crc32_z()` preconditions the input CRC, then chooses the fastest available path. On ARMv8-a builds with CRC instructions, it uses inline assembly on aligned 64-bit words with interleaved batches and mathematical recombination. Otherwise, if `W` is defined and the input is large enough, it performs a braided CRC across `N` interleaved words, with separate little-endian and big-endian branches. Small tails and unaligned prefixes fall back to byte-wise table lookups. Combination APIs use `x2nmodp()` and `multmodp()` to merge independently computed CRCs without re-reading payload bytes.

## Dependencies
- `zutil.h` for zlib integer types, `FAR`, and portability macros.
- Optional generated header `crc32.h` when static tables are not dynamic.
- C11 `<stdatomic.h>` when available.
- Architecture/compiler feature macros for word size and ARM CRC instruction support.

## Integration Points
- Supplies the integrity primitive used across zlib stream and file APIs.
- `MAKECRCH` mode can turn this source into a generator that emits `crc32.h`, so the file participates in both runtime and source-generation workflows.
- The combine APIs support higher-level code that concatenates compressed or uncompressed segments while preserving CRC correctness.

## Risks
- The file is heavily macro- and architecture-dependent; subtle build-flag changes alter code generation, performance, and thread-safety guarantees.
- The non-atomic `once()` fallback is explicitly not thread-safe, so callers must pre-initialize tables in multithreaded builds lacking atomics.
- The braided and hardware-accelerated paths are performance-critical and mathematically dense, making manual modification high risk.
- `MAKECRCH` changes the translation unit into an executable generator, so build-system misuse could accidentally compile the wrong mode.

## Test/Build Signals
- No dedicated tests are embedded, but the file includes a `main()` only under `MAKECRCH` for table generation.
- Build signals include successful compilation across architectures with or without atomics and with different `W` selections.
- Functional validation should compare outputs across byte-wise, braided, and hardware-accelerated paths, and verify that combined CRCs equal the CRC of concatenated buffers.
