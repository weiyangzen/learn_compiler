# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr.c`
Purpose: bitfield exerciser for the AArch64 FPMR register. Important symbols: enums `FPM_FORMAT`/`FPM_OVERFLOW`, `set_fpmr`, helpers `modify_src1_fmt`, `modify_src2_fmt`, `modify_dst_fmt`, `modify_osm`, `modify_osc`, `modify_lscale`, `modify_nscale`, `modify_lscale2`, and sequential stop comments in `main`; dependency is raw AArch64 `msr fpmr` encoding. Integration/risk/study: this gives GDB known intermediate FPMR values for field decoding; main study note is the exact bit slicing implemented by the helper functions.
