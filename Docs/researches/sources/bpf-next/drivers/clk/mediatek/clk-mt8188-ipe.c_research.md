# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-ipe.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-ipe.c`
Purpose: Image Processing Engine gate/reset provider. Important symbols: `ipe_cg_regs`, `GATE_IPE`, `ipe_sys_rst_desc` with simple reset at `0xC`, and five functional gates including `ipesys_top` and `ipe_smi_larb12`. Dependencies/integration: DT compatible `mediatek,mt8188-ipesys`, parent `top_ipe`, simple probe/remove. Risks/study notes: like other small providers, data-table accuracy dominates; reset coverage is only for SMI larb 12.
