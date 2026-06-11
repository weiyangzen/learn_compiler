# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6797-venc.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-venc.c`
- Purpose: MT6797 video encoder gate driver.
- Important symbols/config: `venc_clks[]` exports four simple gates; first is parented by `mm_sel`, others by `venc_sel`.
- Dependencies/integration: Simple OF-matched provider.
- Risks: Mixed parentage inside one register bank means not all gates share the same frequency domain.
- Study notes: Useful contrast with MT6795 where all venc gates used `venc_sel`.
