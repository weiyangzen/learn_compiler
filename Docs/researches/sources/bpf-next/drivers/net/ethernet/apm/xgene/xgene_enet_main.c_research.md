# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_main.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_main.c`
- Purpose: main driver for the original X-Gene family, covering resource discovery, ring/buffer-pool creation, NAPI/IRQ, TX/RX data path, probe/remove, and mode-specific ops selection.
- Important symbols/config: `xgene_enet_probe`, `xgene_enet_init_hw`, `xgene_enet_create_desc_rings`, `xgene_enet_process_ring`, and the netdev ops; supports RGMII, SGMII, and XGMII with different MAC/port/ring ops.
- Dependencies/integration: orchestrates everything from `xgene_enet_hw.c`, CLE, ring2, SGMAC/XGMAC, phylib, ACPI/DT properties, and device-managed DMA memory.
- Risks/study notes: several lifetime-sensitive paths are worth audit, especially page-pool DMA bookkeeping, TX scatter-gather cleanup, and the ring-creation logic; `xgene_enet_refill_pagepool` fills `frag_page[]` but does not visibly populate `frag_dma_addr[]`, while teardown uses that array; TX extended-buffer DMA mappings are not obviously unmapped in the completion path.
