# Research: sources/bpf-next/drivers/net/ethernet/arc/emac.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/arc/emac.h`
Purpose/symbols: Shared ARC EMAC hardware definitions: register indices/bit masks, descriptor/ring sizing, private driver state, MDIO bus reset data, and inline register access helpers.
Dependencies/integration: Included by EMAC core and MDIO/glue files; centralizes both MMIO register layout and in-memory ring/driver-private structures.
Risks/study notes: Descriptor `data` is `dma_addr_t`, but visible TX/RX code programs it via 32-bit `cpu_to_le32()` paths, so the driver visibly assumes 32-bit DMA-addressable hardware despite the wider type.
