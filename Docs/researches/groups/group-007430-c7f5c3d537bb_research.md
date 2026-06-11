## `sources/mold/third-party/zlib/deflate.c`

Purpose: core DEFLATE encoder implementation for zlib. It owns stream initialization/reset/copy/end, wrapper/header/trailer emission for raw/zlib/gzip modes, window/hash maintenance, and the main compression strategies: stored, fast, slow/lazy, RLE, and Huffman-only.

Important symbols/configuration:
- `block_state` and `compress_func` define the internal strategy interface.
- `configuration_table` maps compression levels to tuning knobs (`good_length`, `max_lazy`, `nice_length`, `max_chain`) and algorithm choice.
- Hash/window macros drive performance-critical paths: `UPDATE_HASH`, `INSERT_STRING`, `CLEAR_HASH`, `FLUSH_BLOCK`, `MAX_DIST`, `MIN_LOOKAHEAD`.
- Public entry points here include `deflateInit_`, `deflateInit2_`, `deflate`, `deflateParams`, `deflateTune`, `deflateBound`, `deflateSetDictionary`, `deflatePrime`, `deflateCopy`, `deflateEnd`.
- `FASTEST`, `GZIP`, `LIT_MEM`, `UNALIGNED_OK`, `ZLIB_DEBUG` materially change code paths and layout assumptions.

Dependencies:
- Includes `deflate.h`, which in turn exposes `deflate_state`, tree APIs, buffer layout macros, and zlib utility types.
- Uses checksum helpers `adler32()` and optionally `crc32()`.
- Relies on tree-building/output helpers `_tr_*()` for block encoding and bit flushing.

Integration role:
- This is the compression engine zlib exports. The examples in this group indirectly depend on its public API behavior (`deflateReset`, `deflateSetDictionary`, `deflatePrime`, flush semantics, trailer handling).
- Wrapper logic is centralized here, so gzip-aware tools like `gzappend` depend on exact bit/trailer behavior.

Risks:
- Heavy macro use and compile-time feature flags create many subtly different builds.
- Buffer aliasing between `pending_buf` and symbol storage is safe only because of the encoded-size analysis in comments; any related change is delicate.
- Bit-level state transitions around `Z_BLOCK`, `Z_FINISH`, `deflatePrime()`, and trailer emission are easy to regress.
- `longest_match()` contains architecture-sensitive optimizations and deliberate reads beyond current lookahead guarded by zeroed high-water bytes.

Study notes:
- Start with `deflateInit2_()`, `lm_init()`, `fill_window()`, and `deflate()` to understand lifecycle.
- Then compare `deflate_fast()`, `deflate_slow()`, `deflate_rle()`, and `deflate_huff()`; they share the same block/tally plumbing but differ in match search policy.
- The comments around `pending_buf` overlay and `deflateBound()` are especially useful for ABI/memory reasoning.

## `sources/mold/third-party/zlib/deflate.h`

Purpose: private header defining the in-memory encoder state and internal constants/macros for `deflate.c` and tree code. Not intended for external consumers.

Important symbols/configuration:
- Compression-format constants: `LENGTH_CODES`, `LITERALS`, `D_CODES`, `BL_CODES`, `MAX_BITS`, `Buf_size`.
- Stream status constants: `INIT_STATE`, `GZIP_STATE`, `EXTRA_STATE`, `NAME_STATE`, `COMMENT_STATE`, `HCRC_STATE`, `BUSY_STATE`, `FINISH_STATE`.
- Core type definitions: `ct_data`, `tree_desc`, `Pos`, `Posf`, `IPos`, `deflate_state`.
- `deflate_state` holds wrapper state, sliding window/hash chains, match heuristics, Huffman trees, symbol buffers, bit buffer, and high-water mark.
- Build knobs: `GZIP` is enabled unless `NO_GZIP`; `LIT_MEM` changes literal/distance buffering layout and `LIT_BUFS`.
- Hot macros: `put_byte`, `MIN_LOOKAHEAD`, `MAX_DIST`, `WIN_INIT`, `d_code`, `_tr_tally_lit`, `_tr_tally_dist`.

Dependencies:
- Includes `zutil.h` for zlib base types/macros and likely `MAX_MATCH`, `MIN_MATCH`, allocators, utility routines.
- Declares tree-layer functions implemented elsewhere (`trees.c`).

Integration role:
- Defines the ABI between `deflate.c` and tree/bitstream code.
- Layout details here matter to `deflateCopy()` and to compile-time options such as `LIT_MEM`.

Risks:
- `deflate_state` layout is tightly coupled to macro-expanded code in `deflate.c`.
- The tally macros directly mutate tree frequencies and symbol buffers; misuse would corrupt block accounting.
- The header documents several 16-bit/64K-era constraints that still shape table sizes and index types.

Study notes:
- Read this alongside `deflate.c`; many fields are only meaningful in the context of lifecycle code there.
- The best anchors are `window`/`prev`/`head`, `sym_buf` or `d_buf`/`l_buf`, and the `bi_buf`/`bi_valid` bit writer state.

## `sources/mold/third-party/zlib/examples/enough.c`

Purpose: offline analysis tool that enumerates valid complete prefix codes under a length limit and computes worst-case inflate Huffman table usage.

Important symbols/configuration:
- Global `g` stores max length, root bits, memoization arrays, visited-state tables, current code histogram, and output accumulation.
- `map()` packs `(syms, left, len)` into indices for `g.num` and `g.done`.
- `count()` recursively counts reachable prefix-code states with memoization.
- `been_here()` tracks `(syms,left,len,mem,rem)` search states using dynamically growing bit-vectors.
- `examine()` computes inflate table memory for subcodes; `enough()` scans reachable nodes starting at `root + 1`.
- `string_t` is a small growable string helper for reporting maximizing subcodes.

Dependencies:
- Standard C library only.
- Conceptually coupled to zlib inflate table construction rules, but does not call zlib APIs.

Integration role:
- Research/support tooling for choosing or validating inflate table bounds, not runtime library code.
- Useful for understanding why inflate table sizing constants are safe.

Risks:
- Recursive state-space exploration can consume large memory/time for larger inputs.
- Overflow is guarded with assertions and explicit checks, but behavior depends on `uintmax_t` capacity.
- `string_printf()` reuses a `va_list` after `vsnprintf()` and potential reallocation without `va_copy`/restart; that is fragile/non-portable.

Study notes:
- The explanatory comments are the main value: they explain the `(syms,left,len)` state model and how inflate’s two-level tables drive memory usage.
- Trace `count()` first, then `examine()` for the memory side.

## `sources/mold/third-party/zlib/examples/fitblk.c`

Purpose: example program that compresses stdin into approximately a requested fixed output size using three passes of compress/decompress/recompress.

Important symbols/configuration:
- `RAWLEN` is the stack buffer size for intermediate raw data.
- `EXCESS` and `MARGIN` are empirically chosen constants controlling overshoot and safe completion.
- `partcompress()` fills an output buffer by deflating file input until full or EOF.
- `recompress()` inflates a compressed prefix and immediately deflates the recovered bytes into another stream.
- `main()` orchestrates initial compression, near-fit recompression, and final recompression.

Dependencies:
- Uses public zlib APIs: `deflateInit`, `deflate`, `deflateReset`, `deflateEnd`, `inflateInit`, `inflate`, `inflateReset`, `inflateEnd`.
- Standard I/O and `assert()`.

Integration role:
- Demonstrates zlib stream reset/reuse and how output size can be tuned without changing zlib internals.
- Depends on deflate stream determinism being close enough across passes for the heuristic to work.

Risks:
- Heuristic, not exact: comments say shortfall is usually small, not guaranteed minimal.
- `MARGIN` must be sufficient or the final `assert(ret == Z_STREAM_END)` trips.
- Uses `strtol()` validation incorrectly: `if (argv[1][0] != 0)` checks the original argument, not the end pointer, so numeric parsing validation is suspect.

Study notes:
- Useful if you need to understand practical stream reuse patterns.
- Read the top-level approach comment before the code; the code mirrors that description closely.

## `sources/mold/third-party/zlib/examples/gun.c`

Purpose: standalone gunzip/uncompress utility demonstrating `inflateBack()` for gzip and a custom LZW decoder for Unix `compress` streams.

Important symbols/configuration:
- Input/output callback structs `ind` and `outd` support `inflateBack()`.
- `in()` refills a buffered input chunk; `out()` writes output while updating CRC/length.
- `lunpipe()` implements Unix compress (LZW) decompression, including clear-code handling and dynamic code widths.
- `gunpipe()` parses gzip headers/trailers, supports concatenated members, and dispatches LZW vs gzip based on magic bytes.
- `gunzip()` manages files, metadata copy, cleanup, and error mapping.

Dependencies:
- Public zlib APIs: `inflateBackInit`, `inflateBack`, `inflateBackEnd`, `crc32`.
- POSIX file/metadata syscalls (`open`, `read`, `write`, `close`, `stat`, `chmod`, `chown`, `utime`, `unlink`).

Integration role:
- Demonstrates low-level pull/push decompression and manual gzip framing validation.
- Independent example binary; not part of core library runtime.

Risks:
- Manual format parsing is dense and byte-sensitive.
- Suffix stripping in `main()` does unchecked `len - 3`/`len - 2` indexing; very short names would be unsafe.
- Global work buffers make it non-reentrant/thread-unsafe as written.

Study notes:
- For zlib-specific learning, focus on `gunpipe()` and how `inflateBack()` is fed.
- `lunpipe()` is separate legacy-format logic and can be studied independently.

## `sources/mold/third-party/zlib/examples/gzappend.c`

Purpose: appends new data to an existing gzip file without recompressing the whole file, by reopening the prior deflate stream, clearing the old final-block bit, priming deflate with leftover bits, and seeding the dictionary from the last 32 KiB of history.

Important symbols/configuration:
- `LGCHUNK`, `CHUNK`, `DSIZE` size buffered I/O and dictionary/history windows.
- `gcd()` and `rotate()` support in-place rotation of the saved 32 KiB window when it wrapped.
- `file` abstraction plus helpers `readin()`, `readmore()`, `skip()`, `gzheader()`, `read4()`.
- `gzscan()` parses and inflates the existing gzip file, finds the last deflate-block bit position, validates trailer, reconstructs dictionary/history, initializes a raw deflater, and primes leftover bits with `deflatePrime()`.
- `gztack()` compresses appended input and writes a new trailer.

Dependencies:
- Public zlib APIs: `inflateInit2`, `inflate`, `inflateEnd`, `deflateInit2`, `deflateSetDictionary`, `deflatePrime`, `deflate`, `deflateEnd`, `crc32`.
- POSIX file APIs and seeking.

Integration role:
- Example of bit-accurate gzip mutation using zlib stream primitives.
- Relies directly on semantics provided by `deflateSetDictionary()` and `deflatePrime()` from `deflate.c`.

Risks:
- Failures can corrupt the target gzip file; the comment explicitly warns about this.
- Correctness depends on locating and rewriting the exact last-block bit and preserving trailing partial-byte state.
- Assumes seekable writable gzip input and single-member style continuation behavior.

Study notes:
- `gzscan()` is the key routine; it combines gzip parsing, inflate block-boundary inspection (`Z_BLOCK`), trailer validation, and re-entry into raw deflate.
- Compare its approach with `gzjoin.c` and `gznorm.c`; all three manipulate block boundaries but for different end goals.

## `sources/mold/third-party/zlib/examples/gzjoin.c`

Purpose: joins multiple gzip files into one gzip member without recompressing payloads, by clearing intermediate final-block bits, aligning boundaries, and combining trailer CRC/length metadata.

Important symbols/configuration:
- `bin` is a buffered file reader with helpers `bopen()`, `bload()`, `bget()`, `bskip()`, `bget4()`.
- `gzhead()` parses/skips gzip headers.
- `gzinit()` writes a canonical minimal gzip header.
- `gzcopy()` inflates with `Z_BLOCK`, copies compressed bytes while possibly clearing the last-block bit, inserts empty blocks as needed to restore byte alignment, and combines per-member CRCs with `crc32_combine()`.

Dependencies:
- Public zlib APIs: `crc32`, `crc32_combine`, `inflateInit2`, `inflate`, `inflateEnd`.
- Standard/POSIX I/O.

Integration role:
- Example tooling for format-preserving gzip stream surgery.
- Shows one use case for `inflate(..., Z_BLOCK)` and combined CRC computation across members.

Risks:
- Trusts input trailers more than it fully validates member integrity; comments say it assumes completeness/correctness beyond header and decompression.
- Bit-boundary and empty-block insertion logic is subtle and highly format-specific.
- Error handling exits immediately, leaving partial stdout output.

Study notes:
- `gzcopy()` is the main study target. It shows how block-boundary metadata from `inflate()` can be converted into a physically rewritten combined stream.
- Good companion to `gznorm.c`, which similarly rewrites deflate member boundaries.

## `sources/mold/third-party/zlib/examples/gzlog.c`

Purpose: append-oriented gzip log implementation with crash recovery. It keeps recent appends uncompressed in stored blocks, periodically recompresses them, and tracks operation state in a custom gzip extra field plus auxiliary files.

Important symbols/configuration:
- Operational constants: `PATIENCE` (stale lock timeout), `MAX_STORE` (stored block KB cap), `TRIGGER` (compress threshold), `DICT` (32 KiB history), operation enums `NO_OP`, `APPEND_OP`, `COMPRESS_OP`, `REPLACE_OP`.
- File-format helpers/macros: `PULL2/4/8`, `PUT2/4/8`, fixed header/body arrays `log_gzhead`, `log_gzext`, `log_gzbody`.
- Internal `struct log` tracks file descriptors, path suffix workspace, stored-block offsets, CRC/length for compressed and total data, lock ownership metadata.
- Locking/recovery: `log_lock`, `log_touch`, `log_check`, `log_unlock`, `log_head`, `log_mark`, `log_recover`, `log_log`.
- Mutation flows: `log_last`, `log_append`, `log_replace`, `log_compress`, plus public wrappers `gzlog_open`, `gzlog_write`, `gzlog_compress`, `gzlog_close`.
- `GZLOG_DEBUG` plus `BAIL()` inject deterministic mid-operation failures for recovery testing.

Dependencies:
- Public zlib APIs: `crc32`, `deflateInit2`, `deflateSetDictionary`, `deflatePrime`, `deflate`, `deflateEnd`.
- POSIX file operations, fsync/truncate/rename/stat/utimes, time APIs.
- Public interface is declared in `gzlog.h`.

Integration role:
- This is the most application-like example in the group: a small resilient storage layer built on gzip/deflate mechanics.
- Exercises several advanced deflate features from the core library, especially raw deflate continuation via saved bits and dictionaries.

Risks:
- Crash-safety depends on the stated assumption that rewriting the extra field is effectively atomic.
- Complex state machine spread across `.gz`, `.add`, `.dict`, `.temp`, `.lock`, and `.repairs`; correctness depends on disciplined ordering and `fsync()`.
- Locking uses lock-file mtime heuristics and can misbehave under unusual clock/filesystem semantics.
- `gzlog_write()` and `gzlog_compress()` are not portable to non-POSIX environments as written.

Study notes:
- Read the large design comment first; the implementation follows it closely.
- Best path: `gzlog_open()` -> `log_open()` -> `log_head()`/`log_recover()` -> `gzlog_write()` -> `log_append()` -> optional `gzlog_compress()`/`log_compress()`.
- The custom gzip extra field layout is central; understand that before the code paths.

## `sources/mold/third-party/zlib/examples/gzlog.h`

Purpose: public API for the `gzlog` appendable/recoverable gzip log facility.

Important symbols/configuration:
- Opaque handle type `typedef void gzlog;`.
- Public functions: `gzlog_open(char *path)`, `gzlog_write(gzlog *log, void *data, size_t len)`, `gzlog_compress(gzlog *log)`, `gzlog_close(gzlog *log)`.
- Contract documents auxiliary files created from the path prefix: `.gz`, `.dict`, `.temp`, `.add`, `.lock`, `.repairs`.

Dependencies:
- Requires `size_t` in declarations; intended to be included alongside standard headers in consumers.
- Backed by `gzlog.c`.

Integration role:
- Clean API boundary isolating the complicated recovery/compression machinery behind an opaque pointer.

Risks:
- API is simple, but semantics include blocking on stale locks and possible automatic recovery work during `gzlog_open()`.
- No explicit versioning or thread-safety guarantees in the header.

Study notes:
- The header comments are effectively the user guide; pair with `gzlog.c` only if you need implementation details.

## `sources/mold/third-party/zlib/examples/gznorm.c`

Purpose: normalizes a gzip stream into a single-member canonical gzip stream without recompressing. It strips variable header metadata, concatenates members at the deflate-bit level, removes trailing empty fixed blocks, and recomputes overall trailer values.

Important symbols/configuration:
- Platform-specific `SET_BINARY_MODE` protects stdin/stdout on DOS/Windows-like systems.
- `aprintf()` builds heap-allocated error messages.
- `BYE(...)` centralizes cleanup/error return.
- `gzip_normalize()` implements a member-processing state machine: `BETWEEN`, `HEAD`, `BLOCK`, `TAIL`.
- Maintains a cross-member output bit buffer (`buf`, `num`) and accumulates total CRC/length using `crc32_combine()` semantics at trailer parsing time.
- `CHUNK` sizes both input buffering and scratch inflate output.

Dependencies:
- Public zlib APIs: `inflateInit2`, `inflate`, `inflateReset`, `inflateEnd`, `crc32_combine`.
- Standard C I/O and error/reporting libraries.

Integration role:
- Example of advanced member-level gzip rewriting that preserves compressed blocks rather than re-encoding data.
- Another direct consumer of `inflate(..., Z_BLOCK)` block-boundary metadata.

Risks:
- Bit-buffer manipulation in `BLOCK` state is intricate; stored-block byte resynchronization and empty fixed-block excision are easy to break.
- Empty input is intentionally converted into an empty normalized gzip stream.
- `BYE` calls `inflateEnd(&strm)` even after `inflateEnd()` may already have been called later in the function comment path; the macro comment says this is permitted, but it relies on zlib’s tolerance.

Study notes:
- The state-machine comments are unusually strong and worth following line by line.
- Compare its block-copy logic with `gzjoin.c`: both rewrite deflate members without full recompression, but `gznorm` also canonicalizes headers and forces a single member.
