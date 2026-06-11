# Research: sources/bpf-next/drivers/clk/imx/clk-gate2.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-gate2.c`
Purpose: i.MX “gate2” implementation for two-bit CGR-style gates, with programmable enable value/mask and optional shared-count semantics. Exported constructor is `clk_hw_register_gate2()`.
Dependencies/integration: widely used by older i.MX SoC clock trees (`imx31`, `imx35`, etc.), synchronized by `imx_ccm_lock` from callers. The gate state is compared against `cgr_val/cgr_mask` rather than a single bit.
Risks/study notes: share-count underflow is only warned, not fatal. Because this is the base gate primitive for many SoC files, understanding its `cgr_val` encoding is important when reading those clock tables.
