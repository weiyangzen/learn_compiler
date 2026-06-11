# Research: sources/binutils-gdb/gas/subsegs.c

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/subsegs.c`
- Purpose: manage sections, subsections, frag chains (`frchainS`), and per-section metadata during assembly.
- Important symbols: global `frchain_now`; lifecycle `subsegs_begin` / `subsegs_end`; section switching via `subseg_change`, `subseg_set_rest`, `subseg_new`, `subseg_force_new`, `subseg_set`; helpers `section_symbol`, `seg_not_empty_p`.
- Dependencies: BFD section APIs, obstacks, frag allocation, global `now_seg`/`now_subseg`, and `segment_info_type`.
- Integration role: central allocator/router for fragment streams; also stores per-frchain CFI and ginsn side data (`frch_cfi_data`, `frch_ginsn_data`) used by SCFI and debug code.
- Risks: many invariants are enforced by `gas_assert`; subsection lookup is linear within a section; leak-cleanup path manually resets BFD userdata to avoid stale pointers for fuzzing.
- Study notes: `subseg_set_rest` is the only frchain constructor; subsection chains stay sorted by subsection number.
