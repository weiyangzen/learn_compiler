# Research: sources/bpf-next/drivers/dma/ti/k3-udma-glue.c

Source group: `group-001274-3d53fee17b98`
Grouped report: `Docs/researches/groups/group-001274-3d53fee17b98_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-udma-glue.c`
- Purpose: higher-level “glue” API over K3 UDMA/PKTDMA resources for client drivers that want explicit TX/RX channel, flow, ring, and PSI-L control without using the generic dmaengine path.
- Important symbols: `k3_udma_glue_common`, `k3_udma_glue_tx_channel`, `k3_udma_glue_rx_channel`, `k3_udma_glue_rx_flow`; request/release/enable/disable/tdown/reset helpers for TX and RX; address conversion helpers `*_dma_to_cppi5_addr()` and `*_cppi5_to_dma_addr()`.
- Configuration path: parses DT `dmas`/`dma-names`, validates thread direction against `K3_PSIL_DST_THREAD_ID_OFFSET`, looks up endpoint policy via `psil_get_ep_config()`, derives descriptor size with `cppi5_hdesc_calc_size()`, and programs TI-SCI UDMAP channel/flow state plus ringacc rings.
- Dependencies: exported low-level `xudma_*` helpers from the core driver, TI SCI RM ops, K3 ringacc, PSI-L endpoint metadata, CPPI5 descriptor helpers, and Linux device/OF/DMA APIs.
- Integration role: sits between peripheral drivers and the core UDMA implementation. It allocates raw channels/rflows/rings, exposes IRQ numbers, creates per-channel `struct device` objects for special coherent DMA handling, and supports both local RX channels and “remote RX” flows controlled by another CPU core.
- Risks: many APIs trust caller-owned `flow_idx`/`flow_num` after init-time checks; some getters return `u32` but use `-EINVAL` on bad input; RX channel config has a known TODO around `rxcq_qnum`; teardown/reset sequencing is hardware-sensitive and split across rings, PSI-L pairing, and TI-SCI state.
- Study notes: TX path is ring push/pop plus completion ring accounting via `free_pkts`; RX path is more complex because it can allocate GP flows, optionally share one FDQ across flows, and support deferred enable/disable for remote flows. ASEL 14/15 is treated specially by routing DMA through the synthetic channel device.
