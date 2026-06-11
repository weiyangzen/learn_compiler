# Research: sources/bpf-next/drivers/clk/imx/clk-gate-93.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-gate-93.c`
Purpose: i.MX93 LPCG/root gate implementation with low-power-mode programming, authorization-based read-only fallback, and optional shared reference counting. Main API is `imx93_clk_gate()`.
Dependencies/integration: depends on `AUTHEN_OFFSET` policy bits, `imx_ccm_lock`, and optional `share_count` storage supplied by higher-level SoC code. It uses `CLK_OPS_PARENT_ENABLE` plus `CLK_SET_RATE_PARENT`.
Risks/study notes: gate control may write either direct mode or low-power mode registers depending on `CPULPM_EN`, so debugging requires knowing the clock slice’s operating mode. Unauthorized domains silently get read-only clocks, which changes failure mode from runtime errors to immutable topology.
