# Research: sources/babeltrace/src/plugins/ctf/fs-src/file.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/file.cpp`
- Purpose: small helper to open a file, log the action, and cache its size.
- Important symbols: `ctf_fs_file_open()`.
- Dependencies/config: wraps `fopen`, `fstat`, `fileno`, and uses the `bt2c::FileUP` owner declared in the header.
- Integration role: used by stream discovery and by data-stream file creation before mmap-based reads happen.
- Risks: returns `-1` on failure without richer status typing; size is stored as `off_t`, so downstream code mixing it with `DataLen` must convert carefully.
- Study notes: this is intentionally narrow; file lifetime is managed by `ctf_fs_file::fp`, not by explicit close logic here.
