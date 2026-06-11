# Research: sources/binutils-gdb/gold/archive.cc

Source group: `group-000429-b1fd0734bf00`
Grouped report: `Docs/researches/groups/group-000429-b1fd0734bf00_research.md`

## `sources/binutils-gdb/gold/archive.cc`
- Purpose: implements archive and `--start-lib` member selection for the `gold` linker, including normal archives, thin archives, nested archives inside thin archives, preread symbol caching, and task-based integration.
- Important symbols/logic: `Library_base::should_include_member` decides inclusion from undefined/reference state, `-u`, linker script references, and entry symbol rules. `Archive::setup`, `read_armap`, `interpret_header`, `get_file_and_offset`, `get_elf_object_for_member`, `add_symbols`, `include_member`, and `include_all_members` are the main archive pipeline. `Lib_group::add_symbols` mirrors archive extraction for explicit lib groups.
- Dependencies: uses linker core types from `options.h`, `mapfile.h`, `readsyms.h`, `symtab.h`, `object.h`, `layout.h`, `plugin.h`, `incremental.h`, plus `elfcpp` for archive map word decoding and `fileread`/`Input_file` for file access and locking.
- Integration role: this is where archive semantics become actual linker behavior. It connects symbol resolution state to object extraction, reports incremental-link metadata, cooperates with plugin claiming, and schedules work via `Add_archive_symbols` / `Add_lib_group_symbols`.
- Risks: archive parsing is format-sensitive and error-prone around malformed headers, extended names, thin archive path resolution, and nested archive offsets. `Tree`-free logic aside, the most subtle behavior is inclusion state tracking: `armap_checked_`, `seen_offsets_`, preread `members_`, and `included_all_members_` must stay consistent to avoid duplicate or missed extraction. Plugin claiming creates a second resolution path that can turn non-ELF members into valid inputs or produce “failed to claim” errors.
- Study notes: the key algorithmic loop is repeated archive scanning until no new object is added. For debugging extraction issues, start with `should_include_member`, then inspect `armap_`/`armap_names_`, then follow `include_member` for the chosen offset.
