# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_main.c

Source group: `group-002484-54edfbd4f617`
Grouped report: `Docs/researches/groups/group-002484-54edfbd4f617_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_main.c`
- Purpose: core module entry/exit plus hot-path data plane logic for Rx, Tx, NAPI polling, queue/vector allocation, MSI-X sizing, RSS/QoS queue layout, and interrupt moderation tuning.
- Important symbols/configuration: `fm10k_init_module`/`fm10k_exit_module` create a driver-global workqueue and register/unregister the PCI driver; Rx path centers on `fm10k_alloc_rx_buffers`, `fm10k_fetch_rx_buffer`, `fm10k_clean_rx_irq`; Tx path centers on `fm10k_tso`, `fm10k_tx_csum`, `fm10k_tx_map`, `fm10k_xmit_frame_ring`, `fm10k_clean_tx_irq`; queueing is derived by `fm10k_set_num_queues`, `fm10k_alloc_q_vectors`, `fm10k_init_msix_capability`, `fm10k_init_reta`.
- Dependencies: heavy use of Linux netdev/NAPI/DMA/page APIs, MSI-X PCI helpers, `macvlan` integration, and driver-local register/descriptor macros and structs from `fm10k.h`; tunnel offload eligibility depends on VXLAN/NVGRE parsing helpers and `FM10K_TUNNEL_HEADER_LENGTH`.
- Integration role: this is the driver execution core that turns descriptor rings into skb traffic, maps netdev queues to hardware queues/vectors, updates per-ring stats, and exposes reset/hang detection signals consumed by the broader PCI/service logic.
- Risks and study notes: correctness depends on many ordering points (`wmb`, `dma_rmb`, `smp_rmb`, `smp_mb`) and ring index discipline; Rx page reuse logic differs by `PAGE_SIZE`; unsupported tunnel TSO dynamically clears `NETIF_F_GSO_UDP_TUNNEL`; queue/vector allocation and RETA bounds handling are worth tracing alongside register programming in `fm10k_pci.c`.
