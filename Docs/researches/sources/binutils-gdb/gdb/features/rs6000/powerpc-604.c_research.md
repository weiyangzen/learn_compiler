# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-604.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-604.c`
Generated constructor for GDB’s PowerPC 604 target description; `initialize_tdesc_powerpc_604` allocates a description, builds `org.gnu.gdb.power.core`, `org.gnu.gdb.power.fpu`, `OEA`, and `604` feature blocks, then stores it in global `tdesc_powerpc_604`. Important details are fixed register numbers and widths, including classic 32-bit GPRs, 64-bit FPRs, OEA SPRs, and 604-specific `hid*`/PMU regs; dependencies are `osabi.h` and `target-descriptions.h`. Integration role is pure data registration for remote/native register layout matching; main risks are silent breakage from regnum/width drift and the lack of an explicit architecture setter in this file, so study it as a generated mapping, not hand-written logic.
