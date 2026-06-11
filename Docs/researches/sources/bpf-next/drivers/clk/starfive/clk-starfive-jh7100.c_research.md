# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7100.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7100.c`
- Purpose: main JH7100 clock generator driver.
- Important symbols/configuration: `jh7100_clk_data[]` is a large static clock topology; `jh7100_clk_get()` serves both table clocks and three synthetic PLL outputs; probe registers fixed-factor placeholders for PLL0/1/2 and then the table clocks.
- Dependencies/integration: ties together many external firmware clock names (`osc_sys`, `osc_aud`, GMAC refs) with internal clocks; built in via `builtin_platform_driver_probe()`.
- Risks/study notes: PLL outputs are modeled as fixed factors only in visible code, so no dynamic PLL reprogramming exists here; because parent links are assembled by index, table ordering is ABI-like.
