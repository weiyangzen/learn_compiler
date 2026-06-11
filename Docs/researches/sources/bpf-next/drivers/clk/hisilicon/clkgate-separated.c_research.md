# Research: sources/bpf-next/drivers/clk/hisilicon/clkgate-separated.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clkgate-separated.c`
Purpose: custom gate clock for hardware that exposes distinct enable, disable, and status registers at fixed offsets. `struct clkgate_separated` and `hisi_register_clkgate_sep()` are the core API.
Dependencies/integration: registered via `hisi_clk_register_gate_sep()` and used heavily by HiSilicon SoC tables with `_gate_sep` arrays. It plugs into the generic clock framework with standard enable/disable/is_enabled ops.
Risks/study notes: `flags` is stored in the struct but not used by the ops, so any caller expecting extra semantics from `clk_gate_flags` will not get them here. The implementation performs a status read after writes, likely as a posted-write barrier.
