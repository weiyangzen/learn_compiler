# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_fdma.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_fdma.c`
- Purpose: FDMA-based RX/TX datapath for Ocelot, including descriptor-ring management, NAPI polling, IRQ handling, DMA buffer lifecycle, and frame injection/extraction.
- Important symbols/config: static key `ocelot_fdma_enabled` selects FDMA xmit path; rings use `next_to_use/clean/alloc`; descriptors are `struct ocelot_fdma_dcb`; RX builds skbs from half-page buffers and reuses page halves when possible.
- Dependencies/integration: uses regmap access to FDMA target registers, DMA APIs, NAPI, `ocelot_ifh_set_basic`, `ocelot_xfh_get_*`, `ocelot_ptp_rx_timestamp`, and `ocelot_net.c` for netdev integration/start_xmit selection.
- Behavior: RX poll drains completed DCBs, reconstructs multi-fragment packets via `SOF/EOF`, hands them to `netif_receive_skb`, replenishes buffers, and restarts the RX channel if FDMA stopped on a NULL LLP; TX maps skb data, chains DCBs, cleans completed packets from NAPI, and wakes stopped netdev queues.
- Risks/study notes: `ocelot_fdma_rings_alloc()` replenishes RX using `ocelot_fdma_tx_ring_free(fdma)` rather than RX free space, which looks like a visible size mismatch; `ocelot_fdma_tx_dcb_set_skb()` programs `OCELOT_FDMA_RX_SIZE` into `datal` before patching actual `BLOCKL`, so descriptor length semantics are worth checking; `ocelot_fdma_receive_skb()` rejects `src_port >= num_phys_ports`, making CPU/internal-source frames non-deliverable by this path.
