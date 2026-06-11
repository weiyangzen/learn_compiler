## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hw_def.h`
- Purpose: hardware-facing bitfield catalog for BNGE TX descriptors, RX completions, TPA start/end completions, aggregate completions, and async event decoding. It is the ABI contract layer between driver code and firmware/NIC rings.
- Important symbols: `struct tx_bd_ext`, `struct rx_cmp`, `struct rx_cmp_ext`, `struct rx_agg_cmp`, `struct rx_tpa_start_cmp{,_ext}`, `struct rx_tpa_end_cmp{,_ext}` plus helpers such as `TX_CMP_SQ_CONS_IDX()`, `RX_CMP_L4_CS_OK()`, `RX_CMP_V3_HASH_TYPE()`, `TPA_START_AGG_ID()`, `TPA_END_AGG_BUFS()`.
- Dependencies/integration: relies on kernel endian helpers and on HSI constants such as `ASYNC_EVENT_CMPL_*`; higher layers in `bnge_netdev.h` and RX/TX paths use these masks to build descriptors and decode completions/RSS/VLAN/checksum state.
- Risks/study notes: most helpers assume exact little-endian field layout and correct version interpretation; several macros branch on capability bits from other files (`BNGE_RSS_CAP_RSS_TCAM`), so descriptor parsing correctness depends on negotiated firmware capabilities.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.c`
- Purpose: core HWRM transport engine. It allocates request/response DMA buffers, validates request ownership via a sentinel, sends mailbox commands through BAR registers, waits for either completion-ring or direct DMA responses, maps firmware errors to Linux `errno`, and frees or preserves request context.
- Important symbols: `struct bnge_hwrm_ctx` is managed indirectly here; `bnge_hwrm_req_create()`, `bnge_hwrm_req_hold()`, `bnge_hwrm_req_drop()`, `bnge_hwrm_req_send()`, `bnge_hwrm_req_dma_slice()`, `bnge_hwrm_req_replace()`, and internal `__hwrm_send_ctx()`. `bnge_cal_sentinel()` and `__hwrm_ctx_get()` provide the main safety checks.
- Dependencies/integration: depends on `bnge_hwrm.h` constants, DMA pool setup on `bd->hwrm_dma_pool`, BAR0 mailbox registers, and firmware request/response structs from `linux/bnge/hsi.h`. All higher-level HWRM library calls in `bnge_hwrm_lib.c` build on this file.
- Risks/study notes: request lifetime is subtle: requests not “held” are auto-invalidated on send, while held requests must be explicitly dropped. Timeout behavior is split between completion-ring and polled modes. `BNGE_HWRM_FULL_WAIT` exists in the API flags but is not used in this transport path yet. KONG channel types are defined in headers, but send path currently hardcodes CHIMP.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.h`
- Purpose: public HWRM transport interface and layout constants for the request/response DMA window.
- Important symbols/configuration: `enum bnge_hwrm_ctx_flags`, `struct bnge_hwrm_ctx`, `enum bnge_hwrm_wait_state`, `struct bnge_hwrm_wait_token`, DMA layout constants like `BNGE_HWRM_DMA_SIZE`, `BNGE_HWRM_RESP_OFFSET`, `BNGE_HWRM_CTX_OFFSET`, timeout constants, and helper macro `bnge_hwrm_req_init()`.
- Dependencies/integration: includes `linux/bnge/hsi.h` for firmware wire structs and is consumed by both `bnge_hwrm.c` and every HWRM caller in `bnge_hwrm_lib.c`.
- Risks/study notes: the fixed `2 * PAGE_SIZE` DMA envelope is central to request sizing and slice allocation; callers must respect `BNGE_HWRM_CTX_OFFSET` and `BNGE_HWRM_MAX_REQ_LEN` semantics. `BNGE_HWRM_NO_CMPL_RING` is `-1`, so signed/unsigned conversions matter.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.c`
- Purpose: typed HWRM operation library for device/firmware discovery, driver registration, queue/ring reservations, VNIC and filter programming, link management, and stats queries.
- Important symbols: capability/setup entry points such as `bnge_hwrm_ver_get()`, `bnge_hwrm_func_qcaps()`, `bnge_hwrm_vnic_qcaps()`, `bnge_hwrm_func_resc_qcaps()`, `bnge_hwrm_reserve_rings()`, `bnge_hwrm_phy_qcaps()`, `bnge_update_link()`, `bnge_hwrm_set_pause()`, `bnge_hwrm_stat_ctx_alloc()`, `hwrm_ring_alloc_send_msg()`, `bnge_hwrm_vnic_set_tpa()`.
- Dependencies/integration: wraps `bnge_hwrm.c` transport and writes directly into `bnge_dev`, `bnge_net`, `bnge_vnic_info`, `bnge_hw_resc`, and `bnge_link_info`. It depends heavily on HSI request/response definitions and on helpers from `bnge_resc.c`, `bnge_rmem.c`, and `bnge_link.c`.
- Risks/study notes: this file encodes many firmware capability gates (`fw_cap`, `rss_cap`, `flags_ext`). Some operations intentionally hold request contexts across multiple sends. Error-handling patterns vary: some paths copy responses before drop, some rely on auto-free send semantics. Ring/resource math and VNIC/RSS setup are coupled tightly to later netdev initialization.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.h`
- Purpose: declaration header for the typed HWRM operation library and a few convenience aliases for HSI enable/flag bits.
- Important symbols: prototypes for version, reset, driver register/unregister, backing-store, ring reservation, VNIC/filter, link, TPA, and stats operations; macros `BNGE_PLC_EN_JUMBO_THRES_VALID`, `BNGE_PLC_EN_HDS_THRES_VALID`, `BNGE_VNIC_CFG_ROCE_DUAL_MODE`.
- Dependencies/integration: included by `bnge_link.c`, `bnge_netdev.c`, `bnge_rmem.c`, and resource-management code.
- Risks/study notes: duplicated declaration of `bnge_hwrm_vnic_qcaps()` suggests minor header hygiene issues but not behavioral impact.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_link.c`
- Purpose: ethtool/link-settings translation layer. It converts firmware PHY/link state into kernel link modes and converts user ethtool requests back into HWRM PHY configuration.
- Important symbols: media/speed mapping tables (`bnge_phy_types`, `bnge_link_modes`, `bnge_*_speeds2_masks`), state helpers `bnge_init_ethtool_link_settings()`, `bnge_probe_phy()`, `bnge_update_phy_setting()`, `bnge_get_link_ksettings()`, `bnge_set_link_ksettings()`, and event handler `bnge_link_async_event_process()`.
- Dependencies/integration: consumes `bnge_link_info` from `bnge_link.h`, HWRM operations from `bnge_hwrm_lib.h`, and ethtool/linkmode APIs. `bnge_netdev.c` uses it during open, close, service-work retries, and async event handling.
- Risks/study notes: supported speeds are only the high-speed optical/DAC families visible here; unmapped speed/media/signal combinations intentionally fall back to “unknown.” The link-mode table uses zero as an “unknown” sentinel, relying on the comment that bit 0 is not a valid supported mode here. Forced speed logic is strict about lanes and full duplex.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_link.h`
- Purpose: shared link-state model and firmware/driver translation macros for PHY config, pause, speed masks, FEC, and ethtool-request shadow state.
- Important symbols/configuration: `struct bnge_link_info`, `struct bnge_ethtool_link_info`, state macros like `BNGE_PHY_CFG_ABLE()`, `BNGE_LINK_IS_UP()`, `BNGE_AUTO_MODE()`, speed mask aliases, FEC capability/enabled masks, signal-mode constants, and function prototypes for link operations.
- Dependencies/integration: used by link, netdev, and HWRM code; depends on HSI enums/constants for PHY config/query formats.
- Risks/study notes: this header makes the firmware “speeds2” bitmasks first-class; much of the rest of the driver assumes those masks are authoritative. `phy_qcfg_resp` is cached in `bnge_link_info` and reused for VF/reporting paths.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_netdev.c`
- Purpose: main netdevice lifecycle and data-plane orchestration. It allocates/free rings and page pools, wires NAPI and IRQs, initializes VNICs/filters/RSS/TPA, manages periodic work and PHY retries, aggregates hardware stats, and implements `ndo_open`, `ndo_stop`, and `ndo_get_stats64`.
- Important symbols: open/close path `bnge_open_core()`/`bnge_close_core()`, core allocators `bnge_alloc_core()`, `bnge_alloc_rx_rings()`, `bnge_alloc_tx_rings()`, `bnge_alloc_nq_tree()`, chip bring-up `bnge_init_chip()`, service work `bnge_sp_task()`, stats helpers, L2 filter table logic, and `bnge_netdev_alloc()` registration path.
- Dependencies/integration: depends on almost every other file in the subset: HWRM setup from `bnge_hwrm_lib.*`, link handling from `bnge_link.*`, ring memory from `bnge_rmem.*`, resource sizing from `bnge_resc.*`, and descriptor/layout definitions from `bnge_netdev.h` and `bnge_hw_def.h`.
- Risks/study notes: lifecycle ordering is delicate: IRQs, NAPI, HWRM resources, ring buffers, and stats state must unwind in the reverse order. RX uses page-pool direct recycling with a separate head pool when needed. Filter and multicast programming mixes RCU/refcount logic with firmware objects. `bnge_promisc_ok()` currently always returns true, so promiscuous-mode gating is effectively a stub.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_netdev.h`
- Purpose: central data-plane header defining descriptor formats, software ring state, VNIC/filter objects, stats buffers, queue mappings, and netdevice-private state.
- Important symbols: on-wire structs `tx_bd`, `rx_bd`, `tx_cmp`, software buffer records `bnge_sw_{tx,rx,rx_agg}_bd`, queue/ring structs (`bnge_cp_ring_info`, `bnge_nq_ring_info`, `bnge_rx_ring_info`, `bnge_tx_ring_info`, `bnge_napi`), `bnge_vnic_info`, `bnge_net`, and many ring-indexing macros.
- Dependencies/integration: includes `bnge_hw_def.h` and `bnge_link.h`; used broadly by netdev, resource, HWRM, and memory-management code. It also embeds hardware stats layouts from HSI via offset macros.
- Risks/study notes: this header is the structural glue of the driver, so field ownership matters. Many macros assume power-of-two ring masks and page-sized descriptor blocks. `bnge_tpa_info` and aggregation state indicate heavy dependence on TPA/GRO offload semantics.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_resc.c`
- Purpose: resource planning and reservation layer. It derives default RX/TX/NQ/stat/RSS/VNIC counts from firmware limits, shared-channel policy, and optional auxiliary/RDMA reservations, then asks firmware to reserve those resources.
- Important symbols: `bnge_reserve_rings()`, `bnge_fix_rings_count()`, `bnge_alloc_irqs()`, `bnge_net_init_dflt_config()`, `bnge_aux_init_dflt_config()`, `bnge_cal_nr_rss_ctxs()`, `bnge_get_rxfh_indir_size()`, and helpers for RSS indirection defaults and auxiliary MSI-X/stat-context budgeting.
- Dependencies/integration: consumes hardware caps populated by HWRM queries and updates `bd->tx_nr_rings`, `bd->rx_nr_rings`, `bd->nq_nr_rings`, `bd->hw_resc`, `bd->rss_indir_tbl`, and auxiliary-resource fields later consumed by `bnge_netdev.c`.
- Risks/study notes: ring-count adjustment logic differs for shared and separate channels; in shared mode the meaning of “max” is not the same as total RX+TX completion demand. Resource reservation can shrink previously requested counts, and that propagates into RSS table sizing and queue topology.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_resc.h`
- Purpose: declarations and small helpers for resource accounting, IRQ metadata, and power-of-two ring/page calculations.
- Important symbols: `struct bnge_hw_resc`, `struct bnge_hw_rings`, `struct bnge_irq`, prototypes for reservation/IRQ/default-config functions, and inline `bnge_adjust_pow_two()`.
- Dependencies/integration: included by netdev and ring-memory code; abstracts the resource state stored in `bnge_dev`.
- Risks/study notes: `bnge_adjust_pow_two()` is widely reused to translate requested descriptor counts into block counts; its “0 or 1 block becomes 1 or 2” behavior directly affects ring sizing.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_rmem.c`
- Purpose: coherent DMA allocator for descriptor rings and multi-level backing-store/context memory, including initialization patterns required by firmware.
- Important symbols: `bnge_alloc_ring()`, `bnge_free_ring()`, `bnge_alloc_ctx_mem()`, `bnge_free_ctx_mem()`, `bnge_init_ring_struct()`, plus internal context-page-table builders such as `bnge_alloc_ctx_pg_tbls()` and `bnge_setup_ctxm_pg_tbls()`.
- Dependencies/integration: works with `bnge_ring_mem_info`/`bnge_ctx_mem_type` from `bnge_rmem.h`, uses HWRM backing-store capability/config APIs from `bnge_hwrm_lib.c`, and is called by `bnge_netdev.c` to wire descriptor arrays into DMA memory.
- Risks/study notes: backing-store allocation supports one- and two-level page tables with firmware page-attribute programming. Cleanup paths must match nested allocation depth exactly. Context sizing depends on earlier firmware qcaps values and optional RoCE enablement, so partial/invalid caps can cascade into allocation or programming failures.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_rmem.h`
- Purpose: shared definitions for DMA ring-memory layout, BNGE-supported page sizes, backing-store context types, and ring metadata used across allocators and setup code.
- Important symbols/configuration: `struct bnge_ring_mem_info`, `struct bnge_ctx_pg_info`, `struct bnge_ctx_mem_type`, `struct bnge_ctx_mem_info`, `struct bnge_ring_struct`, page-size selection macros (`BNGE_PAGE_SHIFT`, `BNGE_RX_PAGE_SHIFT`, `BNGE_PAGE_SIZE`), context-type IDs (`BNGE_CTX_*`), and page-table attribute helper `BNGE_SET_CTX_PAGE_ATTR()`.
- Dependencies/integration: consumed by `bnge_rmem.c`, `bnge_hwrm_lib.c`, `bnge_netdev.c`, and `bnge_resc.h`; also depends on HSI backing-store type IDs and request bit definitions.
- Risks/study notes: compile-time page-size selection is nontrivial and feeds descriptor counts everywhere else. The header encodes firmware type numbering directly, so any HSI drift would affect the entire backing-store path.
