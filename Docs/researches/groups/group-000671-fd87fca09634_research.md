## `sources/binutils-gdb/zlib/deflate.c`
- Purpose: core deflate encoder implementation, covering stream initialization, wrapper/header/trailer emission, window management, match finding, and the four compression modes used by the public `deflate*()` API.
- Important symbols/configuration: `block_state`, `compress_func`, `configuration_table` map compression levels to `{good_length,max_lazy,nice_length,max_chain,func}`; macros such as `UPDATE_HASH`, `INSERT_STRING`, `CLEAR_HASH`, `FLUSH_BLOCK`, `MAX_DIST`, and `RANK()` encode most of the fast-path policy.
- Key routines: `deflateInit_()`/`deflateInit2_()` allocate and configure `deflate_state`; `fill_window()` and `slide_hash()` maintain the LZ77 dictionary; `deflate()` is the top-level state machine for zlib/gzip/raw output; `deflateParams()`, `deflateTune()`, `deflateSetDictionary()`, `deflatePrime()`, `deflateBound()`, `deflateCopy()`, and `deflateEnd()` expose advanced control surfaces.
- Compression internals: `deflate_stored()`, `deflate_fast()`, `deflate_slow()`, `deflate_rle()`, and `deflate_huff()` are the mode-specific block producers; `longest_match()` is the critical match search routine and contains architecture-dependent fast paths (`UNALIGNED_OK`) plus invariants like `MAX_MATCH == 258`.
- Dependencies: includes `deflate.h`; relies on `zutil` memory helpers/macros, checksum functions `adler32()` and optionally `crc32()`, and tree/bitstream helpers from `trees.c` via `_tr_*`.
- Integration role: this is the implementation behind public zlib compression APIs and the code all example programs in this subset ultimately exercise, including raw deflate continuation (`gzappend.c`) and parameter switching (`example.c`).
- Risks: extremely stateful code with many compile-time variants (`FASTEST`, `GZIP`, `LIT_MEM`, `ZLIB_DEBUG`, `UNALIGNED_OK`); several paths depend on subtle pending-buffer/bit-buffer invariants and on 16-bit compatibility workarounds; wrapper transitions (`INIT_STATE`/`GZIP_STATE`/`FINISH_STATE`) and `deflateParams()` mid-stream flushing are easy places for regressions.
- Study notes: start with `deflate()` as the control spine, then trace `fill_window()` and one block function (`deflate_fast()` or `deflate_slow()`), and finally read `deflateInit2_()` plus `deflateSetDictionary()` to understand state layout and reuse.

## `sources/binutils-gdb/zlib/deflate.h`
- Purpose: private header defining the compressor’s internal state, constants, tree metadata, and performance-critical tally macros; it is explicitly not part of the public application ABI.
- Important symbols/configuration: stream status constants (`INIT_STATE` through `FINISH_STATE`), Huffman constants (`L_CODES`, `D_CODES`, `BL_CODES`, `MAX_BITS`), buffer constants (`Buf_size`, `MIN_LOOKAHEAD`, `WIN_INIT`), and compile-time switches `GZIP`/`LIT_MEM`.
- Core type: `deflate_state` holds stream linkage, wrapper state, sliding window/hash chains, match search tuning, Huffman tree work buffers, pending output buffers, bit accumulator state, and memory-sanitizer support state via `high_water`.
- ABI-relevant helpers: `put_byte`, `d_code`, `_tr_tally_lit`, and `_tr_tally_dist` are inline-like macros that directly mutate `deflate_state`; tree entry layout is `ct_data`, with `Freq`/`Code` and `Dad`/`Len` aliases.
- Dependencies: includes `zutil.h`; declares tree functions implemented elsewhere (`_tr_init`, `_tr_flush_block`, `_tr_flush_bits`, `_tr_align`, `_tr_stored_block`) and external tables `_length_code[]` / `_dist_code[]`.
- Integration role: shared contract between `deflate.c` and tree-building code; its field layout explains why `deflate.c` can overlay symbol storage on `pending_buf` and why many routines use macros instead of function calls.
- Risks: many invariants are only documented in comments, not encoded in types; layout-sensitive fields and macros assume exact buffer relationships; compile-time feature toggles materially change memory layout and behavior.
- Study notes: read this alongside `deflate.c`; map `deflate_state` fields to the places they are initialized in `deflateInit2_()`, reset in `lm_init()`, and consumed in `_tr_tally_*` and `longest_match()`.

## `sources/binutils-gdb/zlib/example.c`
- Purpose: legacy end-to-end usage example and smoke-test program for the public zlib API, covering simple compress/uncompress, `gz*` file I/O, streaming `deflate`/`inflate`, flush behavior, sync recovery, and preset dictionaries.
- Important symbols/configuration: `CHECK_ERR` aborts on non-`Z_OK`; shared fixtures are `hello`, `dictionary`, and `dictId`; test entry points are `test_compress`, `test_gzio`, `test_deflate`, `test_inflate`, `test_large_deflate`, `test_large_inflate`, `test_flush`, `test_sync`, `test_dict_deflate`, and `test_dict_inflate`.
- Dependencies: uses only public `zlib.h` APIs plus libc I/O/string/allocation; conditional path for `NO_GZCOMPRESS`.
- Integration role: demonstrates supported call sequences and edge conditions the library is expected to handle, especially tiny-buffer streaming, `deflateParams()` strategy changes, `Z_FULL_FLUSH` + `inflateSync()`, and dictionary negotiation via `Z_NEED_DICT`.
- Risks: this is a demo, not a hardened test harness; it uses K&R-style function definitions, process-wide `exit(1)`, fixed-size buffers, and weak assertions such as expecting exact `gzprintf()`/`gzputs()` counts; one local bug is visible in `test_sync()` where `inflate()` is called and then `CHECK_ERR(err, "inflate")` checks the preexisting `err` value instead of the return from that call.
- Study notes: useful as an API cookbook; pair each test with the corresponding library entry points in `deflate.c`/inflate code to see how public semantics map to internal states.

## `sources/binutils-gdb/zlib/examples/enough.c`
- Purpose: analysis tool that enumerates valid complete prefix-code length distributions and computes the maximum inflate Huffman table size required by zlib’s two-level decoder.
- Important symbols/configuration: global `g` stores search parameters and memoization state; `map()` indexes the `(syms,left,len)` state space; `count()` counts reachable prefix-code constructions; `been_here()` prunes repeated `(syms,left,len,mem,rem)` states; `examine()` computes table memory usage; `enough()` reports maxima.
- Dependencies: libc only (`stdio`, `stdlib`, `string`, `stdarg`, `stdint`, `assert`); this is an offline reasoning program, not linked into the library.
- Integration role: documents and stress-tests assumptions behind inflate table sizing, especially the root-table/sub-table strategy used by zlib for literal/length and distance codes.
- Risks: search space and memory usage grow quickly with arguments; heavy reliance on assertions and overflow guards; `string_printf()` reuses a consumed `va_list` after reallocation, which is undefined behavior and can misformat output on some platforms.
- Study notes: the long top comment is essential; read it before the code. The most important conceptual bridge is how prefix-code population (`count`) is separated from inflate table-space accounting (`examine`).

## `sources/binutils-gdb/zlib/examples/fitblk.c`
- Purpose: example utility that tries to compress stdin into a target-sized zlib block using three passes: initial overfill, recompress to a near-final size, then final recompress with completion margin.
- Important symbols/configuration: `RAWLEN` is the intermediate uncompressed chunk size; `EXCESS` and `MARGIN` are empirically chosen tuning constants; `partcompress()` fills an output buffer from file input; `recompress()` inflates then re-deflates buffered data.
- Dependencies: public `zlib.h`, stdio/stdlib/assert; uses streaming `deflate`, `inflate`, `deflateReset`, and `inflateReset`.
- Integration role: illustrates a nonstandard workflow where compression output size is the control variable rather than input exhaustion, and shows how to reuse stream state across multiple passes.
- Risks: comments explicitly say the tuning is empirical; failure handling is mostly `quit()` or `assert()`, so it is not robust library code; assumptions like `MARGIN` being sufficient are only checked by `assert(ret == Z_STREAM_END)`.
- Study notes: focus on the three-pass strategy and why recompressing already-compressed prefixes approximates the final block header/compression ratio better than a naive two-pass method.

## `sources/binutils-gdb/zlib/examples/gun.c`
- Purpose: standalone `gunzip`/`uncompress` example using `inflateBack()` for gzip streams and a hand-written LZW decoder for Unix `compress` files.
- Important symbols/configuration: `SIZE`/`PIECE` control I/O chunking; `in()` and `out()` are `inflateBack()` callbacks; `NEXT()` abstracts byte pulling; `lunpipe()` decodes `.Z` LZW streams; `gunpipe()` parses gzip headers, runs `inflateBack()`, validates trailers, and supports concatenated gzip members.
- Dependencies: POSIX file APIs (`open/read/write/close/chown/unlink/stat/utime`), libc string/error handling, and public zlib APIs `inflateBackInit`, `inflateBack`, `inflateBackEnd`, `crc32`.
- Integration role: demonstrates the low-level pull/push inflate interface and manual gzip framing, rather than using `gz*` convenience APIs; also shows how gzip and Unix compress can be multiplexed by magic bytes.
- Risks: platform-specific and POSIX-centric; extensive manual bit/byte parsing increases corruption-handling complexity; suffix stripping in `main()` uses pointer arithmetic on `strlen()` results and assumes filenames are long enough for the tested suffix lengths.
- Study notes: `gunpipe()` is the gzip path to study for zlib integration; `lunpipe()` is separate, self-contained LZW logic with its own table machinery and error semantics.

## `sources/binutils-gdb/zlib/examples/gzappend.c`
- Purpose: utility that appends new data to an existing gzip file by reopening the old deflate stream, preserving history, and continuing compression in place instead of creating a concatenated gzip member.
- Important symbols/configuration: `LGCHUNK`, `CHUNK`, and `DSIZE` size I/O and dictionary buffers; `gcd()` and `rotate()` support in-place dictionary rotation; `gzscan()` parses and inflates the existing gzip member to recover dictionary bytes, last-block position, CRC, and total length; `gztack()` appends file/stdin data and writes a new trailer.
- Dependencies: POSIX file APIs (`open/read/write/lseek/close`), public zlib APIs `inflateInit2`, `inflate(Z_BLOCK)`, `deflateInit2`, `deflateSetDictionary`, `deflatePrime`, `crc32`.
- Integration role: advanced example of using `Z_BLOCK`, `deflatePrime()`, and `deflateSetDictionary()` together to splice new compressed data directly onto an existing raw deflate stream inside a gzip container.
- Risks: the file is intentionally mutated in place and the header comment states failure can corrupt the gzip file; correctness depends on exact recovery of the last-block bit and residual bits; nontrivial seek/write sequences assume a seekable writable gzip file.
- Study notes: the main value is understanding the transition from old stream state to new `deflate` state in `gzscan()`: recover window, clear previous last-block bit, prime pending bits, then continue raw deflate and write a fresh gzip trailer.

## `sources/binutils-gdb/zlib/examples/gzjoin.c`
- Purpose: joins multiple gzip files into a single gzip file that decompresses to the concatenation of all inputs, without recompressing payloads.
- Important symbols/configuration: buffered input type `bin`, helpers `gzhead()`, `zpull()`, `gzinit()`, and the main worker `gzcopy()`; it uses `inflate(..., Z_BLOCK)` to find block boundaries and `crc32_combine()` to merge member trailers.
- Dependencies: stdio/stdlib plus POSIX file APIs; public zlib APIs `inflateInit2`, `inflate`, `inflateEnd`, `crc32`, and `crc32_combine`.
- Integration role: demonstrates block-boundary-aware copying of raw deflate data and trailer recomputation for a single output member with a minimal gzip header.
- Risks: it assumes input gzip members are otherwise valid once they pass header parsing and decompression; correctness hinges on bit-level handling of the last-block bit and insertion of empty blocks to reach byte boundaries; output integrity depends on accurate `crc32_combine()` length accounting.
- Study notes: follow `gzcopy()` carefully: it both validates enough of the stream to locate safe splice points and edits the copied compressed data when clearing or preserving the final-block marker.

## `sources/binutils-gdb/zlib/examples/gzlog.c`
- Purpose: crash-recoverable append-only gzip log implementation that stores short writes uncompressed in deflate stored blocks and periodically recompresses them, while keeping the `.gz` file valid after every successful operation.
- Important symbols/configuration: operational constants `PATIENCE`, `MAX_STORE`, `TRIGGER`, `DICT`, and op codes `NO_OP`/`APPEND_OP`/`COMPRESS_OP`/`REPLACE_OP`; on-disk format constants `log_gzhead`, `log_gzext`, `log_gzbody`; state carrier `struct log`; main workflows are `log_open`, `log_append`, `log_compress`, `log_replace`, `log_recover`, `gzlog_write`, `gzlog_compress`, and `gzlog_close`.
- Dependencies: POSIX file/time APIs (`open/lseek/read/write/ftruncate/fsync/rename/stat/utimes/unlink/sleep`), libc allocation/string/time, public zlib CRC and deflate APIs, and the public wrapper declarations in `gzlog.h`.
- Integration role: this is the most system-level example in the subset, combining gzip framing knowledge, raw deflate stored-block manipulation, dictionary management, auxiliary side files, and a recovery protocol encoded in the gzip extra field.
- Risks: correctness depends on filesystem behavior assumptions explicitly stated in comments, especially “atomic” extra-field rewrites and lock-file staleness heuristics; interrupted-operation recovery is intricate; bit-offset math in `log_last()` and state reconstruction in `log_recover()` are subtle and easy to break.
- Study notes: read the large design comment first. Then map each recovery state to the code paths: `APPEND_OP -> log_append`, `COMPRESS_OP -> log_compress`, `REPLACE_OP -> log_replace`. The extra-field packing (`PULL*`/`PUT*`, `log_mark()`, `log_head()`) is the key durable-state mechanism.

## `sources/binutils-gdb/zlib/examples/gzlog.h`
- Purpose: public interface for the `gzlog` facility, exposing an opaque handle and three operations: open, append, force-compress, and close.
- Important symbols/configuration: opaque type `gzlog`; APIs `gzlog_open(char *path)`, `gzlog_write(gzlog *log, void *data, size_t len)`, `gzlog_compress(gzlog *log)`, and `gzlog_close(gzlog *log)`; comments define return codes and file naming conventions for auxiliary state.
- Dependencies: no direct zlib include here; intended consumer-facing contract for the implementation in `gzlog.c`.
- Integration role: documents the operational model expected by callers, including that the log file remains valid gzip after successful writes and that interrupted operations are recovered on the next `gzlog_open()`.
- Risks: API is intentionally minimal and synchronous; callers are exposed to filesystem-related failures via coarse integer error codes only; path handling is prefix-based, so the implementation owns several sibling files (`.gz`, `.dict`, `.temp`, `.add`, `.lock`, `.repairs`).
- Study notes: this header is best read after `gzlog.c`’s design comment, since many behavioral guarantees here are implemented through hidden on-disk metadata and recovery logic rather than through the API surface itself.
