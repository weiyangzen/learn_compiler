# Research: sources/binutils-gdb/gdb/solib-aix.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-aix.c`
- Purpose: AIX shared-library support implementing `solib_ops`, including loader-list parsing, section relocation, archive-member opening, and TOC lookup.
- Main implementation type is `aix_solib_ops : solib_ops`; its factory is `make_aix_solib_ops`.
- Loader metadata is modeled by `lm_info_aix` with filename/member name and relocated `.text`/`.data` addresses/sizes; per-inferior cache lives in `solib_aix_inferior_data` keyed by `registry<inferior>::key`.
- Shared-library discovery comes from `TARGET_OBJECT_LIBRARIES_AIX`, expected as XML; `solib_aix_parse_libraries` parses `<library-list-aix>` if Expat is enabled, otherwise a dummy implementation warns once and returns empty.
- Relocation logic is AIX/XCOFF-specific: `relocate_section_addresses` adjusts `.text`, `.data`, and `.bss`; `.bss` uses `.data` relocation plus `solib_aix_bss_data_overlap` to compensate for linker-produced overlap anomalies.
- `create_inferior_hook` relocates the main executable using the first loader entry; `current_sos` skips that first entry and synthesizes names like `"/lib/libc.a(shr.o)"`.
- `bfd_open` handles the AIX archive-member naming convention by splitting `archive(member)`, resolving sysroot-aware path via `solib_find`, opening the archive, then selecting the member BFD.
- `solib_aix_get_toc_value` computes TOC addresses from the `.data` section plus `xcoff_get_toc_offset`, which is ABI-relevant for Power/AIX code.
- Observer integration: `solib_aix_normal_stop_observer` clears cached loader info after each resume/stop because the loader list may have changed.
- Risks: heavy dependence on target XML quality and XCOFF/AIX loader conventions; malformed archive-member names or missing XML support degrade functionality significantly.
- Study notes: the most important concepts are “main executable is stored as library_list[0]” and “AIX shared objects are often archive members, not plain `.so` files”.
