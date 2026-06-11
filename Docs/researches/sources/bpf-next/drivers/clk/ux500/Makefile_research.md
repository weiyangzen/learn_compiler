# Research: sources/bpf-next/drivers/clk/ux500/Makefile

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/Makefile`
Build manifest for Ux500 clocks. It always builds PRCC, PRCMU, sysctrl clock primitives, the PRCC reset controller, the U8500 DT clock definition file, and the ABX500 PMIC clock driver (`obj-y`). Integration note: this directory is structured as a small clock subsystem with reusable helpers (`clk-*.c`) and platform assembly files (`u8500_of_clk.c`, `abx500-clk.c`).
