# Research: sources/bpf-next/drivers/clk/bcm/clk-iproc-asiu.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-iproc-asiu.c`
Purpose: shared iProc ASIU clock helper implementing simple gated divider clocks from two MMIO regions. Important symbols: `iproc_asiu`, `iproc_asiu_clk`, ops `iproc_asiu_clk_enable/disable/recalc_rate/determine_rate/set_rate`, and the public `iproc_asiu_setup()` constructor. Dependencies: caller-supplied `iproc_asiu_div` and `iproc_asiu_gate` arrays from SoC-specific files, OF `clock-output-names`, parent clock name lookup, and two resources mapped by `of_iomap`. Integration/risk/study notes: rate programming splits the divisor evenly into high/low halves and disables the divider entirely for parent-rate passthrough; the setup path owns manual allocation/unwind, so failures during registration must unwind mapped bases and earlier clocks correctly.
