# Research: sources/elfutils/src/elfcompress.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/elfcompress.c`
Purpose: compresses or decompresses selected ELF sections, supporting ELF gABI zlib/zstd compression and GNU `.zdebug*` style renaming/compression.

Important symbols/configuration:
- Global flags: `verbose`, `force`, `permissive`, `foutput`, `type`.
- Compression enum `ch_type`: `NONE`, `ZLIB`, `ZSTD`, `ZLIB_GNU`; `UNSET` for defaulting.
- Pattern list `struct section_pattern` with `add_pattern()`/`free_patterns()`; default pattern is `.?(z)debug*`.
- `parse_opt()`: validates output-file constraints and chooses compression type.
- `section_name_matches()`: extended glob matching via `fnmatch(..., FNM_EXTMATCH)`.
- `compress_section()`: unified wrapper over `elf_compress()` / `elf_compress_gnu()`.
- `get_section_chtype()`: infers current compression from `SHF_COMPRESSED` or `.zdebug` naming.
- `process_file()`: three-pass rewrite pipeline:
  1. inspect sections and decide changes/layout/name adjustments,
  2. build a new ELF while transforming section payloads,
  3. fix up string-table references, symbol names, offsets, and optional recompression.

Dependencies/integration:
- Uses `libelf`, `gelf`, `dwelf` string-table builder APIs, and `ebl`/`dwelf` headers from elfutils.
- Rewrites whole ELF files, optionally preserving layout with `ELF_F_LAYOUT`.
- Handles cases where section-header string table and symbol table must be temporarily decompressed and rebuilt.

Risks:
- Complex state machine around section-name conversion and temporary decompression/recompression; the shstrtab/symtab cases are particularly delicate.
- GNU-style compression is name-sensitive: `.debug*` becomes `.zdebug*`; incorrect renaming would break references.
- The tool refuses archives and non-ELF files explicitly.
- Output rewrite is all-or-nothing; failures after temp creation rely on cleanup/rename correctness.

Study notes:
- Strong example of structural ELF rewriting rather than in-place mutation.
- The “adjust names” path is the most important part to follow: section-name table and any symtab sharing that string table must be rebuilt consistently.
- `permissive` maps to `ELF_F_PERMISSIVE`, so malformed inputs may still be rewritten under relaxed rules.
