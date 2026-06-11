# Research: sources/bpf-next/drivers/net/ethernet/seeq/sgiseeq.c

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/seeq/sgiseeq.c`
Purpose: SGI Seeq8003 driver using HPC3 DMA rings, platform data, interrupt-driven RX/TX, timeout reset, and multicast-mode reprogramming.

- Important symbols/config: RX/TX ring sizes `SEEQ_{RX,TX}_BUFFERS=16`, `PKT_BUF_SZ=1584`, ring descriptor wrappers `sgiseeq_{rx,tx}_desc`, DMA sync helpers, `seeq_init_ring()`, `sgiseeq_rx()`, `sgiseeq_tx()`, and `sgiseeq_netdev_ops`.
- Dependencies: SGI-specific HPC3/Seeq register headers, platform data (`struct sgiseeq_platform_data`), DMA-mapping API, and Linux netdev core.
- Integration role: standalone SGI platform driver; it binds HPC DMA descriptors to the Seeq controller register model and exports a regular Ethernet netdev.
- Visible risks: TX mappings are created with `dma_map_single()` but never visibly unmapped on completion or close; `seeq_purge_ring()` frees SKBs without DMA unmapping outstanding RX/TX buffers; probe/open/tx paths do not check DMA mapping failures. Those are the main correctness issues visible in this slice.
- Study notes: the code deliberately models the hardware as a ring-based DMA NIC even though the underlying controller/HPC interface differs. Multicast/promiscuous changes force a full reset via `sgiseeq_reset()`.
