# Research: sources/binutils-gdb/zlib/examples/gzappend.c

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/examples/gzappend.c`
- Purpose: utility that appends new data to an existing gzip file by reopening the old deflate stream, preserving history, and continuing compression in place instead of creating a concatenated gzip member.
- Important symbols/configuration: `LGCHUNK`, `CHUNK`, and `DSIZE` size I/O and dictionary buffers; `gcd()` and `rotate()` support in-place dictionary rotation; `gzscan()` parses and inflates the existing gzip member to recover dictionary bytes, last-block position, CRC, and total length; `gztack()` appends file/stdin data and writes a new trailer.
- Dependencies: POSIX file APIs (`open/read/write/lseek/close`), public zlib APIs `inflateInit2`, `inflate(Z_BLOCK)`, `deflateInit2`, `deflateSetDictionary`, `deflatePrime`, `crc32`.
- Integration role: advanced example of using `Z_BLOCK`, `deflatePrime()`, and `deflateSetDictionary()` together to splice new compressed data directly onto an existing raw deflate stream inside a gzip container.
- Risks: the file is intentionally mutated in place and the header comment states failure can corrupt the gzip file; correctness depends on exact recovery of the last-block bit and residual bits; nontrivial seek/write sequences assume a seekable writable gzip file.
- Study notes: the main value is understanding the transition from old stream state to new `deflate` state in `gzscan()`: recover window, clear previous last-block bit, prime pending bits, then continue raw deflate and write a fresh gzip trailer.
