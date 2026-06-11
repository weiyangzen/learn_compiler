# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-overlap.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-overlap.s`
Cross-syntax overlap test showing equivalent VFP and NEON spellings (`fmdrr` vs `vmov`, `fldd` vs `vldr`, `fstd` vs `vstr`, multi-register loads/stores, element moves). It ensures GAS/disassembly keep straight when an encoding has both VFP and NEON spellings and when only VFP syntax is representable.
