# Research: sources/bpf-next/drivers/cpufreq/kirkwood-cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/kirkwood-cpufreq.c`
- Purpose: very small cpufreq driver for Marvell Kirkwood that switches the CPU clock parent between `cpu_clk` and `ddr_clk`.
- Important symbols: global `priv` holds clocks, MMIO base, and device; `kirkwood_freq_table[]` has exactly two runtime-populated states; `CPU_SW_INT_BLK` blocks CPU interrupts during transition.
- Key logic: `kirkwood_cpufreq_target()` disables local IRQs, masks CPU switch interrupts in MMIO, re-parents `powersave_clk`, enters `cpu_do_idle()` while hardware performs the switch, then restores interrupt delivery.
- Dependencies/configuration: OF CPU node clock names `"cpu_clk"`, `"ddrclk"`, `"powersave"`; one platform MMIO resource; cpufreq generic frequency-table helpers.
- Integration role: platform driver probes hardware resources/clocks, fills the frequency table from actual clock rates, then registers the cpufreq driver.
- Risks: global singleton state assumes one instance/system-wide control; clock parent changes are not checked for errors; transition sequencing relies on hardware behavior during `cpu_do_idle()`.
- Study notes: the entire policy surface is effectively two frequencies. Review probe-time clock acquisition and cleanup paths before looking at the target callback.
