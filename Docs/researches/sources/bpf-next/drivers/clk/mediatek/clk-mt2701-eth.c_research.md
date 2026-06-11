# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-eth.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-eth.c`
MT2701 Ethernet clock/reset provider using a single status register (`eth_cg_regs.sta_ofs = 0x30`) and `no_setclr_inv` gate ops. It exposes a reset bank at `0x34` via `mtk_clk_rst_desc`, integrates through the generic simple probe path, and depends on top-level parents such as `ethif_sel` and `ethpll_500m_ck`; main risk is reliance on direct status-bit toggling with inverted semantics.
