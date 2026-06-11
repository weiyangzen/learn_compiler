# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3-32drs.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3-32drs.s`
Dense ARM unified-syntax VFPv3 file stressing access to higher `d` registers (`d18+`, `d31`) and mixed conversion/load/store/arithmetic forms. It targets 32-double-register encoding paths; the main risk surface is register-number bit packing for high registers.
