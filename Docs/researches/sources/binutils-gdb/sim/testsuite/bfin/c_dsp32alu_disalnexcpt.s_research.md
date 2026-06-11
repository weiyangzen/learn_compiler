# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_disalnexcpt.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_disalnexcpt.s`
Purpose: verifies `DISALGNEXCPT` behavior by performing misaligned word loads through incrementing and decrementing `I*` pointers into packed `.data` tables. Symbols/config: uses `loadsym`, `P0 += 1`, `I0`-`I3`, post-increment/decrement memory forms `[I++]`/`[I--]`, and large in-file data sections `DATA1`-`DATA6`. Dependencies/integration: this is both an instruction test and a memory-subsystem regression for misalignment handling. Risks/study notes: the embedded data tables are part of the oracle; any loader, endianness, or misalignment bug will surface as wrong assembled words.
