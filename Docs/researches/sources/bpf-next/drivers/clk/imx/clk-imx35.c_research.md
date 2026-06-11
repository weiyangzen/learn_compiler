# Research: sources/bpf-next/drivers/clk/imx/clk-imx35.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx35.c`
Purpose: i.MX35 clock tree with more complex derived ARM/AHB/HSP relationships based on a consumer selection table and runtime arm-rate-dependent HSP divisors. It then builds peripheral mux/divider chains and many `gate2` gates.
Dependencies/integration: uses direct `ioremap()` of a fixed CCM base rather than DT mapping inside `_mx35_clocks_init()`, then exposes the resulting tree through DT in `mx35_clocks_init_dt()`. It also enables several clocks needed for boot and subsystem access.
Risks/study notes: the `clk_consumer` and `hsp_div_*` tables encode hardware-specific derivation rules; illegal selector values only log errors and fall back heuristically. This file mixes platform policy with topology more than most others, so it is both clock tree and boot quirk code.
