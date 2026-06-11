# Research: sources/binutils-gdb/zlib/contrib/untgz/untgz.c

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/untgz/untgz.c`
- Purpose: small utility to list or extract files from a `.tar.gz` archive by streaming gzip decompression through zlib and parsing TAR blocks manually.
- Important symbols: TAR constants/typeflags; `struct tar_header` and `union tar_buffer`; attribute-restoration list `struct attr_item`; helpers `TGZfname`, `getoct`, `setfiletime`, `makedir`, `ExprMatch`, `tar()`, and `main()`.
- Dependencies/config: uses `zlib.h` `gzFile` APIs; has `_WIN32` portability shims for `mkdir`, `access`, `chmod`, `strdup`, and file-time setting; Unix path uses `utime`/`chmod`.
- Integration role: demonstrates zlib `gzread` usage on archive streams and provides a lightweight extraction example bundled with zlib.
- Risks: pathname handling is permissive and does not sanitize absolute paths or `..` traversal; GNU long-name handling only accepts names fitting one 512-byte block; `ExprMatch()` is a custom minimal matcher, not full regex/glob semantics.
- Study notes: TAR parsing is block-oriented and stateful via `getheader`/`remaining`; attribute restoration is deferred to the end to avoid directory permission/timestamp interference during extraction.
