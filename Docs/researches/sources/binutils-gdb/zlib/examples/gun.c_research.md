# Research: sources/binutils-gdb/zlib/examples/gun.c

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/examples/gun.c`
- Purpose: standalone `gunzip`/`uncompress` example using `inflateBack()` for gzip streams and a hand-written LZW decoder for Unix `compress` files.
- Important symbols/configuration: `SIZE`/`PIECE` control I/O chunking; `in()` and `out()` are `inflateBack()` callbacks; `NEXT()` abstracts byte pulling; `lunpipe()` decodes `.Z` LZW streams; `gunpipe()` parses gzip headers, runs `inflateBack()`, validates trailers, and supports concatenated gzip members.
- Dependencies: POSIX file APIs (`open/read/write/close/chown/unlink/stat/utime`), libc string/error handling, and public zlib APIs `inflateBackInit`, `inflateBack`, `inflateBackEnd`, `crc32`.
- Integration role: demonstrates the low-level pull/push inflate interface and manual gzip framing, rather than using `gz*` convenience APIs; also shows how gzip and Unix compress can be multiplexed by magic bytes.
- Risks: platform-specific and POSIX-centric; extensive manual bit/byte parsing increases corruption-handling complexity; suffix stripping in `main()` uses pointer arithmetic on `strlen()` results and assumes filenames are long enough for the tested suffix lengths.
- Study notes: `gunpipe()` is the gzip path to study for zlib integration; `lunpipe()` is separate, self-contained LZW logic with its own table machinery and error semantics.
