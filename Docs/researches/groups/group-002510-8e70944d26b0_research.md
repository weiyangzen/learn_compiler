## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ethtool.c`
- Purpose: implements `ethtool_ops` for IDPF netdevices: flow steering (`rxnfc`), RSS hash/LUT management, channel/ring sizing, stats export, interrupt coalescing, link settings, and timestamp capability reporting.
- Important symbols: `idpf_add_flow_steer`/`idpf_del_flow_steer` translate ethtool flow specs into `virtchnl2_flow_rule_add_del`; `idpf_get_rxfh`/`idpf_set_rxfh` expose cached RSS state; `idpf_set_channels` and `idpf_set_ringparam` persist requested queue/descriptor settings then trigger `idpf_initiate_soft_reset`; `idpf_get_ethtool_stats` builds a constant-size stats view across port and per-queue counters.
- Dependencies/integration: tightly coupled to `idpf_vport`, `idpf_vport_config->user_config`, `virtchnl2` flow-rule/action structures, PTP support, and queue/vector state initialized in the main lib path. Most mutations run under `idpf_vport_ctrl_lock`; per-filter lists use `flow_steer_list_lock`; stats use `u64_stats_fetch_*`.
- Risks/study notes: flow steering visibly supports only `UDP_V4_FLOW` and `TCP_V4_FLOW`; capacity check uses `>` instead of `>=`, which looks like an off-by-one admission bug; `idpf_set_rxfh` copies the indirection table without visible per-entry queue validation despite the comment; `idpf_set_per_q_coalesce` indexes `q_coalesce[q_num]` without a local bounds check.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_idc.c`
- Purpose: bridges the LAN driver to RDMA/IDC consumers by creating auxiliary devices for the core function and for RDMA-enabled vports, exporting reset/vport-control hooks, and forwarding IDC events.
- Important symbols: `idpf_idc_init` dispatches to device ops; `idpf_plug_core_aux_dev` and `idpf_plug_vport_aux_dev` allocate/register `auxiliary_device`s; `idpf_idc_vport_dev_ctrl` and `idpf_idc_request_reset` are exported entry points for auxiliary drivers; `idpf_idc_issue_reset_event` and `idpf_idc_vdev_mtu_event` notify bound RDMA drivers.
- Dependencies/integration: uses `ida` for unique aux IDs, `pci_get_drvdata` to recover `idpf_adapter`, `virtchnl2_create_vport` flags to detect RDMA-capable vports, and `adapter->dev_ops.idc_init` plus `adapter->cdev_info`/`vdev_info` shared state.
- Risks/study notes: both plug helpers assign `adev->name` to a stack buffer (`char name[...]`), which is a likely lifetime bug if the auxiliary core keeps the pointer; vport bringup/down loops keep the last error only; `idpf_unplug_aux_dev` assumes callers have already stopped users of `adev`.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_pf_regs.h`
- Purpose: PF-side register map and bitfield constants for queue tails, mailbox/admin queues, timesync, interrupts, function identity, and reset control.
- Important symbols: `PF_QRX_*`, `PF_QTX_*`, `PF_FW_*` mailbox registers, `PF_GLINT_*` interrupt/ITR macros, `PF_INT_DIR_OICR*` direct interrupt causes, and `PFGEN_*` reset/status controls.
- Dependencies/integration: consumed by PF register-init code through `reg_ops`; paired with `readl`/`writel` helpers and mailbox/PTP/interrupt setup paths elsewhere.
- Risks/study notes: this is ABI-level hardware metadata, so bit masks and offsets must match silicon/firmware exactly; helpers such as `PF_GLINT_ITR_ADDR` and `PF_GLINT_ITR()` encode spacing assumptions that callers must honor.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_txrx.h`
- Purpose: shared TX/RX hardware format definitions: RSS hash IDs/default masks, TX descriptor bitfields, completion formats, and flex/context descriptor layouts.
- Important symbols: `enum idpf_rss_hash`, `IDPF_DEFAULT_RSS_HASH(_EXPANDED)`, TX completion masks like `IDPF_TXD_COMPLQ_*`, base/flex/context descriptor structs (`idpf_base_tx_desc`, `idpf_base_tx_ctx_desc`, `idpf_flex_tx_desc`, `idpf_flex_tx_sched_desc`, `idpf_flex_tx_ctx_desc`), and descriptor command enums.
- Dependencies/integration: used by data-path code such as single-queue TX, RSS programming, and any split/flex descriptor producers/consumers; relies on Linux bit helpers and little-endian field access.
- Risks/study notes: this header is wire-format sensitive; callers must use the exact DTYPE/command/mask combinations and endian conversions. The RSS constants expose which hash classes the driver intends to advertise by default.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_vf_regs.h`
- Purpose: VF-side register map for reset state, admin queue mailbox, queue doorbells, interrupt control, and RSS key/LUT programming.
- Important symbols: `VFGEN_RSTAT`, `VF_ATQ*`/`VF_ARQ*`, `VF_QTX_TAIL*`, `VF_QRX*`, `VF_INT_DYN_CTL*`, `VF_INT_ITRN*` variants for different vector capacities, and `VF_QF_HENA/HKEY/HLUT`.
- Dependencies/integration: selected by VF device ops and register-init code; gives the low-level offsets used by mailbox, interrupt, and RSS paths when the device is operating as a VF.
- Risks/study notes: multiple `VF_INT_ITRN*` layouts indicate hardware variants with different vector table spacing; callers must choose the correct form from negotiated/device-specific capabilities.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lib.c`
- Purpose: core runtime library for adapter/vport lifecycle, vector allocation, mailbox interrupt setup, netdev creation, MAC/promisc state, reset orchestration, soft-reset queue reconfiguration, DMA helpers, and netdev ops wiring.
- Important symbols: `idpf_intr_req`/`idpf_intr_rel` manage MSI-X and LAN/RDMA vector partitioning; `idpf_cfg_netdev` derives features from capability bits and installs `idpf_netdev_ops`; `idpf_vport_open`/`idpf_vport_stop` perform queue/vector bringup/teardown; `idpf_init_task`, `idpf_service_task`, `idpf_mbx_task`, and `idpf_vc_event_task` drive async init/reset/mailbox servicing; `idpf_initiate_soft_reset` clones vport state to reallocate queues without tearing down everything first.
- Dependencies/integration: central coordinator across `virtchnl` messaging, `idpf_main` probe/remove, XDP/XSK, PTP, IDC, mailbox register ops, and per-vport `user_config`. Uses multiple locks (`vport_ctrl_lock`, `vector_lock`, spinlocks on filter lists) plus delayed workqueues.
- Risks/study notes: promiscuous-mode tracking looks inconsistent because one path sets `__IDPF_PROMISC_MC` on `adapter->flags` while others use `config_data->user_flags`; `idpf_change_mtu` writes `netdev->mtu` before the soft reset and does not visibly roll it back on failure; `idpf_addr_unsync` ignores delete errors; vector allocation logic has several coupled pools/default-vport rules worth tracing alongside `IDPF_MIN_Q_VEC` and reserved-vector constants.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_main.c`
- Purpose: PCI driver entry/exit layer. It detects PF vs VF mode, configures BAR mappings and workqueues, kicks off async initialization via the reset/event path, and tears everything down on remove/shutdown.
- Important symbols: `idpf_get_device_type` probes BAR0 mailbox behavior to distinguish PF/VF for class-matched devices; `idpf_dev_init` selects PF or VF `dev_ops`; `idpf_probe` allocates the adapter, workqueues, mutexes, hardware mappings, and schedules `vc_event_task`; `idpf_remove` and `idpf_shutdown` stop queued work, deinit virtchnl/mailbox state, unregister stale netdevs, and free adapter-owned objects.
- Dependencies/integration: depends on `idpf_lib` work tasks and lifecycle helpers, PCI managed resource APIs, `idpf_lan_vf_regs.h` for VF probing, and device-specific `reg_ops`/`static_reg_info`.
- Risks/study notes: PF/VF detection writes a sentinel to the mapped `VF_ARQBAL` location, so correctness depends on that register being safely writable on VFs and inert on PFs; probe intentionally defers most substantive bringup to workqueues, so error handling is split between immediate probe cleanup and later `init_task` unwinding.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_mem.h`
- Purpose: tiny memory/register helper header for mailbox I/O and DMA buffer bookkeeping.
- Important symbols: `struct idpf_dma_mem` and `idpf_mbx_wr32/rd32/wr64/rd64`.
- Dependencies/integration: used by mailbox/control-queue code and by DMA alloc/free helpers in `idpf_lib.c`.
- Risks/study notes: wrappers assume `a->mbx.vaddr` is already mapped to the correct mailbox aperture; they provide no extra validation beyond the ordering semantics of `readl`/`writel`/`readq`/`writeq`.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ptp.c`
- Purpose: PTP/PHC implementation for IDPF, including capability interpretation, device/system time reads, cross-timestamps, time/frequency adjustment, cached-PHC maintenance, timestamp extension, and per-vport Tx/Rx timestamp mode control.
- Important symbols: `idpf_ptp_get_features_access` derives direct vs mailbox access per feature; `idpf_ptp_read_src_clk_reg*` and `idpf_ptp_get_sync_device_time*` implement clock reads/crosstimestamps; `idpf_ptp_settime64`/`adjtime`/`adjfine` program the clock; `idpf_ptp_update_cached_phctime` refreshes the cached 64-bit PHC basis used by `idpf_ptp_extend_ts`; `idpf_ptp_request_ts` manages Tx timestamp latch allocation.
- Dependencies/integration: relies on `adapter->ptp` state from capability negotiation, device `reg_ops.ptp_reg_init`, PTP kernel APIs (`ptp_clock_register`, worker scheduling, cross-timestamp helpers), mailbox-backed PTP commands, and per-vport queue structures for Rx/Tx timestamp enablement.
- Risks/study notes: `idpf_ptp_adjfine` logs mailbox errors but still returns `0`, so callers cannot detect failure; the `set_dev_clk_time_access` mailbox capability assignment uses the same capability constant as direct access in visible code, which looks suspicious; timestamp extension intentionally discards values if cached PHC time is older than 2 seconds.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ptp.h`
- Purpose: public PTP data structures, access-mode enums, timestamp bookkeeping types, and build-time stubs when `CONFIG_PTP_1588_CLOCK` is disabled.
- Important symbols: `struct idpf_ptp`, `struct idpf_ptp_dev_clk_regs`, `enum idpf_ptp_access`, Tx timestamp tracker types (`idpf_ptp_tx_tstamp`, `idpf_ptp_vport_tx_tstamp_caps`), `idpf_ptp_info_to_adapter`, and the inline feature predicates `idpf_ptp_is_vport_tx_tstamp_ena` / `idpf_ptp_is_vport_rx_tstamp_ena`.
- Dependencies/integration: consumed by the ethtool/timestamp netdev hooks, the TX/RX fast path, capability negotiation code, and adapter/vport lifecycle code.
- Risks/study notes: `idpf_ptp_vport_tx_tstamp_caps` ends with a flexible array, so allocator sizing is critical; the non-PTP stubs collapse many operations to `-EOPNOTSUPP` or no-op, which simplifies call sites but means feature probing must not assume `adapter->ptp` exists.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_singleq_txrx.c`
- Purpose: single-queue data path for TX and RX, including checksum/TSO preparation, descriptor building, DMA mapping/unmapping, NAPI polling, XDP handoff, and queue cleanup/refill.
- Important symbols: `idpf_tx_singleq_csum`, `idpf_tx_singleq_build_ctx_desc`, and `idpf_tx_singleq_map` construct base/context descriptors; `idpf_tx_singleq_clean` reclaims completed TX work; `idpf_rx_singleq_extract_*`, `idpf_rx_singleq_*_csum/hash`, and `idpf_rx_singleq_clean` decode descriptors, run XDP/libeth receive helpers, and refill page-pool buffers; `idpf_vport_singleq_napi_poll` coordinates RX/TX cleaning.
- Dependencies/integration: heavily depends on `libeth` (`page_pool`, XDP, queue stats helpers, packet-type decode), `virtchnl2_rx_desc` formats, queue state from `idpf_lib.c`, and descriptor definitions from `idpf_lan_txrx.h`.
- Risks/study notes: the TSO fragmentation guard in `idpf_chk_tso_segment` has visible fixed-size assumptions (`frag0`..`frag4`) that appear coupled to a specific `max_bufs` expectation; checksum fallback paths call `skb_checksum_help()` and then continue without checking its return value; RX parsing switches behavior based on `rxdids`, so descriptor-ID negotiation is critical for correctness.
