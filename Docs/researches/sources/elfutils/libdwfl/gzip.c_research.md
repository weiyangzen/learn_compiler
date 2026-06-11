# Research: sources/elfutils/libdwfl/gzip.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/gzip.c`
- Purpose: shared decompression implementation for compressed ELF/container inputs, parameterized at compile time for gzip, bzip2, xz/lzma, or zstd.
- Important symbols/config: `unzip` macro aliasing to `__libdw_gunzip` / `__libdw_bunzip2` / `__libdw_unlzma` / `__libdw_unzstd`, `USE_INFLATE`, `MAGIC`, `READ_SIZE`, `struct unzip_state`.
- Dependencies: selected compression library (`zlib`, `bzlib`, `lzma`, or `zstd`), `pread_retry`, libdwfl error codes.
- Integration role: backend used by `open.c` to transparently turn compressed kernel images, modules, or debuginfo into memory-backed ELF handles.
- Risks/study notes: zstd path is separate because its streaming API differs; gzip-only mode uses `gzFile` because raw zlib inflate does not parse gzip headers conveniently; failure handling preserves already-read input buffer for reuse when possible.
