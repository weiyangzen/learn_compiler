# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-mfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-mfg.c`
- Purpose: Minimal MT6795 GPU/mfg clock gate driver.
- Important symbols/config: `mfg_cg_regs` defines a simple set/clear/status register bank; `mfg_clks[]` exposes `baxi`, `bmem`, `bg3d`, and `b26m`.
- Dependencies/integration: Packaged as `mtk_clk_desc` and served through `mtk_clk_simple_probe` for compatible `"mediatek,mt6795-mfgcfg"`.
- Risks: Entire function is parent-name dependent (`axi_mfg_in_sel`, `mem_mfg_in_sel`, `mfg_sel`); this file does not validate that upstream muxes exist.
- Study notes: Representative of the simplest MTK per-domain style: register-bank description plus `mtk_clk_desc`.
