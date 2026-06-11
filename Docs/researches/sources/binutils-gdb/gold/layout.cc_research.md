# Research: sources/binutils-gdb/gold/layout.cc

Source group: `group-000436-8d3198b57893`
Grouped report: `Docs/researches/groups/group-000436-8d3198b57893_research.md`

## `sources/binutils-gdb/gold/layout.cc`
Purpose: core implementation of gold’s output layout engine. It decides which input sections participate in the link, maps them to output sections, assigns sections to segments, computes file/virtual addresses, builds auxiliary sections/notes/symbol tables, and drives final write-out tasks.

Important symbols/configuration:
- `Free_list`: incremental-link free-space allocator with first-fit allocation, fuzzy hole coalescing/avoidance, optional extension, and stats counters. Used when patching an existing output file.
- `Layout_task_runner::run`: top-level “finalize layout, open/resize output file, queue final tasks” entry after all inputs are read.
- `Layout::include_section`: main filtering policy for ELF input sections, keyed off ELF type/flags plus options like `strip_debug*`, `gdb_index`, `strip_lto_sections`, relocatable mode, and target `should_include_section`.
- `Layout::choose_output_section` / `get_output_section` / `make_output_section`: section mapping pipeline. Handles linker-script overrides, `.zdebug_*` normalization, section-name remapping, relro/compression/reduced-debug special cases, and output-section reuse keyed by `(name,type,flags)`.
- `Layout::layout`, `layout_reloc`, `layout_group`, `layout_eh_frame`: specialized placement for normal sections, reloc sections, COMDAT/SHT_GROUP, and `.eh_frame`.
- `Layout::finalize`: orchestration point for segment creation, dynamic sections, relaxation loop, symtab/shstrtab/shdr construction, and final output size computation.
- Note/build metadata helpers: `create_gnu_properties_note`, `create_gold_note`, `create_stack_segment`, `create_build_id`, `create_package_metadata`.
- Dynamic-linking helpers: `create_initial_dynamic_sections`, `create_dynamic_symtab`, `create_version_sections`, `finish_dynamic_section`, `add_target_dynamic_tags`.
- Relaxation support: `prepare_for_relaxation`, `clean_up_after_relaxation`, `relaxation_loop_body`, plus `Relaxation_debug_check`.
- Final write tasks: `Write_sections_task`, `Write_data_task`, `Write_symbols_task`, `Write_after_input_sections_task`, `Build_id_task_runner`, `Close_task_runner`.

Dependencies:
- Heavy coupling to `Target`, `Output_section`, `Output_segment`, `Output_file`, `Symbol_table`, `Input_objects`, linker script machinery, incremental-linking support, and task/workqueue abstractions.
- ELF semantics come from `elfcpp` types/flags.
- Optional external libs/features:
  - `md5.h`, `sha1.h` for build IDs.
  - `jansson` for `--package-metadata` JSON validation.
  - platform-specific UUID generation on MinGW vs `/dev/urandom` elsewhere.

Integration role:
- Sits at the center of the linker pipeline between object ingestion and file emission.
- Consolidates target policy (`Target::*` hooks), user options (`parameters->options()`), and linker-script state into final section/segment topology.
- Produces metadata consumed later by symbol writing, relocation emission, debug-index generation, and binary-format rewriting.

Risks:
- Large amount of option-sensitive control flow; regressions can be subtle across ELF types, linker-script mode, incremental mode, and target-specific behavior.
- `segment_precedes` and `set_segment_offsets` encode ABI-sensitive ordering/alignment rules; mistakes here can break loaders or cause overlaps.
- Incremental update path is fragile: `Free_list`, fixed-layout reuse, “out of patch space”, and size-growth fallbacks must stay consistent.
- Many special-case name heuristics (`.ctors/.dtors`, `.text.*`, `.gnu.linkonce.*`, `.zdebug_*`, stab sections) are compatibility hacks; changes risk GNU ld divergence.
- Relaxation relies on save/restore of shallow-copied segment state and explicit reset of section/output-data state.

Study notes:
- Read in this order: `finalize` -> `relaxation_loop_body` -> `set_segment_offsets` -> `set_section_offsets` -> section-creation helpers.
- The main architectural split is:
  - map/filter input sections,
  - create/reuse output sections,
  - attach sections to segments,
  - assign offsets/addresses,
  - synthesize linker-created sections,
  - emit via task graph.
- The file contains both policy and mechanics; many invariants are enforced only with `gold_assert`/`gold_fatal`.
