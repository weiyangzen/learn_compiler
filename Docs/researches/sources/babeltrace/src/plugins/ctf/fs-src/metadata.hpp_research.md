# Research: sources/babeltrace/src/plugins/ctf/fs-src/metadata.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/metadata.hpp`
- Purpose: declares filesystem metadata helpers, but only the interface is visible here.
- Important symbols: `ctf_fs_metadata_set_trace_class()`, `ctf_fs_metadata_open_file()`, `ctf_metadata_is_packetized()`, plus `CTF_FS_METADATA_FILENAME`.
- Dependencies/config: depends on `ClkClsCfg`, `bt2::SelfComponent`, and a forward-declared `ctf_fs_trace`.
- Integration role: `fs.cpp` includes this header, but the actual code path shown there now uses `bt2c::dataFromFile()` and `parseMetadata()` directly for trace creation.
- Risks: the implementation is not in the prompt, so behavior around packetized metadata detection and file opening cannot be assessed from this subset.
- Study notes: this header suggests older or parallel metadata-loading paths still exist in the plugin even if the main visible construction path bypasses them.
