# Research: sources/bpf-next/drivers/net/ethernet/spacemit/k1_emac.h

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/spacemit/k1_emac.h`
Purpose: hardware ABI header for the K1 EMAC driver, defining APMU syscon bits, MAC/DMA register offsets, descriptor formats, and hardware statistics layout. Important symbols: register blocks like `DMA_*`/`MAC_*`, descriptor bitfields `RX_DESC_*` and `TX_DESC_*`, `struct emac_desc`, and the `union emac_hw_{tx,rx}_stats` arrays whose field order doubles as hardware counter index order. Dependencies/integration: consumed directly by `k1_emac.c`; its masks and struct layout define the MMIO and DMA descriptor contract with the hardware. Risks/study notes: counter unions rely on exact ordering and `u64` packing, descriptor address fields are only `u32`, and delay-line constants show the driver currently assumes `15.6 ps/step`.
