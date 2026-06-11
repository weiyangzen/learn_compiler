# Research: sources/bpf-next/tools/perf/util/zlib.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/perf/util/zlib.c`
Purpose: gzip helpers for perf/tooling, mainly decompressing a gzip file into an already-open output FD and checking gzip magic bytes.

Important symbols/configuration: `CHUNK_SIZE` is fixed at 16 KiB; `gzip_decompress_to_file()` mmaps the entire input, initializes zlib with `inflateInit2(..., 16 + MAX_WBITS)` to accept gzip framing, streams output via `writen()`, and returns `0/-1`; `gzip_is_compressed()` checks the `0x1f 0x8b` header.

Dependencies: zlib, POSIX file APIs (`open`, `fstat`, `mmap`, `read`, `close`), and `util/compress.h` for the public interface plus `internal/lib.h` for `writen()`.

Integration role: shared decompression backend for perf artifacts stored as gzip.

Risks/study notes: input is fully mmapped, so very large files scale poorly in address space; errors collapse to `-1`, losing zlib-specific diagnostics; `gzip_is_compressed()` validates only the first two bytes, so false positives are possible for malformed files.
