# Research: sources/bpf-next/fs/udf/symlink.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/symlink.c`
- **Purpose:** Decode UDF path-component encoded symlink payloads into POSIX path strings and expose them through the pagecache/VFS.
- **Key symbols:** `udf_pc_to_char()` translates `pathComponent` sequences into `/`, `../`, `./`, or converted filename segments; `udf_symlink_filler()` reads the on-disk payload from inline data or block 0 and fills a folio; `udf_symlink_getattr()` overrides `st_size` to the decoded string length.
- **Dependencies / integration:** Uses `udf_get_filename()` for component decoding and attaches through `udf_symlink_aops` / `udf_symlink_inode_operations`. Creation-side encoding happens in `namei.c`.
- **Risks / study notes:** Only one-block symlinks are supported. Component parsing rejects overrun and oversize output, but silently ignores “component type 1 with empty ident” as rootish handling per current logic.
