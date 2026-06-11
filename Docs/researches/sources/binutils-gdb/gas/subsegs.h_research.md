# Research: sources/binutils-gdb/gas/subsegs.h

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/subsegs.h`
- Purpose: declarations and data structures for subsection/frag-chain management.
- Important symbols: `struct frchain`, `frchain_now`, `segment_info_type`, `seg_info(sec)` macro, `section_symbol`.
- Dependencies: `obstack.h`; forward declarations of CFI and ginsn side-data structs.
- Integration role: defines where per-subsection fixups, frags, CFI data, ginsn data, and per-section debug state live.
- Risks: several bitfields/unions are shared by unrelated subsystems (`stab_string_size`, ELF data pointer), so consumers must respect context.
- Study notes: `segment_info_type` is the main per-BFD-section extension object attached through `bfd_section_userdata`.
