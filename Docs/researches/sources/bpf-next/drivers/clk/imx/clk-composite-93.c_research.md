# Research: sources/bpf-next/drivers/clk/imx/clk-composite-93.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-composite-93.c`
Purpose: i.MX93 composite root clock implementation with explicit busy polling, TrustZone/whitelist-based read-only fallback, and combined mux/divider/gate registration. `imx93_clk_composite_flags()` is the exported constructor.
Dependencies/integration: uses `imx_ccm_lock`, `readl_poll_timeout_atomic()`, and security/authentication metadata in adjacent registers (`AUTHEN_OFFSET`). SoC drivers pass a `domain_id` to decide whether software may control the slice.
Risks/study notes: authorization state changes behavior drastically: unauthorized domains get read-only mux/divider composites with no gate. Busy timeouts are logged but not fatal beyond returning errors to callers.
