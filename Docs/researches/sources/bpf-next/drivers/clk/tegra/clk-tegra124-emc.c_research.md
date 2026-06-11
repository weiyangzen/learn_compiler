# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra124-emc.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra124-emc.c`
- Purpose: Tegra124 EMC clock driver that switches among pre-described EMC timings while coordinating with the external memory controller.
- Important symbols/configuration: `CLK_SOURCE_EMC` bitfield macros, parent name list `emc_parent_clk_names[]`, source-class mapping `emc_parent_clk_sources[]`, `struct emc_timing`, and `struct tegra_clk_emc`.
- Core behavior: `determine_rate()` selects a timing entry for the current RAM code, rounding upward if possible; `set_rate()` finds the matching timing and may route through a “backup timing” if parent source class stays the same but parent rate changes; `emc_set_timing()` changes parent rate, enables parent, calls `prepare_timing_change()`, writes CAR mux/divider, calls `complete_timing_change()`, reparents the CCF clock, and disables the previous parent.
- Dependencies/integration: consumes timing tables from DT child nodes (`clock-frequency`, `nvidia,parent-clock-frequency`, `emc-parent`, `nvidia,ram-code`) and callbacks supplied later by the external EMC driver via `tegra124_clk_set_emc_callbacks()`.
- Risks: this clock cannot function fully until the external EMC driver supplies callbacks; timing data is RAM-code-specific and only sorted per RAM-code block; backup-timing selection assumes another timing exists with a different source class.
- Study notes: unlike simple divider clocks, EMC rate changes are coordinated memory-timing transitions. The file bridges the clock framework with memory-controller timing management.
