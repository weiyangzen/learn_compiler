# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7981-apmixed.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-apmixed.c`
- Purpose: MT7981 PLL provider for `apmixedsys`.
- Important symbols/config: `plls[]` defines eight PLLs with 32-bit PCW fields and `clkxtal` parent; no gates or muxes are defined here.
- Dependencies/integration: Probe allocates clock data sized to `ARRAY_SIZE(plls)`, registers PLLs, and adds an OF provider via a builtin platform driver.
- Risks: On provider-registration failure the file frees clk data but does not explicitly unregister PLLs first because registration is not checked for errors; this assumes `mtk_clk_register_plls()` cannot partially succeed in a problematic way here.
- Study notes: Newer router SoCs split root PLLs cleanly from topckgen/infracfg.
