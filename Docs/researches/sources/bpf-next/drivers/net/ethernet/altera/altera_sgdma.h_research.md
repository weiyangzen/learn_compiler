# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_sgdma.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_sgdma.h`
- Public prototype header for the SGDMA backend.
- Important symbols: declarations mirroring the DMA backend API used by the main TSE driver.
- Dependencies: shared private and buffer structs supplied elsewhere.
- Integration role: lets the higher-level driver swap between SGDMA and mSGDMA implementations behind a common interface.
- Risks/study notes: declares `sgdma_status()` but this subset does not show an implementation, so that symbol likely exists in another file or is stale API surface.
