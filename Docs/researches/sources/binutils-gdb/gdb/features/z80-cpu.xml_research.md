# Research: sources/binutils-gdb/gdb/features/z80-cpu.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/z80-cpu.xml`
Z80 CPU fragment defining an `af_flags` flag type and the main register set including alternate shadow regs (`af'`, `bc'`, `de'`, `hl'`). Important configuration is that `pc` is modeled as a 32-bit `code_ptr` even though most registers are 16-bit, and `de`/`hl`/`sp`/`ix`/`iy` are typed as pointers. Integration role is the sole feature in the full Z80 target description. Risk is mostly semantic: alternate-register naming with apostrophes and the widened `pc` type may surprise consumers.
