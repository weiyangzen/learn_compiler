# Research: sources/bpf-next/scripts/dtc/fstree.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/fstree.c`
- Purpose: imports a `/proc/device-tree`-style filesystem directory into dtc’s live tree representation.
- Important symbols/config: `read_fstree()` recurses directories, turning regular files into properties via `data_copy_file()` and subdirectories into child nodes.
- Dependencies/integration: uses POSIX directory/stat APIs and dtc builders like `build_node()`, `build_property()`, `add_child()`, and `name_node()`; `dt_from_fs()` wraps the result in `struct dt_info`.
- Risks: only regular files and directories are handled; symlinks/special files are ignored implicitly; property payloads are raw file bytes with no schema interpretation.
- Study notes: root node is renamed to `""`, matching DT root naming conventions.
