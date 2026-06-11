# Research: sources/binutils-gdb/gdb/solib-target.c

Source group: `group-000355-1d214519c121`
Grouped report: `Docs/researches/groups/group-000355-1d214519c121_research.md`

## `sources/binutils-gdb/gdb/solib-target.c`

- Purpose: alternate solib backend for targets that directly report shared libraries via XML rather than exposing SVR4 runtime linker internals.
- Important symbols/configuration:
  - `lm_info_target`: per-library relocation data, storing either `segment_bases` or `section_bases`, plus computed `offsets`.
  - XML parser callbacks: `library_list_start_library`, `library_list_start_segment`, `library_list_start_section`, `library_list_end_library`.
  - `solib_target_parse_libraries`: parses `TARGET_OBJECT_LIBRARIES` XML into `target_library` records.
  - `target_solib_ops::current_sos`: fetches target library XML and constructs `solib` objects.
  - `target_solib_ops::relocate_section_addresses`: computes per-section relocation from section or segment bases and populates `addr_low/addr_high`.
- Dependencies:
  - Target XML transfer (`target_read_stralloc`, `TARGET_OBJECT_LIBRARIES`), Expat-backed XML support when available.
  - BFD section/segment metadata and `symfile_segment_data`.
  - Generic solib/object-file framework from `solib.h`.
- Integration role:
  - Provides a non-SVR4 solib path for stubs/targets that can fully describe mapped libraries themselves.
  - Supplies relocation information directly to the generic `solib.c` mapping/symbol-loading flow.
- Risks:
  - XML must provide either segments or sections, not both; malformed input is rejected.
  - Section-base handling assumes ALLOC section count matches target data.
  - Segment-base handling depends on `symfile_map_offsets_to_segments`; failures only warn and may leave incomplete address ranges.
  - No runtime-linker address range is known, so `in_dynsym_resolve_code` only recognizes PLT.
- Study notes:
  - This file is much simpler than `solib-svr4.c` because it delegates discovery to the target protocol.
  - The main subtlety is relocation math and converting XML-supplied bases into per-section offsets.
