# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.c`
- Purpose: VF receive-queue lifecycle and NAPI data path: queue setup/teardown, initial buffer population, refill, doorbell init, hardware packet-count polling, and skb construction from DMA pages.
- Important symbols/flow: `octep_vf_setup_oq*`, `octep_vf_free_oq*`, `octep_vf_oq_fill_ring_buffers`, `octep_vf_oq_refill`, `octep_vf_oq_check_hw_for_pkts`, `__octep_vf_oq_process_rx`, `octep_vf_oq_process_rx`. Rx length comes from `struct octep_vf_oq_resp_hw`, optional extended metadata from `struct octep_vf_oq_resp_hw_ext`, and checksum offload is applied via `OCTEP_VF_RX_CSUM_VERIFIED`.
- Dependencies/integration/risk: depends on queue geometry from `octep_vf_config.h`, device/hw ops from `octep_vf_main.h`, Linux DMA/page/NAPI/SKB APIs, and MMIO queue registers already mapped into `pkts_sent_reg`/`pkts_credit_reg`. Risks: partial refill/allocation failures leave throughput degraded but not fatal; multi-buffer receive handling is subtle; packet counter rollover/reset logic is hardware-coupled; correctness relies on matching firmware header format and `fw_info.rx_ol_flags`.
