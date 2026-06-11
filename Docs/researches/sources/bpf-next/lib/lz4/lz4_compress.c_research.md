# Research: sources/bpf-next/lib/lz4/lz4_compress.c

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lz4/lz4_compress.c`
Purpose: kernel-adapted LZ4 compressor, including one-shot compression, destination-size-limited compression, and streaming/dictionary continuation APIs.

Important symbols/configuration:
- `LZ4_compress_generic()` is the core encoder. Compile-time directives select table representation (`byPtr`/`byU32`/`byU16`), output limit policy, and dictionary mode (`noDict`, `withPrefix64k`, `usingExtDict`).
- Hash helpers (`LZ4_hash4`, `LZ4_hash5`, `LZ4_hashPosition`) and table accessors (`LZ4_putPosition*`, `LZ4_getPosition*`) implement the match finder.
- Exported APIs: `LZ4_compress_fast`, `LZ4_compress_default`, `LZ4_compress_destSize`, `LZ4_loadDict`, `LZ4_saveDict`, `LZ4_compress_fast_continue`, plus `LZ4_resetStream`.
- Size guards: `LZ4_MAX_INPUT_SIZE`, `LZ4_64Klimit`, `LZ4_COMPRESSBOUND()`, and acceleration fallback to `LZ4_ACCELERATION_DEFAULT`.

Dependencies:
- Relies on `lz4defs.h` for token constants, copy/count primitives, stream types, and enums.
- Uses kernel facilities from `linux/module.h`, `linux/kernel.h`, `linux/unaligned.h`.

Integration role:
- This is the normal-speed LZ4 encoder for kernel callers and streaming users. It maintains rolling hash/dictionary state in `LZ4_stream_t` work memory supplied by the caller.

Risks:
- Correctness depends on delicate pointer arithmetic around external dictionaries and prefix windows.
- `LZ4_compress_fast_continue()` always passes `limitedOutput`; callers must size `maxOutputSize` correctly or get `0`.
- Renormalization in `LZ4_renormDictT()` is essential to avoid 32-bit offset overflow in long-lived streams.

Study notes:
- Read `LZ4_compress_generic()` as: find match, backtrack for maximal prefix, emit literals, emit offset/match length, then seed next hashes.
- The `*_destSize*` path is not just a wrapper; it intentionally truncates how much source is consumed to fit a target output budget.
