# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hix5hd2.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hix5hd2.c`
Purpose: Hix5HD2 clock driver combining fixed clocks, muxes, simple gates, and a custom “complex clock” type for Ethernet/SATA/USB blocks that require coordinated ctrl/phy register sequencing. Core custom logic lives in `clk_ether_*`, `clk_complex_*`, and `hix5hd2_clk_register_complex()`.
Dependencies/integration: uses shared HiSilicon helpers for standard clocks and registers custom clocks manually with `clk_register()`. OF integration is early via `CLK_OF_DECLARE`.
Risks/study notes: the complex clocks embed hardware bring-up/reset timing via `mdelay()`, so sequencing bugs here are high impact. Memory management is mixed: standard helpers use managed/shared patterns elsewhere, but complex clocks allocate with `kzalloc_obj` and never expose unregister paths in this file.
