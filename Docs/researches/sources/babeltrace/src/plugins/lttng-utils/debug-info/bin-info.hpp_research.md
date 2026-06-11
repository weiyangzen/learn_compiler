# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/bin-info.hpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/bin-info.hpp`
- Purpose: declares the `bin_info` data model and lookup APIs for executable/debug metadata.
- Important symbols/config: `bin_info` holds address range, ELF/DWARF handles, optional build-ID/debuglink data, FD-cache handles, configuration (`debug_info_dir`, `is_pic`), and state flags (`file_build_id_matches`, `is_elf_only`); default lookup directories are `/usr/lib/debug`, `.debug`, and `.build-id`.
- Dependencies/integration: public API centers on `bin_info_create()`, `bin_info_set_build_id()`, `bin_info_set_debug_link()`, `bin_info_lookup_function_name()`, `bin_info_lookup_source_location()`, and `bin_info_get_bin_loc()`.
- Risks/study notes: `bin_info_has_address()` is an inline range check used widely by upper layers; the structure is mutable and stateful, with lazy ELF/DWARF opening and side-effecting flags that change later lookup behavior.
