# Research: sources/bpf-next/drivers/comedi/drivers/adl_pci9118.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adl_pci9118.c`
- Larger ADLink PCI-9118 family driver supporting DG/HG/HR variants, AI/AO/DI/DO, IRQ and DMA. Key pieces are board descriptors (`pci9118_boardinfo`), DMA state (`pci9118_dmabuf`, `pci9118_private`), AMCC S5933 bus-master helpers, chanlist/range validation, and the multi-mode AI engine (`ai_do` modes 1-4, `ai_add_front/back`, `ai_n_realscanlen`, sample-hold support).
- It integrates as a shared implementation for manual attach and PCI auto-attach, with BAR0 for AMCC and BAR2 for board I/O, plus 8254 pacer allocation and optional DMA double-buffering. Main risks are high complexity in DMA/EOS alignment and external trigger cases, board-type ambiguity because all variants share the same PCI ID, and hardware rule coupling: no mixed bipolar/unipolar or DIFF/SE inputs, plus odd scan lengths can force padding or fallback to interrupt mode.
