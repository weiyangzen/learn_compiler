# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-hif.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-hif.c`
MT2701 HIFSYS provider for USB PHY/PCIe clocks, implemented as `no_setclr_inv` gates over a shared status register and one reset bank. It depends on parents like `ethpll_500m_ck`, integrates via the generic simple probe/reset path, and the risk is again hardware-polarity sensitivity for always-on-ish infrastructure clocks.
