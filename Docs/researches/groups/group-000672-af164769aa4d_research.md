## `sources/binutils-gdb/zlib/examples/gznorm.c`
- Purpose: standalone gzip normalizer that rewrites possibly multi-member gzip input into one canonical member without recompressing payload data. Key pieces are `aprintf()` for allocated error strings, `BYE(...)` for unified cleanup/error return, `CHUNK`, and the stateful `gzip_normalize()` pipeline (`BETWEEN/HEAD/BLOCK/TAIL`) built on `inflate(..., Z_BLOCK)`.
- Dependencies/integration: uses `zlib.h` low-level inflate APIs plus `crc32_combine()` to merge per-member CRCs and `inflateReset()` to advance across gzip members; `main()` is stdin/stdout only and forces binary mode on Windows-like platforms. Risks/study notes: this is bit-level stream surgery, not ordinary decompress/recompress logic; correctness depends on `strm.data_type` semantics, careful trailer accumulation, and overflow handling around `memb`, `len`, and `z_off_t` conversion.

## `sources/binutils-gdb/zlib/examples/zlib_how.html`
- Purpose: narrative documentation for `zpipe.c`, explaining correct `deflate()`/`inflate()` loop structure, error handling, buffering, and platform quirks. Important content includes `CHUNK`, `SET_BINARY_MODE`, return-code interpretation, and the reasoning behind looping until `avail_out != 0`.
- Dependencies/integration: documentation only, but tightly coupled to the example program and zlib public APIs (`deflateInit`, `inflateInit`, `Z_FINISH`, `Z_BUF_ERROR`, etc.). Risks/study notes: useful as authoritative usage guidance, but it is prose plus embedded code and is not itself executable or ABI-relevant.

## `sources/binutils-gdb/zlib/examples/zpipe.c`
- Purpose: minimal public-domain example of correct streaming compression (`def()`) and decompression (`inf()`) over `FILE *`, with `CHUNK`-sized buffers and explicit cleanup on I/O or zlib failures. Important symbols are `SET_BINARY_MODE`, `def`, `inf`, `zerr`, and `main`.
- Dependencies/integration: depends only on stdio/assert/string and public `zlib.h`; demonstrates canonical loop shape for `deflate()`/`inflate()` and stdin/stdout CLI use. Risks/study notes: example quality is high, but it is intentionally narrow; `assert()` guards internal assumptions only in debug builds, and decompression stops at end-of-stream even if the file contains trailing data.

## `sources/binutils-gdb/zlib/examples/zran.c`
- Purpose: example/library-style implementation of random access over deflate/zlib/gzip streams by building block-boundary access points and later re-inflating from the nearest checkpoint. Core symbols are `deflate_index_build()`, `deflate_index_extract()`, `add_point()`, `WINSIZE`, `CHUNK`, and mode constants `RAW/ZLIB/GZIP`.
- Dependencies/integration: uses public zlib internals exposed through API behavior such as `inflate(..., Z_BLOCK)`, `inflatePrime()` or the `NOPRIME` fallback, `inflateSetDictionary()`, and `inflateReset2()`; pairs with `zran.h` and optional `TEST` main. Risks/study notes: memory cost is roughly 32 KiB per access point, correctness depends on preserving prior window bytes and exact bit offsets, and multi-member gzip support adds tricky trailer/header transitions during extraction.

## `sources/binutils-gdb/zlib/examples/zran.h`
- Purpose: public header for the random-access example, defining `point_t`, `struct deflate_index`, and the build/extract/free API surface. Important fields are compressed/uncompressed offsets (`in`, `out`), `bits`, full 32 KiB `window`, `mode`, and total `length`.
- Dependencies/integration: includes `stdio.h` and `zlib.h`; `zran.c` is the implementation. Risks/study notes: the representation is large and concrete, so it is part of the example’s de facto ABI; callers must treat it as version-sensitive example code rather than stable library API.

## `sources/binutils-gdb/zlib/gzclose.c`
- Purpose: tiny dispatcher for `gzclose()` that keeps close logic link-time separable from read/write implementations. Main symbol is `gzclose(gzFile file)`, which selects `gzclose_r()` or `gzclose_w()` based on `gz_state.mode`.
- Dependencies/integration: depends on internal `gzguts.h` and on `NO_GZCOMPRESS` build configuration; integrates with the `gz*` subsystem as the public close entry point. Risks/study notes: behavior assumes `gzFile` is really a `gz_statep`; invalid or corrupted handles degrade to `Z_STREAM_ERROR`.

## `sources/binutils-gdb/zlib/gzguts.h`
- Purpose: internal header for all `gz*` operations, centralizing portability macros, hidden visibility, large-file and Windows handling, buffer defaults, gzip mode constants, and the full `gz_state` struct. Important configuration includes `_LARGEFILE64_SOURCE`, `ZLIB_INTERNAL`, `NO_GZCOMPRESS`, `DEF_MEM_LEVEL`, `GZBUFSIZE`, `GZ_READ/GZ_WRITE`, `LOOK/COPY/GZIP`, and `GT_OFF()`.
- Dependencies/integration: includes `zlib.h` plus libc/platform headers and declares shared helpers like `gz_error()` and `gz_intmax()`. Risks/study notes: this is implementation-private ABI; many files cast `gzFile` to `gz_statep`, so layout stability matters internally and platform macro combinations materially change behavior.

## `sources/binutils-gdb/zlib/gzlib.c`
- Purpose: shared `gz*` support for open/seek/error/position/buffer management. Key routines are `gz_open()`, `gzopen/gzopen64/gzdopen/gzopen_w`, `gzbuffer`, `gzrewind`, `gzseek64`, `gztell64`, `gzoffset64`, `gzerror`, `gzclearerr`, `gz_error`, and `gz_intmax`.
- Dependencies/integration: built on `gzguts.h`, raw fd syscalls (`open`, `lseek`, `close`), and platform-specific wide-char / large-file paths; it initializes `gz_state` but defers actual inflate/deflate buffer allocation to read/write sides. Risks/study notes: mode parsing is permissive, path/error-string allocation failures short-circuit setup, and seek semantics differ between transparent-copy reads and compressed streams.

## `sources/binutils-gdb/zlib/gzread.c`
- Purpose: implements gzip/transparent read path for `gzFile`, including buffered reads, header sniffing, decompression, skip, line and character interfaces, and reader-side close. Important internals are `gz_load`, `gz_avail`, `gz_look`, `gz_decomp`, `gz_fetch`, `gz_skip`, `gz_read`, plus exported `gzread`, `gzfread`, `gzgetc`, `gzungetc`, `gzgets`, `gzdirect`, `gzclose_r`.
- Dependencies/integration: relies on `gzguts.h`, `inflateInit2(..., 15 + 16)` for gzip decoding, and `gz_error()` for consistent state/error propagation; integrates with `gzlib.c` state initialization and `gzclose.c` dispatch. Risks/study notes: transparent-vs-gzip detection is subtle, trailing garbage after gzip is intentionally ignored once decompression has happened, and `gzungetc()` capacity depends on internal buffer layout.

## `sources/binutils-gdb/zlib/gzwrite.c`
- Purpose: implements gzip/transparent write path, including lazy initialization, buffered/direct writes, zero-filling for logical seeks, formatted output, flushing, parameter changes, and writer-side close. Core routines are `gz_init`, `gz_comp`, `gz_zero`, `gz_write`, `gzwrite`, `gzfwrite`, `gzputc`, `gzputs`, `gzprintf/gzvprintf`, `gzflush`, `gzsetparams`, `gzclose_w`.
- Dependencies/integration: uses `gzguts.h`, `deflateInit2(..., MAX_WBITS + 16, DEF_MEM_LEVEL, strategy)` for gzip output, and shares `gz_state`/`gz_error` with the rest of the `gz*` subsystem. Risks/study notes: `state->direct` bypasses compression entirely, pending seek requests are materialized as zero bytes, and the old non-stdarg fallback contains version-sensitive compatibility code that is easy to overlook.

## `sources/binutils-gdb/zlib/infback.c`
- Purpose: alternate inflate engine using callback-based input/output instead of caller-owned `next_in/next_out` buffers. Key API is `inflateBackInit_`, `inflateBack`, `inflateBackEnd`; important support pieces are `fixedtables()` and the bit/input/output macros (`PULL`, `NEEDBITS`, `ROOM`, etc.).
- Dependencies/integration: shares core data structures and table builders with normal inflate via `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`; intended to link instead of, not alongside conceptually, normal streaming inflate code. Risks/study notes: callback failure is surfaced as `Z_BUF_ERROR`, `BUILDFIXED` mode is explicitly not thread-safe on first table construction, and correctness depends on caller-provided window lifetime and callback discipline.

## `sources/binutils-gdb/zlib/inffast.c`
- Purpose: hot-path decoder for literal/length/distance processing when inflate has enough input and output to avoid frequent boundary checks. The single symbol `inflate_fast()` works with local copies of stream/state fields and handles both direct-output and sliding-window match copies.
- Dependencies/integration: internal-only code included via `inffast.h`, driven by `inflate.c` and `infback.c`, and parameterized by compile-time flags like `ASMINF`, `INFLATE_STRICT`, and optional invalid-distance allowances. Risks/study notes: highly performance-tuned pointer arithmetic makes it sensitive to invariants (`avail_in >= 6`, `avail_out >= 258`, `bits < 8`); any state contract breakage here becomes decompression corruption or bounds bugs.

## `sources/binutils-gdb/zlib/inffast.h`
- Purpose: private declaration header for `inflate_fast()`, with an explicit warning that applications must not use it. It exposes one internal symbol: `void ZLIB_INTERNAL inflate_fast(z_streamp strm, unsigned start);`
- Dependencies/integration: used by internal inflate implementations only and depends on types from `zlib.h` transitively. Risks/study notes: this is pure internal ABI glue; its simplicity hides the strong preconditions enforced by callers.

## `sources/binutils-gdb/zlib/inffixed.h`
- Purpose: generated static tables for fixed Huffman decoding, defining `lenfix[512]` and `distfix[32]`. These are included directly into inflate implementations when `BUILDFIXED` is not used.
- Dependencies/integration: consumed by `fixedtables()` in `inflate.c` and `infback.c`; generated by `makefixed()`. Risks/study notes: not source-authored logic but binary-tooling-relevant data; if regenerated incorrectly, fixed-block decoding breaks even though control flow code remains unchanged.

## `sources/binutils-gdb/zlib/inflate.c`
- Purpose: main zlib inflate implementation, covering zlib/gzip/raw headers, dictionary handling, block decoding, trailer validation, synchronization, state copy/reset, and misc control APIs. Important symbols include `inflateReset*`, `inflateInit*`, `inflatePrime`, `inflate`, `inflateEnd`, `inflateSetDictionary`, `inflateSync`, `inflateCopy`, `inflateValidate`, `inflateMark`, `inflateCodesUsed`, plus helpers `inflateStateCheck`, `fixedtables`, `updatewindow`.
- Dependencies/integration: central consumer of `inflate.h`, `inffast.h`, `inftrees.h`, `zutil.h`, optional `inffixed.h`, and gzip CRC helpers under `GUNZIP`; it is the core decompressor behind higher-level gzip and example tooling. Risks/study notes: this is a dense state machine with many compile-time feature paths (`NO_GZIP`, `MAKEFIXED`, `BUILDFIXED`, strict/invalid-distance modes); understanding `state->mode`, bit-buffer macros, and `inf_leave` accounting is the key to safe modification.

## `sources/binutils-gdb/zlib/inflate.h`
- Purpose: private definition of the inflate state machine and `struct inflate_state`. Important content is the `inflate_mode` enum (`HEAD` through `SYNC`), `GUNZIP` gating via `NO_GZIP`, and state fields for wrapper mode, checksum, sliding window, bit accumulator, dynamic code construction, and recovery metadata (`sane`, `back`, `was`).
- Dependencies/integration: included by `inflate.c`, `infback.c`, and `inffast.c`; it is the structural contract those implementation files share. Risks/study notes: this header is internal ABI, not public API; changing field meanings or enum flow has wide consequences because performance-critical code depends on exact layout and mode semantics.
