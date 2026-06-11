# Research: sources/binutils-gdb/gdb/objfiles.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/objfiles.c`
Purpose: owns objfile creation/destruction, per-program-space section-map maintenance, per-BFD shared storage setup, relocation/rebasing, and address-to-section lookup. Important symbols: `objfile_pspace_info`, `objfiles_pspace_data`, `objfiles_bfd_data`, `set_objfile_per_bfd`, `objfile::make`, `objfile::~objfile`, `objfile_relocate`, `find_pc_section`, `objfile_purge_solibs`, and filtering helpers for separate-debuginfo/overlapping sections. Dependencies/integration: ties together BFD, program spaces, breakpoints, exec memory mapping, observer notifications (`free_objfile`), compunit relocation, and section queries used broadly in symbolization/unwinding. Risks/study notes: section-map correctness is central and stateful (`new_objfiles_available`, `section_map_dirty`, `inhibit_updates`); relocation must keep main and separate-debug objfiles aligned by section name, not raw index; destructor side effects are wide and easy to break.
