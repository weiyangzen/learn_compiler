# Research: sources/bpf-next/fs/gfs2/meta_io.h

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/meta_io.h`
- Purpose: Small metadata-I/O utility header with buffer clearing/copy helpers, address-space mapping helper, and public prototypes/constants.
- Important symbols/configuration: `gfs2_buffer_clear`, `gfs2_buffer_clear_tail`, `gfs2_buffer_copy_tail`; `gfs2_mapping2sbd`; removal-kind enum `REMOVE_JDATA` / `REMOVE_META`; `buffer_busy` macro.
- Dependencies: `incore.h`, Linux buffer-head and string helpers, address-space ops declared in `meta_io.c`.
- Integration role: Shared support for metadata block manipulation and journal cleanup decisions across log, recovery, and quota code.
- Risks: `buffer_busy` is a low-level state-bit check, not a full synchronization primitive; callers must not overinterpret it.
- Study notes: The header is mostly convenience glue. `gfs2_mapping2sbd` is useful when tracing from a folio/mapping back to the filesystem instance.
