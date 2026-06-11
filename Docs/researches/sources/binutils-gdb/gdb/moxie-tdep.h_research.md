# Research: sources/binutils-gdb/gdb/moxie-tdep.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/moxie-tdep.h`
- Purpose: minimal Moxie target header with register numbers and an empty tdep struct.
- Important symbols/config: `enum moxie_regnum`, aliases `RET1_REGNUM`, `ARG1_REGNUM`, `ARGN_REGNUM`, and `MOXIE_NUM_REGS`.
- Dependencies/integration: consumed by the main Moxie port for register typing, unwind, calling convention, and process-record logic.
- Risks/study notes: although `moxie_gdbarch_tdep` is currently empty, the enum numbering is foundational; ABI code assumes `$fp=0`, `$sp=1`, `$pc=16`, `$cc=17`.
