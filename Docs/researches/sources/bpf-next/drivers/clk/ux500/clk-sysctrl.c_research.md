# Research: sources/bpf-next/drivers/clk/ux500/clk-sysctrl.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/clk-sysctrl.c`
Implements AB8500 sysctrl-backed gate/fixed-rate/parent-switch clocks. `struct clk_sysctrl` stores per-parent register triplets (`reg_sel`, `reg_mask`, `reg_bits`), fixed rate, enable delay, and cached parent index. `clk_sysctrl_prepare()` sets the enable bits and optionally sleeps, `clk_sysctrl_unprepare()` clears them, and `clk_sysctrl_set_parent()` performs a best-effort transactional switch by clearing old bits and restoring them on failure. Dependencies are AB8500 sysctrl MFD calls and devm-managed clk registration. Risks/study notes: parent index starts at 0 without reading hardware, fixed-rate clocks ignore `parent_rate`, and only up to four parents are supported.
