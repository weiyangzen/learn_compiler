# Research: sources/binutils-gdb/gas/scfidw2gen.c

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/scfidw2gen.c`
- Purpose: parser/emitter glue for synthesized CFI mode; handles allowed `.cfi_*` pseudos and ignores most user-authored CFI directives when `flag_synth_cfi` is active.
- Important symbols: `scfi_pseudo_table`, `dot_scfi_ignore`, `scfi_process_cfi_label`, `scfi_process_cfi_signal_frame`, `scfi_dot_cfi_startproc`, `scfi_dot_cfi_endproc`, `scfi_dot_cfi`.
- Dependencies: DWARF/CFI helpers like `cfi_new_fde`, `cfi_add_CFA_*`, `cfi_add_label`, target hooks `tc_cfi_*`, and ginsn phantom creation via `ginsn_new_phantom`.
- Integration role: converts SCFI-generated ops into the existing CFI machinery and registers the pseudo-op table used during assembly parsing.
- Risks: deliberately ignores most manual CFI directives and warns only once; a mixed manual/synthesized CFI input can silently lose intended directives except for supported exceptions.
- Study notes: `CFI_label` and `CFI_signal_frame` are preserved by materializing phantom ginsns so they fit the same later emission pass.
