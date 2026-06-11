# Research: sources/binutils-gdb/include/sim/sim-aarch64.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-aarch64.h`
- Purpose: register-number contract between the AArch64 simulator and GDB.
- Important symbols: `enum sim_aarch64_regnum` for `R0`-`R15`, `SP`, `PC`, and `SIM_AARCH64_NUM_REGS`.
- Integration role: both simulator register fetch/store code and GDB must share this numbering exactly.
- Risks/study notes: only a minimal register subset is exposed here; any wider architectural state must be handled elsewhere.
