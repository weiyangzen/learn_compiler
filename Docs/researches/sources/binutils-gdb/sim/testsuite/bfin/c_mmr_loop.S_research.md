# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mmr_loop.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_loop.S`
Macro-heavy version of the interrupt-controller MMR test that also uses a hardware loop to bulk-read the EVT table into `DATA0`. Dependencies include `gen_int.inc`, `selfcheck.inc`, `std.inc`, and `mmrs.inc`, which provide symbolic addresses and helper macros like `LD32`. Its role is broader than `c_mmr_interr_ctl.s`: it checks MMR programming plus looped memory transfers from MMR space.
