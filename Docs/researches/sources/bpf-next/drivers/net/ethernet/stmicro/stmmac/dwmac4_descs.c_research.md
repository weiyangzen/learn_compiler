# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.c`
- Descriptor-ops implementation for databook 4.xx: decodes TX/RX writeback status, VLAN/tag/timestamp fields, prepares normal and TSO TX descriptors, initializes RX/TX descriptors, sets owners and interrupt bits, programs context descriptors (MSS, VLAN, TBS), and exposes ring display helpers.
- Integration is through `dwmac4_desc_ops` and `dwmac4_ring_mode_ops`; this file is the concrete ABI between software and DMA descriptor format. Risks/study notes: correctness depends on endianness-safe bit handling and the `dma_wmb()` before setting OWN on first TX descriptors; RX timestamp extraction polls up to 10 times before returning busy.
