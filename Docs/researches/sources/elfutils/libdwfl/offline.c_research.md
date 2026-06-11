# Research: sources/elfutils/libdwfl/offline.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/offline.c`
- Purpose: support offline module reporting from ELF files or archives, including relocatable-address recovery for separate debuginfo.
- Important symbols/config: `dwfl_report_offline`, `dwfl_report_offline_memory`, `__libdwfl_report_offline`, `dwfl_offline_section_address`, `process_file`, `process_archive`.
- Dependencies: libelf kind detection and archive iteration, internal report/open helpers, relocation/addressing semantics from `libdwflP.h`.
- Integration role: offline analysis path parallel to live/core reporting; also underpins kernel archive handling (`debug.a`).
- Risks/study notes: archive members can become separate modules sharing a single underlying fd; relocatable section matching between main and debug ELF falls back to “same SHF_ALLOC order”, which is pragmatic but not a formal cross-file mapping.
