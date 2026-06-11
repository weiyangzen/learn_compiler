# Research: sources/binutils-gdb/bfd/pdb.c

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/pdb.c`
Purpose: BFD backend for Microsoft PDB Multi-Stream Format archives, treating PDB/MSF as an archive of numbered streams and supporting both read and write.

Important symbols/configuration:
- Magic signature: `pdb_magic`.
- Archive element helper: `arch_eltdata(bfd)`.
- Archive detection: `pdb_archive_p`.
- Stream extraction: `pdb_get_elt_at_index`, `pdb_openr_next_archived_file`.
- Writing helpers: `pdb_allocate_block`, `pdb_write_directory`, `pdb_write_bitmap`, `pdb_write_contents`.
- Target vector: `const bfd_target pdb_vec`.

Dependencies:
- BFD archive/object APIs, in-memory BFD creation (`bfd_create`, `bfd_make_writable`), and little-endian integer accessors.

Integration role:
- On read, validates the MSF magic and initializes archive data.
- `pdb_get_elt_at_index` parses the MSF superblock and directory enough to reconstruct one stream as a synthetic in-memory BFD named by a four-hex-digit stream index.
- `pdb_openr_next_archived_file` exposes sequential archive iteration on top of stream indices.
- On write, `pdb_write_contents` serializes a new MSF container with fixed `0x400` block size, block map, directory stream, per-stream block lists, and free-space bitmap.
- The target is archive-only: no symbol or reloc support.

Risks:
- Reader assumes a specific MSF layout path and does repeated seeks through directory/block-map structures; malformed files can fail at many points.
- Writer hardcodes block size `0x400`; compatibility depends on consumers accepting that fixed choice.
- `pdb_write_bitmap` intentionally marks stream 0 blocks free to mimic update semantics, which is format-specific and worth validating against other toolchains.
- Element names are synthetic (`"%04lx"`), so semantic stream names are not preserved here.

Study notes:
- This backend models PDB as an archive abstraction rather than a full semantic PDB parser.
- The most important reader logic is the directory/block-map traversal in `pdb_get_elt_at_index`; the most important writer logic is block allocation plus bitmap generation.
