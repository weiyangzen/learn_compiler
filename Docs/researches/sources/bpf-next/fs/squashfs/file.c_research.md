# Research: sources/bpf-next/fs/squashfs/file.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/file.c`
- Purpose: regular-file read path, readahead, sparse-block handling, and SEEK_HOLE/SEEK_DATA support.
- Important symbols: meta-index cache (`locate_meta_index`, `empty_meta_index`, `fill_meta_index`) accelerates traversal of large file block lists; `read_blocklist_ptrs()` resolves a file block to its compressed on-disk location; `squashfs_read_folio()` and `squashfs_readahead()` drive actual reads; `seek_hole_data()` scans sparse extents.
- Dependencies: metadata cache, fragment cache, page actor helpers, selected `squashfs_readpage_block()` implementation, VFS folio/readahead APIs.
- Integration role: core file data path for all regular files; plugs into `squashfs_aops` and `squashfs_file_operations`.
- Risks: cache-index math is dense and tied to filesystem block size and metadata-cache sizing; sparse block value `0` is overloaded as a hole; readahead must coordinate partially present pages and fragment tails carefully.
- Study notes: the meta-index cache is an optimization for large files only and is allocated lazily.
