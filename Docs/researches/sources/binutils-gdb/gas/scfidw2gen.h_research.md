# Research: sources/binutils-gdb/gas/scfidw2gen.h

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/scfidw2gen.h`
- Purpose: declarations for SCFI-to-DWARF emission support.
- Important symbols: `scfi_pseudo_table`, `scfi_dot_cfi_startproc`, `scfi_dot_cfi_endproc`, `scfi_dot_cfi`.
- Dependencies: `as.h` and `dwarf2.h`.
- Integration role: lets parser/emitter code call the SCFI-specific start/endproc and generic CFI emission helpers.
- Risks: none visible beyond normal API coupling to assembler-global CFI state.
- Study notes: this header is purely glue-facing; SCFI state logic lives elsewhere.
