## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_devlink.h`
Purpose: tiny devlink integration header for the Fungible `funeth` driver. It exposes allocation, registration, and teardown hooks around `struct devlink`.

Important symbols/configuration:
- `fun_devlink_alloc(struct device *dev)`
- `fun_devlink_free(struct devlink *devlink)`
- `fun_devlink_register(struct devlink *devlink)`
- `fun_devlink_unregister(struct devlink *devlink)`

Dependencies:
- Linux `devlink` core via `<net/devlink.h>`.
- Implementation is elsewhere; this header is only the public local contract.

Integration role:
- Used by probe/remove flow to wrap the driver-private object in a devlink instance before device enable and port creation.

Risks:
- API is minimal, so lifetime ordering matters externally: alloc/register must pair with unregister/free around device enable/disable.

Study notes:
- Read alongside `funeth_main.c` to see actual ordering and ownership of `devlink_priv()` and port registration.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ethtool.c`
Purpose: implements the `ethtool_ops` surface for `funeth`: link settings, pause/FEC, queue counts, ring sizes, RSS, stats, register dumps, module EEPROM, coalescing, and timestamp capabilities.

Important symbols/configuration:
- `FUNETH_MIN_QDEPTH` enforces power-of-2 queue depths with a minimum of 8.
- String tables: `mac_tx_stat_names`, `mac_rx_stat_names`, `txq_stat_names`, `xdpq_stat_names`, `rxq_stat_names`, `tls_stat_names`.
- Link conversion helpers:
  - `fun_link_modes_to_ethtool()`
  - `fun_advert_modes()`
  - `fun_speed_to_link_mode()`
  - `fun_port_type()`
- Settings handlers:
  - `fun_get_link_ksettings()`, `fun_set_link_ksettings()`
  - `fun_get_pauseparam()`, `fun_set_pauseparam()`
  - `fun_get_fecparam()`, `fun_set_fecparam()`
- Queue/ring tuning:
  - `fun_get_coalesce()`, `fun_set_coalesce()`
  - `fun_get_channels()`, `fun_set_channels()`
  - `fun_get_ringparam()`, `fun_set_ringparam()`
- RSS:
  - `fun_get_rxfh_*`, `fun_get_rxfh()`, `fun_set_rxfh()`
- Stats:
  - `fun_get_sset_count()`, `fun_get_strings()`, `fun_get_ethtool_stats()`
  - MAC/pause/FEC/RMON helpers reading `fp->stats`
- Module EEPROM:
  - `fun_get_port_module_page()`
- Registration:
  - static `fun_ethtool_ops`
  - `fun_set_ethtool_ops()`

Dependencies:
- Linux ethtool/netdevice core, NVMe MMIO register offsets, netlink extack.
- Internal driver APIs and state: `funeth.h`, `fun_port.h`, `funeth_txrx.h`, `fun_port_write_cmd()`, `fun_port_read_cmd()`, `fun_replace_queues()`, `fun_change_num_queues()`, `fun_config_rss()`, `fun_submit_admin_sync_cmd()`.
- Driver-private fields such as `fp->advertising`, `fp->port_caps`, queue arrays, RSS config buffers, DMA stats area.

Integration role:
- This is the operator-facing control plane for runtime tuning.
- It translates Linux ethtool abstractions into firmware/admin-port commands and in-memory queue reconfiguration.
- Statistics bridge together HW DMA counters, per-queue software counters, XDP, and kTLS counters.

Risks:
- `fun_get_regs()` exposes raw MMIO register layout assumptions tied to NVMe-style BAR layout.
- Queue/ring changes while device is up depend on disruptive queue replacement or incremental reconfiguration; failures can affect datapath availability.
- FEC/pause/link-mode mapping is capability-bit driven; missing support bits can silently constrain what ethtool can express.
- `fun_set_rxnfc()` is effectively stubbed to success, so callers may assume functionality that is not implemented.
- RSS updates persist local copies even when applied live; correctness depends on `fun_config_rss()` succeeding before cache update on running devices.

Study notes:
- Track the queue-management calls in `funeth_main.c` for the actual up/down semantics behind `set_channels` and `set_ringparam`.
- Stats layout assumes exact ordering of DMA-populated port stats enums defined elsewhere.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ktls.c`
Purpose: optional TX kTLS offload implementation for `funeth`, driven through admin commands.

Important symbols/configuration:
- `fun_admin_ktls_create()` allocates a firmware kTLS resource keyed by port id.
- `fun_ktls_add()` supports only `TLS_OFFLOAD_CTX_DIR_TX`, only TLS 1.2, and only `TLS_CIPHER_AES_GCM_128`.
- `fun_ktls_del()` removes an offload context with `FUN_KTLS_MODIFY_REMOVE`.
- `fun_ktls_resync()` updates TCP sequence / record sequence state.
- `fun_ktls_ops` populates `tlsdev_ops`.
- `fun_ktls_init()` enables `NETIF_F_HW_TLS_TX`.
- `fun_ktls_cleanup()` destroys the firmware resource if present.

Dependencies:
- `funeth.h` for admin command structures/opcodes and resource destroy helpers.
- `funeth_ktls.h` for per-socket driver context shape.
- Linux TLS device offload APIs: `tls_driver_ctx()`, `__tls_driver_ctx()`, `tlsdev_ops`.

Integration role:
- Hooks into netdev initialization from `funeth_main.c`.
- Supplies the TX datapath with hardware TLS context ids used later in `funeth_tx.c`.

Risks:
- Narrow support matrix: non-TX, non-TLS1.2, or non-AES-GCM-128 workloads fall back to unsupported.
- `fun_ktls_del()` ignores admin command failure.
- Sensitive crypto material is copied into request structs; `fun_ktls_add()` explicitly wipes the request after submit, which is good and worth preserving.

Study notes:
- Pair with `fun_tls_tx()` / descriptor emission in `funeth_tx.c` to understand when a packet uses HW TLS versus software fallback.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ktls.h`
Purpose: kTLS offload interface header with feature-gated stubs.

Important symbols/configuration:
- `struct fun_ktls_tx_ctx { __be64 tlsid; u32 next_seq; }`
- Real prototypes when `CONFIG_TLS_DEVICE` is enabled:
  - `fun_ktls_init()`
  - `fun_ktls_cleanup()`
- Stubbed inline no-op versions otherwise.

Dependencies:
- `<net/tls.h>` and forward declaration of `struct funeth_priv`.

Integration role:
- Allows the main driver and TX path to compile regardless of TLS device support.
- Encodes per-socket driver context stored by the kernel TLS framework.

Risks:
- Stub signature mismatch: the disabled-config `fun_ktls_init()` is `void`, while the enabled version returns `int`. The visible call site ignores the return value, so it works here, but this asymmetry is easy to misuse elsewhere.

Study notes:
- The header is intentionally minimal; the real semantics live in `funeth_ktls.c` and TX handling.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_main.c`
Purpose: primary `funeth` driver implementation. It owns PCI probe/remove, port creation, queue/IRQ lifecycle, RSS/resource setup, netdev ops, SR-IOV VF control, link event handling, and datapath up/down orchestration.

Important symbols/configuration:
- Admin queue sizing: `ADMIN_SQ_DEPTH`, `ADMIN_CQ_DEPTH`, `ADMIN_RQ_DEPTH`.
- Default queue count: `FUN_DFLT_QUEUES`.
- PCI IDs: `funeth_id_table`.
- Port admin helpers:
  - `fun_port_write_cmds()/fun_port_write_cmd()`
  - `fun_port_read_cmds()/fun_port_read_cmd()`
- RSS/resource helpers:
  - `fun_config_rss()`, `fun_destroy_rss()`
  - `fun_init_rss()`, `fun_free_rss()`
  - `fun_reset_rss_indir()`, `fun_rss_set_qnum()`
- IRQ lifecycle:
  - `fun_alloc_qirq()`, `fun_free_qirq()`
  - `fun_alloc_queue_irqs()`, `fun_prune_queue_irqs()`
  - `fun_enable_irqs()`, `fun_disable_irqs()`, `fun_disable_one_irq()`
- Queue lifecycle:
  - `fun_alloc_rings()`, `fun_free_rings()`
  - `fun_advance_ring_state()`
  - `fun_replace_queues()`, `fun_change_num_queues()`
- Device/port resources:
  - `fun_port_create()/destroy()`
  - `fun_eth_create()`, `fun_vi_create()`
  - `fun_create_and_bind_tx()`
- Netdev datapath:
  - `fun_up()`, `fun_down()`
  - `funeth_open()`, `funeth_close()`
  - `fun_get_stats64()`, `fun_change_mtu()`, `fun_set_macaddr()`
  - XDP: `fun_enter_xdp()`, `fun_end_xdp()`, `fun_xdp_setup()`, `fun_xdp()`
- SR-IOV / VF configuration:
  - `fun_set_vf_mac()`, `fun_set_vf_vlan()`, `fun_set_vf_rate()`, `fun_get_vf_config()`
- Probe/remove:
  - `funeth_probe()`, `funeth_remove()`
  - `funeth_sriov_configure()`
- Async control path:
  - `fun_event_cb()`, `fun_service_cb()`
  - `fun_update_link_state()`

Dependencies:
- Linux PCI/netdevice/devlink/BPF/SR-IOV infrastructure.
- Internal modules: devlink wrapper, kTLS, port definitions, queue helpers, TX/RX queue implementations.
- Firmware/admin API heavily drives all resource creation and control plane actions.

Integration role:
- Central coordinator between Linux networking APIs and Fungible firmware resources.
- Owns the state machine that transitions queues from host allocation to device creation to live traffic.
- Bridges async admin notifications into link/carrier updates and dynamic port-count changes.

Risks:
- Complex partial-failure cleanup paths; correctness depends on `state` fields and careful ownership transfer between `fp->{txqs,rxqs,xdpqs}` and temporary `fun_qset`s.
- `fun_free_stats_area()` allocates RX+TX+FEC stats in `fun_init_stats_area()` but frees only RX+TX sized memory; visible size mismatch is a concrete review concern.
- `fun_ktls_init(netdev)` comment says failure is OK, and return value is ignored; capability enablement may silently fail.
- Queue-count changes use incremental swap plus RCU and IRQ disable/enable sequencing; race safety is subtle and tied to NAPI, `synchronize_net()`, and RSS updates.
- `fun_down()` treats absence of installed queues as datapath-down even if netdev is running; callers must understand this distinction.
- XDP enablement changes `max_mtu` and queue topology dynamically; MTU/XDP interactions are enforced only in setup path.

Study notes:
- Read this file first for the overall object graph: `fun_ethdev` -> `fun_dev` -> per-port `net_device` + `funeth_priv`.
- Then follow queue helpers into `funeth_tx.c` / `funeth_rx.c` for the datapath details.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_rx.c`
Purpose: RX datapath for `funeth`, including page allocation/reuse, CQE processing, XDP execution, skb/GRO construction, NAPI polling, and RX queue creation/destruction.

Important symbols/configuration:
- Buffering constants:
  - `RX_MAX_FRAGS = 4`
  - `FUN_RX_HEADROOM`
  - page-ref batching: `EXTRA_PAGE_REFS`, `MIN_PAGE_REFS`
- Page reuse/cache helpers:
  - `refresh_refs()`, `cache_offer()`, `cache_get()`
  - `funeth_alloc_page()`, `funeth_free_page()`
- XDP:
  - `fun_run_xdp()`
  - `FUN_XDP_FLUSH_REDIR`, `FUN_XDP_FLUSH_TX`
- CQE and packet assembly:
  - `cqe_to_info()`, `info_to_cqe()`
  - `cqe_to_pkt_hash_type()`
  - `get_buf()`
  - `fun_gather_pkt()`
  - `fun_handle_cqe_pkt()`
  - `cqe_phase_mismatch()`, `advance_cq()`, `fun_process_cqes()`
- NAPI:
  - `fun_rxq_napi_poll()`
- Queue state:
  - `fun_rxq_alloc_bufs()`, `fun_rxq_free_bufs()`
  - `fun_rxq_init_cache()`, `fun_rxq_free_cache()`
  - `fun_rxq_set_bpf()`
  - `fun_rxq_create_sw()`, `fun_rxq_create_dev()`
  - `funeth_rxq_create()`, `funeth_rxq_free()`

Dependencies:
- Linux DMA, NAPI, GRO, XDP, page/frags, tracing.
- Internal queue/resource helpers from `funeth_txrx.h`, `fun_queue.h`, `funeth.h`.
- Tracepoint definitions in `funeth_trace.h`.

Integration role:
- Converts firmware CQEs and posted page buffers into Linux RX packets.
- Implements dual-mode delivery: conventional skb/GRO or XDP pass/redirect/tx/drop.
- Manages RX queue state transitions used by `funeth_main.c`.

Risks:
- RX memory model is subtle: page reference bookkeeping, spare buffer logic, cache reuse, and DMA sync directions must stay consistent.
- `fun_gather_pkt()` can return `0` meaning caller must not attach page refs directly; that split path is easy to misread.
- Multi-buffer packet handling relies on buffer offset and queue-full replenishment invariants.
- XDP path assumes headroom matches `FUN_XDP_HEADROOM` before running program.
- Drop/error path in `fun_handle_cqe_pkt()` manually returns/free refs; mistakes here would leak or double-free pages.

Study notes:
- The queue always tries to keep RQ full and only hands pages to the stack when a replacement page is already available.
- The data path is easiest to follow in this order: `fun_rxq_napi_poll()` -> `fun_process_cqes()` -> `fun_handle_cqe_pkt()` -> `fun_gather_pkt()` / `fun_run_xdp()`.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_trace.h`
Purpose: tracepoint definitions for `funeth` TX and RX datapath observability.

Important symbols/configuration:
- `TRACE_SYSTEM funeth`
- Events:
  - `TRACE_EVENT(funeth_tx, ...)`
  - `TRACE_EVENT(funeth_tx_free, ...)`
  - `TRACE_EVENT(funeth_rx, ...)`
- Uses `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE funeth_trace`.

Dependencies:
- Linux tracepoint infrastructure.
- `funeth_txrx.h` for queue structure fields used in trace payloads.

Integration role:
- Included with `CREATE_TRACE_POINTS` in RX/TX implementation to emit datapath events.
- Captures queue id, descriptor indices, lengths, gather list counts, hash/classification fields.

Risks:
- Trace payloads reference live queue fields; changes to queue struct layout or semantics should preserve trace usefulness.
- Tracepoint inclusion pattern depends on exactly one compilation unit defining `CREATE_TRACE_POINTS`.

Study notes:
- The TX free trace is particularly useful for matching enqueue/reclaim behavior.
- RX trace exposes `cls_vec` and hash, which helps correlate hardware parsing to stack-visible metadata.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_tx.c`
Purpose: TX datapath for `funeth`, including DMA mapping, descriptor formatting, TSO/USO/checksum offload metadata, kTLS tagging, queue flow control, completion reclaim, and XDP TX.

Important symbols/configuration:
- XDP cleanup thresholds:
  - `FUN_XDP_CLEAN_THRES`
  - `FUN_XDP_CLEAN_BATCH`
- DMA/descriptor helpers:
  - `fun_map_pkt()`
  - `txq_end()`, `txq_to_end()`
  - `tx_req_ndesc()`
  - `fun_write_gl()`
- TLS:
  - `fun_tls_tx()` decides HW offload vs software encrypt fallback.
- Packet descriptor emission:
  - `write_pkt_desc()`
- Queue accounting/flow control:
  - `fun_txq_avail()`
  - `fun_tx_check_stop()`
  - `fun_txq_may_restart()`
- Netdev TX entry:
  - `fun_start_xmit()`
- Completion cleanup:
  - `txq_hw_head()`
  - `fun_unmap_pkt()`
  - `fun_txq_reclaim()`
  - `fun_txq_napi_poll()`
- XDP TX:
  - `fun_xdpq_clean()`
  - `fun_xdp_tx()`
  - `fun_xdp_xmit_frames()`
- Queue purge and lifecycle:
  - `fun_txq_purge()`, `fun_xdpq_purge()`
  - `fun_txq_create_sw()`, `fun_txq_create_dev()`
  - `funeth_txq_create()`, `funeth_txq_free()`

Dependencies:
- Linux DMA, skbuff, TCP/IP header helpers, XDP, TLS.
- Internal queue/resource/admin helpers from `funeth.h`, `funeth_txrx.h`, `funeth_ktls.h`, `fun_queue.h`, and tracepoints.

Integration role:
- Formats the device’s TX request descriptors and gather lists from skbs or XDP frames.
- Handles both normal netdev TX queues and XDP-only TX queues with shared queue object type.
- Binds each device SQ to an ETH flow via control-plane helpers in `funeth_main.c`.

Risks:
- Descriptor layout spans ring end with wraparound gather-list writing; correctness depends on `fun_write_gl()` and reclaim mirroring in `fun_unmap_pkt()`.
- Software TLS fallback changes the skb object; callers correctly continue with returned skb, but this pattern is easy to break.
- Queue stop/wake logic depends on memory barriers pairing TX and NAPI reclaim.
- XDP and skb paths share mapping/unmapping helpers but store different completion payloads in the union `funeth_tx_info`.
- `fun_txq_create_sw()` returns `NULL` on failure, unlike RX path which returns `ERR_PTR`; callers handle that here but the asymmetry is notable.

Study notes:
- For offloads, start at `write_pkt_desc()`: it encodes the driver’s model of inner/outer headers, checksum work, segmentation, and optional TLS trailer metadata.
- Compare skb TX and XDP TX paths to see how much of the hardware format is reused.

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_txrx.h`
Purpose: shared TX/RX queue definitions, queue-state enums, datapath constants, and function prototypes for the `funeth` datapath.

Important symbols/configuration:
- Descriptor sizes:
  - `FUNETH_SQE_SIZE = 64`
  - `FUNETH_CQE_SIZE = 64`
  - `FUNETH_CQE_INFO_OFFSET`
- Derived limits:
  - `FUNETH_MAX_GL_SZ`
  - `FUNETH_TLS_SZ`
  - `FUNETH_MAX_GL_DESC`
  - `FUNETH_MAX_PKT_DESC`
- Doorbell construction:
  - `FUN_IRQ_CQ_DB(usec, pkts)`
  - `FUN_IRQ_SQ_DB(usec, pkts)`
- RX buffer geometry:
  - `FUN_RX_TAILROOM`
  - `FUN_XDP_HEADROOM`
- State enums:
  - queue: `FUN_QSTATE_DESTROYED`, `FUN_QSTATE_INIT_SW`, `FUN_QSTATE_INIT_FULL`
  - IRQ: `FUN_IRQ_INIT`, `FUN_IRQ_REQUESTED`, `FUN_IRQ_ENABLED`, `FUN_IRQ_DISABLED`
- Core structs:
  - `funeth_txq_stats`, `funeth_tx_info`, `funeth_txq`
  - `funeth_rxq_stats`, `funeth_rxbuf`, `funeth_rx_cache`, `funeth_rxq`
  - `fun_irq`
- Stats macros:
  - `FUN_QSTAT_INC`
  - `FUN_QSTAT_READ`
- Inline helpers:
  - `fun_tx_desc_addr()`
  - `fun_txq_wr_db()`
  - `fun_irq_node()`

Dependencies:
- Linux netdevice, `u64_stats_sync`, XDP.
- Firmware type names like `struct fun_eth_tx_req`, `struct fun_cqe_info`, `struct fun_dataop_gl`, `struct fun_eprq_rqbuf` must come from other internal headers.

Integration role:
- Common ABI between main driver, TX path, RX path, and tracepoints.
- Encodes queue memory layout assumptions and doorbell bit packing used throughout the driver.

Risks:
- This header is effectively the internal datapath ABI; field reordering or size changes have broad impact.
- Statistics accesses depend on `u64_stats_sync` discipline and the provided macros being used consistently.
- Queue structs pack both control and hot-path fields; cacheline placement comments indicate performance sensitivity.

Study notes:
- Treat this as the map for reading the rest of the `funeth` datapath files.
- The distinction between SW-only vs FULL init state is central to queue replacement logic.

## `sources/bpf-next/drivers/net/ethernet/google/Kconfig`
Purpose: build-time configuration entry point for Google Ethernet drivers.

Important symbols/configuration:
- `config NET_VENDOR_GOOGLE`: vendor menu gate, default `y`.
- `config GVE`:
  - `tristate`
  - depends on `PCI_MSI && (X86 || CPU_LITTLE_ENDIAN)`
  - depends on `PTP_1588_CLOCK_OPTIONAL`
  - selects `PAGE_POOL`

Dependencies:
- Kernel Kconfig symbols for MSI, endianness/arch, and optional PTP clock support.

Integration role:
- Enables the `gve/` subtree and ensures basic architectural/runtime prerequisites for the driver.

Risks:
- The explicit `CPU_LITTLE_ENDIAN`/`X86` dependency signals endianness sensitivity in the implementation or device ABI.
- `PAGE_POOL` is selected automatically, so RX paths likely assume page_pool availability.

Study notes:
- Read with `gve.h` to connect config choices to timestamping and page-pool-backed RX.

## `sources/bpf-next/drivers/net/ethernet/google/Makefile`
Purpose: vendor-level build wiring for Google Ethernet drivers.

Important symbols/configuration:
- `obj-$(CONFIG_GVE) += gve/`

Dependencies:
- `CONFIG_GVE` from Kconfig.

Integration role:
- Includes the `gve` subdirectory into kernel build when enabled.

Risks:
- None in isolation; this is standard kernel build plumbing.

Study notes:
- Manifest confirms only `gve` is exposed under this vendor subtree here.

## `sources/bpf-next/drivers/net/ethernet/google/gve/Makefile`
Purpose: build composition for the Google Virtual NIC driver.

Important symbols/configuration:
- Main object: `obj-$(CONFIG_GVE) += gve.o`
- Core object list:
  - `gve_main.o gve_tx.o gve_tx_dqo.o gve_rx.o gve_rx_dqo.o gve_ethtool.o gve_adminq.o gve_utils.o gve_flow_rule.o gve_buffer_mgmt_dqo.o`
- Optional PTP object:
  - `gve-$(CONFIG_PTP_1588_CLOCK) += gve_ptp.o`

Dependencies:
- `CONFIG_GVE`, optional `CONFIG_PTP_1588_CLOCK`.

Integration role:
- Shows the driver is split by datapath format (`gqi` vs `dqo`) and has separate admin, ethtool, flow-rule, and PTP components.

Risks:
- Optional PTP object means some declarations in headers are conditional and may stub out.

Study notes:
- Useful for orienting code reading: `gve_adminq.c` is only one part of a larger multi-file driver.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve.h`
Purpose: central internal header for `gve`. It defines device constants, queue/resource structures, feature/state flags, queue-format abstraction, flow/RSS/PTP data, and cross-file function prototypes.

Important symbols/configuration:
- PCI/device constants: `PCI_VENDOR_ID_GOOGLE`, `PCI_DEV_ID_GVNIC`, BAR indices.
- Queue/ring sizing defaults:
  - `GVE_MIN_MSIX`, `GVE_DEFAULT_MIN_TX_RING_SIZE`, `GVE_DEFAULT_MIN_RX_RING_SIZE`
  - default RX buffer sizes and DQO-specific sizes
  - RSS sizes: `GVE_RSS_KEY_SIZE`, `GVE_RSS_INDIR_SIZE`
- Queue-format enum: `GVE_QUEUE_FORMAT_UNSPECIFIED`, `GVE_GQI_RDA_FORMAT`, `GVE_GQI_QPL_FORMAT`, `GVE_DQO_RDA_FORMAT`, `GVE_DQO_QPL_FORMAT`
- Large set of core structs:
  - RX side: `gve_rx_desc_queue`, `gve_rx_slot_page_info`, `gve_queue_page_list`, `gve_rx_data_queue`, DQO queue structs, `gve_rx_ring`
  - TX side: `gve_tx_buffer_state`, `gve_tx_fifo`, DQO pending packet structs, `gve_tx_ring`
  - notification/IRQ: `gve_notify_block`
  - config: `gve_rx_queue_config`, `gve_tx_queue_config`, `gve_qpl_config`
  - parser metadata: `gve_ptype`, `gve_ptype_lut`
  - flow steering: `gve_flow_spec`, `gve_flow_rule`, `gve_flow_rules_cache`
  - RSS/PTP: `gve_rss_config`, `gve_ptp`
  - global private state: `gve_priv`
- Bitflag enums and helpers for service task flags, state flags, and ethtool flags.
- Inline helpers for queue mapping, QPL IDs, queue-format checks, XDP capability checks, and clock presence.
- Extensive cross-file prototypes for TX, RX, reset, flow steering, RSS, PTP, and adminq interaction.

Dependencies:
- Linux DMA, ethtool, netdevice, XDP/XSK, PTP, page pool, PCI.
- Descriptor headers: `gve_desc.h`, `gve_desc_dqo.h`.

Integration role:
- This is the driver’s internal API and data-model hub.
- Encodes support for two datapath families: GQI and DQO, each with RDA or QPL memory models.
- `gve_priv` aggregates device resources, queues, admin queue state, stats, RSS/flow/PTP config, and workqueue state.

Risks:
- Very dense ABI surface; many members are mode-specific unions, so call sites must branch correctly on queue format.
- Cacheline annotations imply performance-sensitive layout.
- `gve_priv` combines fast-path, slow-path, config, DMA, and reset state; lock/ownership discipline matters.
- Helpers like `gve_supports_xdp_xmit()` are format-dependent and easy to misuse if queue format evolves.

Study notes:
- Start with `gve_priv`, `gve_rx_ring`, and `gve_tx_ring`; the rest of the file mostly exists to support those.
- The GQI/DQO split is the major architectural axis for the whole driver.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_adminq.c`
Purpose: implements the `gve` admin queue control plane: descriptor parsing, admin queue allocation/teardown, synchronous command execution, queue creation/destruction, page-list registration, device capability discovery, flow steering, RSS, and reporting commands.

Important symbols/configuration:
- Polling/retry constants:
  - `GVE_MAX_ADMINQ_RELEASE_CHECK`
  - `GVE_ADMINQ_SLEEP_LEN`
  - `GVE_MAX_ADMINQ_EVENT_COUNTER_CHECK`
- Device-option parsing:
  - `gve_get_next_option()`
  - `gve_parse_device_option()`
  - `gve_process_device_options()`
- Admin queue lifecycle:
  - `gve_adminq_alloc()`, `gve_adminq_release()`, `gve_adminq_free()`
- Command execution core:
  - `gve_adminq_kick_cmd()`
  - `gve_adminq_wait_for_cmd()`
  - `gve_adminq_parse_err()`
  - `gve_adminq_kick_and_wait()`
  - `gve_adminq_issue_cmd()`
  - `gve_adminq_execute_cmd()`
  - `gve_adminq_execute_extended_cmd()`
- Resource configuration:
  - `gve_adminq_configure_device_resources()`
  - `gve_adminq_deconfigure_device_resources()`
  - queue create/destroy helpers for TX/RX
- Device description:
  - `gve_adminq_describe_device()`
  - helpers `gve_set_default_desc_cnt()`, `gve_set_default_rss_sizes()`, `gve_enable_supported_features()`
- Reporting and compatibility:
  - `gve_adminq_report_stats()`
  - `gve_adminq_verify_driver_compatibility()`
  - `gve_adminq_report_link_speed()`
  - `gve_adminq_report_nic_ts()`
  - `gve_adminq_get_ptype_map_dqo()`
- Flow rules:
  - `gve_adminq_add_flow_rule()`, `gve_adminq_del_flow_rule()`, `gve_adminq_reset_flow_rules()`
  - query helpers/processors
- RSS:
  - `gve_adminq_configure_rss()`
  - `gve_adminq_query_rss_config()`
  - `gve_adminq_process_rss_query()`

Dependencies:
- `gve.h`, `gve_adminq.h`, `gve_register.h`.
- MMIO admin queue registers in BAR0.
- DMA-coherent buffers for descriptors, RSS key/LUT, flow-rule query results, link speed, PTYPE map, etc.

Integration role:
- Serializes nearly all device control-plane interactions through `priv->adminq_lock`.
- Translates high-level driver operations into the device’s admin queue ABI.
- Capability negotiation in `gve_adminq_describe_device()` decides queue format, ring-size limits, max MTU, RSS sizing, header split limits, and optional features.

Risks:
- Admin queue uses polling sleeps rather than interrupt-driven completion; timeouts escalate to unrecoverable-style error handling in some paths.
- Queue overflow handling depends on ring bookkeeping with `adminq_prod_cnt` and event counter reads.
- Parsing of device options trusts lengths after validation; capability negotiation bugs would propagate widely.
- Flow-rule configure timeout explicitly triggers reset; that path is more disruptive than many callers may expect.
- Feature enablement order matters: queue format and supported feature masks derive from mutually exclusive device options.

Study notes:
- This file defines the control-plane protocol shape for the driver.
- Read `gve_adminq_describe_device()` carefully; it is the best summary of how the device advertises formats/features and how the driver chooses among them.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_adminq.h`
Purpose: protocol/ABI header for `gve` admin queue commands, device descriptors, device options, flow rules, RSS configuration, stats/reporting payloads, and command prototypes.

Important symbols/configuration:
- Opcode enums:
  - `enum gve_adminq_opcodes`
  - `enum gve_adminq_extended_cmd_opcodes`
- Status codes:
  - `enum gve_adminq_statuses`
- Device descriptor / option structs:
  - `gve_device_descriptor`
  - `gve_device_option*` variants for GQI/DQO, jumbo frames, buffer sizes, ring modification, flow steering, RSS, NIC timestamp
- Device option ids and feature masks:
  - `enum gve_dev_opt_id`
  - `enum gve_dev_opt_req_feat_mask`
  - `enum gve_sup_feature_mask`
- Driver capability advertisement:
  - `enum gve_driver_capbility`
  - `GVE_DRIVER_CAPABILITY_FLAGS*`
  - `struct gve_driver_info`
- Command payload structs:
  - configure/deconfigure resources
  - register/unregister page list
  - create/destroy TX/RX queue
  - set driver parameter
  - report stats / link speed / NIC timestamp
  - get ptype map
  - verify driver compatibility
  - configure/query flow rules
  - configure/query RSS
- Shared data structs:
  - `gve_queue_resources`
  - `gve_stats_report`, `stats`
  - `gve_ptype_map`
  - `gve_nic_ts_report`
- `union gve_adminq_command` fixed at 64 bytes with static asserts throughout.

Dependencies:
- Linux build assertions and ETH constants.
- `struct gve_flow_spec` comes from `gve.h`.

Integration role:
- This is the hardware/firmware-facing ABI contract used by `gve_adminq.c`.
- Static asserts make layout part of compile-time correctness.

Risks:
- Endianness is explicit everywhere; callers must correctly convert all fields.
- `struct gve_device_option_modify_ring` member is named `supported_featured_mask`, which differs from the pattern elsewhere; code must use the exact field name.
- The normal command format caps payload size, pushing larger commands through the extended-command indirection mechanism.

Study notes:
- This header is the authoritative reference for command structure sizes and wire fields.
- When reviewing `gve_adminq.c`, cross-check every command fill against these struct definitions and static size constraints.
