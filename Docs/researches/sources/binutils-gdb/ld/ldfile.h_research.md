# Research: sources/binutils-gdb/ld/ldfile.h

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldfile.h`
- Purpose: declarations and shared data types for linker file/path management.
- Important symbols: output-architecture globals, `search_dirs_type`, `script_open_style`, `script_name_list`, `search_head`, and APIs for adding search paths/architectures, opening files/scripts, remap management, and cleanup.
- Dependencies: tied to linker input statement structs and BFD architecture enums.
- Integration role: consumed by parsing, emulation, and file-loading code across `ld`.
- Risks: exposes mutable global search state, so call ordering matters.
- Study notes: the header makes clear that script lookup tracks how a script was opened (`script_nonT`, `script_T`, `script_defaultT`) to support duplicate detection semantics.
