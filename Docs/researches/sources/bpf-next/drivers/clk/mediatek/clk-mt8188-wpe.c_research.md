# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-wpe.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-wpe.c`
Purpose: warp-engine clock provider covering top-level WPESYS and VPP0-local WPE clocks. Important symbols: `wpe_top_cg_regs` and `wpe_vpp0_*_cg_regs` all using `no_setclr_inv` ops, two descriptors selected by compatible. Dependencies/integration: DT compatibles `mediatek,mt8188-wpesys` and `...-vpp0`, parents split between `top_wpe_vpp` and `top_img`, simple probe/remove. Risks/study notes: identical set/clr/sta offsets mean direct register bit semantics; parent split indicates separate control of system ingress and internal engines.
