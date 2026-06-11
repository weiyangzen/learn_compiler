# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6797-img.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-img.c`
- Purpose: MT6797 image subsystem gate driver.
- Important symbols/config: `img_clks[]` covers `fdvt`, `dpe`, `dip`, and `larb6`, all clocked from `mm_sel`.
- Dependencies/integration: Standard simple descriptor matched on `"mediatek,mt6797-imgsys"`.
- Risks: Very small domain file, so any missing block likely lives elsewhere; do not assume this is the full imaging clock topology.
- Study notes: Illustrates the old MT6797 split where MM and IMG are separate providers.
