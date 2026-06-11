# Research: sources/bpf-next/fs/gfs2/dir.h

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/dir.h`
- Purpose: declares directory APIs, dir-add state, hash helpers, and qstr/dirent conversion helpers.
- Important symbols/config: `struct gfs2_diradd`, `gfs2_dir_*` prototypes, `gfs2_dir_no_add`, `gfs2_disk_hash`, `gfs2_str2qstr`, `gfs2_qstr2dirent`, exported `gfs2_qdot`/`gfs2_qdotdot`.
- Dependencies/integration: visible helper inlines encode the directory hash and initialize on-disk dirent headers.
- Risks: `gfs2_qstr2dirent` writes a partially initialized dirent with zero inode/type; callers must fill inode/type later, as `gfs2_dir_add` does.
- Study notes: the header shows the expected lifecycle for `gfs2_diradd`: pre-search, optional saved location, and cleanup via `gfs2_dir_no_add`.
