# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vfma1.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfma1.s`
Uses raw `.inst` words to distinguish legacy `vmla/vmls/vnmla/vnmls` encodings from newer `vfma/vfms/vfnma/vfnms` in both VFP and NEON, with EABI attributes enabling advanced SIMD and VFPv4. This is primarily an encoding/disassembly regression rather than a mnemonic-parser test.
