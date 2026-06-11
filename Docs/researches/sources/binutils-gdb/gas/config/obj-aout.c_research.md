# Research: sources/binutils-gdb/gas/config/obj-aout.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-aout.c`
- Purpose: implements GAS object-format hooks and pseudo-ops for a.out output.
- Important symbols/configuration: `obj_aout_frob_symbol`, `obj_aout_frob_file_before_fix`, pseudo-op handlers `obj_aout_line`, `obj_aout_weak`, `obj_aout_type`, `aout_pop_insert`, and under `USE_EMULATIONS` the `aout_format_ops` table.
- Dependencies: heavy use of GAS/BFD symbol and section APIs (`symbol_get_bfdsym`, `aout_symbol`, `bfd_set_section_contents`, `exec_hdr`, `BSF_*`, `N_*` types). Pseudo parsing depends on input helpers like `get_symbol_name`, `expression`, `s_ignore`.
- Integration role: finalizes a.out symbol typing/flags, handles a.out-specific weak/type directives, and forces section VMAs/file extents before reloc processing.
- Risks/study notes: symbol handling mixes semantic validation with backend encoding, especially around set-members (`N_SET*`), indirects (`N_INDR`), warnings, and weak/common incompatibility. `aout_pseudo_table` contains duplicate `"line"`/`"ln"` entries with both real handlers and ignored COFF-debug variants; order matters in `pop_insert` interpretation and is worth checking in the dispatcher.
