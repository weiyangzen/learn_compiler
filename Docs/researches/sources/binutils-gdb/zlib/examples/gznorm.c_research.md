# Research: sources/binutils-gdb/zlib/examples/gznorm.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/examples/gznorm.c`
- Purpose: standalone gzip normalizer that rewrites possibly multi-member gzip input into one canonical member without recompressing payload data. Key pieces are `aprintf()` for allocated error strings, `BYE(...)` for unified cleanup/error return, `CHUNK`, and the stateful `gzip_normalize()` pipeline (`BETWEEN/HEAD/BLOCK/TAIL`) built on `inflate(..., Z_BLOCK)`.
- Dependencies/integration: uses `zlib.h` low-level inflate APIs plus `crc32_combine()` to merge per-member CRCs and `inflateReset()` to advance across gzip members; `main()` is stdin/stdout only and forces binary mode on Windows-like platforms. Risks/study notes: this is bit-level stream surgery, not ordinary decompress/recompress logic; correctness depends on `strm.data_type` semantics, careful trailer accumulation, and overflow handling around `memb`, `len`, and `z_off_t` conversion.
