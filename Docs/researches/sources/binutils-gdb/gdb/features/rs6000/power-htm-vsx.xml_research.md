# Research: sources/binutils-gdb/gdb/features/rs6000/power-htm-vsx.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-vsx.xml`
Checkpointed upper VSX halves `cvs0h`-`cvs31h` for HTM, all 64-bit and non-save-restore. It models the non-overlapping VSX upper halves corresponding to live `power-vsx.xml` state. Risk is pairing: debugger code must combine these with checkpointed FPR/VMX state, not live registers.
