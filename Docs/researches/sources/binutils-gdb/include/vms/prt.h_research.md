# Research: sources/binutils-gdb/include/vms/prt.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/prt.h`
- Purpose: enumerates VMS protection encodings.
- Important symbols: `PRT__C_*` maps small integers to access policies from `NA` through combinations like `URKW` and `UR`.
- Integration role: intended for fields such as `vms_eicp.newprt`, though no direct include ties them together.
- Risks/study notes: values are ordinal constants, not bitmasks; treating them as flags would be wrong.
