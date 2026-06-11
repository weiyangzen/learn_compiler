# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_main.c

Source group: `group-002517-784e8a5412df`
Grouped report: `Docs/researches/groups/group-002517-784e8a5412df_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_main.c`

- Purpose: primary Intel `igc` PCI Ethernet driver body. It binds PCI IDs to the adapter, exposes `net_device_ops`, manages queue/ring lifecycle, interrupt setup, RX/TX fast paths, XDP/AF_XDP, TSN/PTP integration, suspend/resume, and PCI error recovery.
- Important entry points and structure:
  - PCI lifecycle: `igc_probe`, `igc_remove`, `igc_shutdown`, `igc_resume`, `igc_runtime_suspend`, `igc_io_error_detected`/`igc_io_slot_reset`/`igc_io_resume`.
  - Netdev lifecycle: `igc_open`/`__igc_open`, `igc_close`/`__igc_close`, `igc_up`, `igc_down`, `igc_change_mtu`, `igc_set_mac`, `igc_set_features`, `igc_get_stats64`.
  - HW bring-up: `igc_reset`, `igc_configure`, `igc_setup_rctl`, `igc_setup_tctl`, `igc_setup_mrqc`, `igc_configure_rx_ring`, `igc_configure_tx_ring`.
  - Queue/vector allocation: `igc_init_interrupt_scheme`, `igc_set_interrupt_capability`, `igc_alloc_q_vectors`, `igc_assign_vector`, `igc_configure_msix`.
- RX/TX datapath:
  - TX uses descriptor rings with per-buffer type tagging: `IGC_TX_BUFFER_TYPE_SKB`, `XDP`, `XSK`. Key helpers: `igc_xmit_frame_ring`, `igc_tso`, `igc_tx_csum`, `igc_tx_map`, `igc_clean_tx_irq`.
  - RX has two distinct paths: page-shared SKB build/copy path (`igc_clean_rx_irq`) and AF_XDP zero-copy path (`igc_clean_rx_irq_zc`).
  - Memory ordering is explicit and important: `wmb`, `dma_rmb`, `smp_mb`, `smp_rmb` appear around descriptor ownership transitions.
- XDP/AF_XDP integration:
  - Program attach/setup via `igc_bpf`, `igc_xdp_set_prog`, `igc_xdp_setup_pool`.
  - XDP actions are handled in `__igc_xdp_run_prog`; results are encoded as `IGC_XDP_*`.
  - AF_XDP zero-copy uses `xsk_buff_pool`, `igc_alloc_rx_buffers_zc`, `igc_xdp_xmit_zc`, `igc_xsk_wakeup`, and exposes TX metadata ops via `igc_xsk_tx_metadata_ops`.
  - Driver also exposes XDP metadata callbacks (`igc_xdp_metadata_ops`) for RX hash/timestamp.
- TSN/PTP and traffic-control role:
  - TSN/Qbv/ETF/CBS/MQPRIO are wired through `ndo_setup_tc` and helpers like `igc_tsn_enable_qbv_scheduling`, `igc_tsn_enable_launchtime`, `igc_tsn_enable_cbs`, `igc_tsn_enable_mqprio`.
  - Launch-time support threads through TX context descriptors and optional empty-frame insertion (`igc_tx_launchtime`, `igc_insert_empty_frame`).
  - PTP timestamps affect both SKB and XSK paths; locks like `ptp_tx_lock` guard scarce hardware timestamp registers.
- Filtering and classification:
  - Implements MAC, VLAN priority, ethertype, and flex/NFC rule programming in hardware.
  - Rule bookkeeping is software-managed via `adapter->nfc_rule_list` with hardware enable/disable helpers such as `igc_add_mac_filter`, `igc_add_etype_filter`, `igc_add_flex_filter`, `igc_enable_nfc_rule`.
- Dependencies visible here:
  - Core kernel networking (`net_device`, NAPI, GRO, ethtool, VLAN, skb helpers).
  - PCI/MSI/MSI-X, PM runtime, timer/workqueue APIs.
  - BPF/XDP/AF_XDP (`bpf_prog_run_xdp`, `xdp_do_redirect`, `xsk_*`).
  - Internal driver modules via `igc.h`, `igc_hw.h`, `igc_tsn.h`, `igc_xdp.h`; many hardware-specific operations are delegated through `hw->mac.ops`, `hw->phy.ops`, and external helpers such as `igc_ptp_*`, `igc_tsn_offload_apply`, `igc_fpe_*`.
- Risks and sharp edges:
  - Ring state is highly stateful; bugs in `next_to_use/clean/alloc` handling or cleanup ordering would corrupt DMA ownership.
  - Multiple concurrent domains interact: NAPI, IRQ, workqueues, timers, runtime PM, reset paths, XDP TX locks, and TSN gate state.
  - MSI-X fallback path in `igc_request_irq` reinitializes queues/resources mid-open; this is easy to regress.
  - TSN schedule validation is intentionally restrictive for i225 and depends on exact timing semantics; visible comments document hardware limitations.
  - `igc_set_features` mutates `netdev->features` directly before reset/reinit; feature transitions and NFC rule flushing are tightly coupled.
- Study notes:
  - Read this file by subsystem, not linearly: probe/init, ring alloc/config, TX path, RX path, IRQ/NAPI, filters, TSN/PTP, PM/error recovery.
  - The most ABI/hardware-relevant logic is descriptor programming, register sequencing, interrupt vector mapping, and offload metadata encoding.
