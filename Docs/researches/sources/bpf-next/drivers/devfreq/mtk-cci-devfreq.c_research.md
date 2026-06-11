# Research: sources/bpf-next/drivers/devfreq/mtk-cci-devfreq.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/mtk-cci-devfreq.c`
- MediaTek CCI devfreq driver: passive child of CPUFreq that maps CPU policy changes to CCI clock OPPs while managing one or two regulators with platform-specific voltage tracking constraints.
- Important symbols: `mtk_ccifreq_set_voltage()` enforces SRAM/PROC delta windows iteratively using `min_volt_shift` and `max_volt_shift`; `mtk_ccifreq_target()` raises voltage first when scaling up, temporarily reparents `cci_clk` to an intermediate source, retunes the PLL, then scales voltage down if possible; an OPP notifier reapplies voltage when the current OPP’s voltage is adjusted.
- Integration/risk notes: passive mode uses `CPUFREQ_PARENT_DEV`, so correct CPU opp tables and policies are prerequisites; rollback paths try to restore previous voltage and parent but hardware/clock errors mid-sequence remain sensitive; `devfreq_recommended_opp()` is called with `flags=1`, implicitly relying on numeric constant semantics instead of named flag.
