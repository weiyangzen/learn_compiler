# Research: sources/babeltrace/src/plugins/ctf/fs-src/data-stream-file.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/data-stream-file.hpp`
- Purpose: declares the file-stream model used by the filesystem CTF source: file metadata, mmap state, packet index entries, grouped stream files, and the file-backed `Medium`.
- Important symbols: `ctf_fs_ds_file_info`, `ctf_fs_ds_file`, `ctf_fs_ds_index_entry`, `ctf_fs_ds_index`, `ctf_fs_ds_file_group`, `ctf_fs_ds_file_create()`, `ctf_fs_ds_file_build_index()`, `ctf::src::fs::Medium`.
- Dependencies/config: depends on `bt2c::DataLen`, `bt2c::Logger`, `ctf::src::Medium`, `ctf::src::TraceCls`/`DataStreamCls`, and `ctf_fs_file`.
- Integration role: `ctf_fs_ds_file_group` is the unit `fs.cpp` turns into one output port and one IR stream; `ctf_fs_ds_index_entry` carries the per-packet metadata later used for timestamp sorting, bug fixups, and stream-range queries.
- Risks: `ctf_fs_ds_index_entry::path` is documented as weak and owned elsewhere; `offsetInStream` starts equal to `offsetInFile` and must later be recomputed when groups are merged, so callers must invoke `updateOffsetsInStream()` at the right point.
- Study notes: the header shows the design split clearly: file ownership and mmap state stay in `ctf_fs_ds_file`, while stream-level ordering and packet metadata live in `ctf_fs_ds_index`.
