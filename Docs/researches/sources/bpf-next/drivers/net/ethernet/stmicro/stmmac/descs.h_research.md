# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/descs.h

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/descs.h`
Purpose: descriptor ABI definitions for normal, enhanced, and extended DWMAC descriptors. Important symbols: RX/TX bit masks (`RDES*`, `TDES*`, `ERDES*`, `ETDES*`), `struct dma_desc`, `struct dma_extended_desc`, `struct dma_edesc`, and checksum control `TX_CIC_FULL`. Dependencies/integration: used by descriptor prep/parsing code across the stmmac core and mode helpers; these definitions directly mirror DMA-owned memory layout. Risks/study notes: ownership/status bits differ between descriptor generations; endianness is explicit through `__le32`, so all writers/readers must use CPU<->LE helpers consistently.
