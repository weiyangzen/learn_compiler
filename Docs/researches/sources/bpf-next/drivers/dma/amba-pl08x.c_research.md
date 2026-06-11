# Research: sources/bpf-next/drivers/dma/amba-pl08x.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amba-pl08x.c`
- Purpose: large multi-variant AMBA DMAengine driver for PL080/PL081/PL080S/Nomadik/FTDMAC020; major pieces are virtual-vs-physical channel management, mux acquisition/release, LLI construction in `pl08x_fill_llis_for_desc()`, IRQ completion, and DT/platform probe logic.
- Dependencies/integration: built on AMBA, `virt-dma`, DMA pools, optional OF DMA translation, and optional debugfs; exposes memcpy plus slave/cyclic DMA depending on variant capability. Risks/study notes: this file is state-machine heavy and lock-sensitive, has several busy-wait hardware loops, hard limits transfers to `MAX_NUM_TSFR_LLIS`, and the visible `pl08x_free_virtual_channels()` only frees `chan` itself, so the separately allocated memcpy `chan->cd` and `chan->name` are worth auditing for leaks.
