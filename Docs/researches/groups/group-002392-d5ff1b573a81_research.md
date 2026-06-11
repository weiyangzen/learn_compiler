## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_nic.c`
- Purpose: top-level NIC lifecycle and policy layer for the Atlantic driver. It owns default config, netdev registration, vector/ring bring-up/teardown, link-state handling, packet submission, stats export, QoS/PTP/MACSEC coordination, and firmware-mediated settings.
- Important symbols/config: module params `aq_itr`, `aq_itr_tx`, `aq_itr_rx`; RSS setup via `aq_nic_rss_init`; vector selection in `aq_nic_cfg_update_num_vecs`; startup defaults in `aq_nic_cfg_start`; link handling in `aq_nic_update_link_status`; TX mapping paths `aq_nic_map_skb` and `aq_nic_map_xdp`; queueing path `aq_nic_xmit` / `aq_nic_xmit_xdpf`; TC/QoS entrypoints `aq_nic_setup_tc_*`.
- Dependencies/integration: dispatches almost everything through `aq_hw_ops` and `aq_fw_ops`; allocates `aq_vec` instances, invokes `aq_ptp_*`, `aq_phy_*`, `aq_macsec_*`, and PCI IRQ helpers; exports ethtool-facing state through regs/stats/link-ksettings helpers.
- Risks/study notes: queue/vector math assumes power-of-two RSS vectors and consistent `AQ_NIC_CFG_TCVEC2RING`/`AQ_NIC_RING2QMAP` mappings; start/stop error paths rely on callers or later teardown for cleanup; TX DMA mapping error unwinds are subtle because context descriptors are encoded in the same ring buffer; PTP is auto-disabled when TC count exceeds `AQ_HW_PTP_TC`; link changes reprogram moderation/PTP/flow-control, so ordering bugs here would be high impact.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_nic.h`
- Purpose: main NIC-facing public header defining device config/state and exported control APIs for the rest of the driver.
- Important symbols/config: `struct aq_nic_cfg_s` is the central runtime config object; `struct aq_nic_s` holds rings, vectors, hw/fw ops, timers, IRQ bookkeeping, PTP/MACSEC state, multicast/VLAN/filter state; flow-control enums `aq_fc_mode`; flags like `AQ_NIC_LINK_DOWN`, `AQ_NIC_PTP_DPATH_UP`; ring/queue mapping macros `AQ_NIC_CFG_TCVEC2RING` and `AQ_NIC_RING2QMAP`.
- Dependencies/integration: pulls in `aq_rss.h`, `aq_hw.h`, Linux net/XDP headers, and forward-declares ring/vector/PTP/filter types so the whole driver can share one NIC abstraction.
- Risks/study notes: queue-mapping macros are foundational and easy to misuse when `tc_mode` changes; `aq_nic_s` mixes slow-path control, IRQ state, and data-path pointers, so lifetime rules matter; filter bookkeeping fields in `aq_hw_rx_fltrs_s` are shared with PTP/filter code and deserve cross-file tracing.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.c`
- Purpose: PCI bus glue for device discovery, BAR mapping, IRQ-vector allocation, probe/remove/shutdown, and PM suspend/resume.
- Important symbols/config: `aq_pci_tbl` device IDs; `hw_atl_boards[]` maps `(device, revision)` to `aq_hw_ops` and `aq_hw_caps`; `aq_pci_probe_get_hw_by_id`; `aq_pci_probe`; `aq_pci_func_alloc_irq` / `aq_pci_func_free_irqs`; PM helpers `aq_suspend_common` and `atl_resume_common`.
- Dependencies/integration: creates the `net_device`/`aq_nic_s`, selects A0/B0/ATL2 hardware backends, requests PCI resources, maps MMIO, allocates IRQ vectors, then hands control to NIC-layer init/register paths.
- Risks/study notes: BAR scan only looks through BARs `0..3`; IRQ free logic uses a 32-bit `msix_entry_mask`; probe allocates an extra IRQ for PTP plus service IRQs before `aq_nic_cfg_start`; suspend/resume depends on `aq_nic_stop/deinit/init/start` sequencing staying symmetric.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.h`
- Purpose: small public interface for PCI-layer helpers and board-revision mapping.
- Important symbols/config: `struct aq_board_revision_s`; exported IRQ helpers and PCI driver registration functions.
- Dependencies/integration: included by NIC and bus code to connect PCI discovery with NIC/hardware abstractions.
- Risks/study notes: header is thin; most meaning comes from how `aq_pci_probe_get_hw_by_id` populates ops/caps and how IRQ helpers interact with `aq_nic_s`.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_phy.c`
- Purpose: low-level MDIO/PHY access utilities plus PHY presence detection and the PHY-side PTP-disable workaround.
- Important symbols/config: `aq_mdio_busy_wait`, `aq_mdio_read_word`, `aq_mdio_write_word`, semaphore-protected `aq_phy_read_reg`/`aq_phy_write_reg`, `aq_phy_init_phy_id`, `aq_phy_init`, `aq_phy_disable_ptp`.
- Dependencies/integration: uses Atlantic low-level MDIO register helpers from `hw_atl_llh*`; called from NIC init, PTP/extts code, and B0 hardware helpers that read PHY-backed timestamp/GPIO state.
- Risks/study notes: MDIO paths use polling timeouts and a firmware semaphore; failures collapse to sentinel values like `0xffff`/`0xffffffff`; `aq_phy_disable_ptp` clears `HW_ATL_PTP_DISABLE_MSK`, so the naming suggests a hardware-defined polarity worth verifying against register docs.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_phy.h`
- Purpose: declaration header for PHY/MDIO helpers.
- Important symbols/config: `HW_ATL_PHY_ID_MAX`, prototypes for raw MDIO access, semaphore-protected register access, PHY detection, and PTP disable.
- Dependencies/integration: bridges generic driver code to Atlantic LLH register helpers and `aq_hw_s`.
- Risks/study notes: semantics of “valid” PHY ID and vendor register usage are defined in the C file, not here.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ptp.c`
- Purpose: full PTP/1588 support layer: clock registration, timestamp conversion, dedicated PTP rings/IRQ/NAPI, hwtstamp filters, GPIO perout/PPS/extts, timeout handling, and link-speed-dependent ingress/egress correction.
- Important symbols/config: private `struct aq_ptp_s`; `aq_ptp_tm_offset_set`; skb ring helpers for pending TX timestamp SKBs; `aq_ptp_adjfine/adjtime/gettime/settime`; filter setup in `aq_ptp_prepare_filters`; ring/NAPI path `aq_ptp_poll`; clock bring-up in `aq_ptp_init`; external timestamp polling via `poll_sync`.
- Dependencies/integration: gated by `CONFIG_PTP_1588_CLOCK`; depends on hardware ops for timestamp reads/conversion/GPIO control, on NIC filter reservation APIs, on ring primitives for dedicated PTP TX/RX/HWTS rings, and on PCI IRQ allocation.
- Risks/study notes: this layer is tightly coupled to hardware capabilities and firmware mailbox data; timestamp delivery relies on skb FIFO ordering in `skb_ring`; TX timeout cleanup can drop outstanding timestamp associations; filter enable/disable paths manipulate shared NIC filter resources; extts support polls a PHY-backed timestamp source instead of receiving edge interrupts directly.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ptp.h`
- Purpose: public PTP API plus compile-time stubs when PTP support is unavailable.
- Important symbols/config: reserved ring indices `PTP_8TC_RING_IDX`, `PTP_4TC_RING_IDX`, `PTP_HWST_RING_IDX`; `aq_ptp_ring_idx`; exported lifecycle, TX, hwtstamp, ring-stat, and link-change helpers; non-PTP inline fallbacks.
- Dependencies/integration: used by NIC, ring, and hardware code to detect and route PTP traffic and resources.
- Risks/study notes: ring-index constants encode ABI-like assumptions about TC layout and available hardware queues; fallback stubs make PTP call sites compile cleanly, so runtime behavior depends heavily on `CONFIG_PTP_1588_CLOCK`.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ring.c`
- Purpose: generic TX/RX ring memory management and data-path logic, including page recycling, DMA mapping/unmapping, RX clean/fill, TX clean, and XDP receive/transmit integration.
- Important symbols/config: RX page lifecycle helpers `aq_alloc_rxpages`/`aq_get_rxpages`; ring allocation/init/free; queue state management `aq_ring_update_queue_state`; TX reclaim `aq_ring_tx_clean`; XDP path `aq_xdp_xmit`, `aq_xdp_run_prog`, `__aq_ring_xdp_clean`; skb RX path `__aq_ring_rx_clean`; HW timestamp RX cleanup for PTP.
- Dependencies/integration: uses `aq_nic` queue mappings, `aq_ptp_extract_ts`, `aq_vec` NAPI context, XDP core helpers, and hardware-specific descriptor interpretation supplied earlier by `hw_*_rx_receive`.
- Risks/study notes: RX page reuse logic depends on page refcounts and per-ring `page_offset/frame_max/tail_size`; XDP multibuffer handling is present and conditioned on `prog->aux->xdp_has_frags`; cleaning logic for jumbo/LRO chains is fragile and worth tracing with descriptor producer logic; PTP RX trims timestamp trailers before skb delivery.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ring.h`
- Purpose: ring descriptor-side data structures and public ring helpers.
- Important symbols/config: `struct aq_rxpage`; packed `struct aq_ring_buff_s` which multiplexes RX metadata, TX context, and EOP ownership; per-ring RX/TX stats structs; `struct aq_ring_s`; `struct aq_ring_param_s`; inline helpers `aq_ring_next_dx` and `aq_ring_avail_dx`.
- Dependencies/integration: central contract between generic ring code and hardware backends that fill/consume descriptors.
- Risks/study notes: `aq_ring_buff_s` packing and unions are performance-driven and easy to misread; the same fields mean different things for SOP/EOP/context descriptors; `aq_ring_avail_dx` semantics are critical for queue-stop thresholds and must match producer/consumer wrap rules.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_rss.h`
- Purpose: RSS parameter container shared between NIC config and hardware programming.
- Important symbols/config: `struct aq_rss_parameters` with `base_cpu_number`, indirection table, and hash key storage sized by `AQ_CFG_RSS_*` constants.
- Dependencies/integration: initialized in `aq_nic_rss_init`, consumed by A0/B0 RSS programming ops.
- Risks/study notes: the hash key array is stored as `u32[]` but initialized from bytes in `aq_nic.c`, so endianness/swab handling is in hardware backends.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_utils.h`
- Purpose: tiny atomic flag-manipulation helpers shared across the driver.
- Important symbols/config: `aq_utils_obj_set`, `aq_utils_obj_clear`, `aq_utils_obj_test`.
- Dependencies/integration: used for NIC/hardware/PTP status flags in both control and interrupt paths.
- Risks/study notes: wrappers use `atomic_cmpxchg` loops on an `atomic_t` treated as a bitmask; callers rely on them for state transitions, but there is no richer ordering or lock annotation here.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_vec.c`
- Purpose: NAPI/IRQ aggregation layer that groups one TX ring and one RX ring per traffic class into a vector bound to one interrupt/CPU affinity target.
- Important symbols/config: private `struct aq_vec_s`; `aq_vec_poll`; allocation/init/start/stop/deinit/free helpers; ISR entrypoints `aq_vec_isr` and `aq_vec_isr_legacy`; stats export `aq_vec_get_sw_stats`.
- Dependencies/integration: owns per-vector ring pairs built on `aq_ring_*`; uses hardware ops for head updates/start/stop/IRQ masking; allocated from NIC registration/startup code and optionally wired to affinity hints by PCI code.
- Risks/study notes: `ring[AQ_CFG_TCS_MAX][2]` stores TX/RX by convention via `AQ_VEC_TX_ID`/`AQ_VEC_RX_ID`; poll budget is shared across all TCs on a vector; legacy INTx path reads a global IRQ status and conditionally re-enables interrupts, so masking behavior differs from MSI/MSI-X.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_vec.h`
- Purpose: public declarations for vector/NAPI/IRQ helpers.
- Important symbols/config: exported ISR, allocation/lifecycle, affinity-mask, TC-validation, and software-stat APIs.
- Dependencies/integration: ties together NIC, ring, and hardware layers.
- Risks/study notes: the concrete `struct aq_vec_s` is intentionally private to the C file, so external code interacts only through helper functions.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0.c`
- Purpose: A0-generation hardware backend implementing `aq_hw_ops` for reset, init, RSS/offload setup, descriptor programming, IRQ control, packet filtering, multicast programming, and interrupt moderation.
- Important symbols/config: capability presets `hw_atl_a0_caps_*`; core ops such as `hw_atl_a0_hw_init`, `hw_atl_a0_hw_ring_tx_xmit`, `hw_atl_a0_hw_ring_rx_receive`, `hw_atl_a0_hw_interrupt_moderation_set`; exported ops table `hw_atl_ops_a0`.
- Dependencies/integration: consumed through `aq_hw_ops` selected in PCI probe; programs hardware based on `aq_nic_cfg`, RSS params, ring structures, and firmware ops.
- Risks/study notes: A0 supports only one TC (`HW_ATL_A0_TC_MAX 1`) and fewer advertised features than B0; RX receive path contains legacy/workaround logic for early descriptors and small-packet checksum behavior; TX path has no VLAN-context handling, unlike B0.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0.h`
- Purpose: declarations for A0 capability tables and ops table.
- Important symbols/config: `hw_atl_a0_caps_aqc100/107/108/109`, `hw_atl_ops_a0`.
- Dependencies/integration: referenced by PCI board-selection logic.
- Risks/study notes: no functional logic here; the real study value is mapping these symbols to probe-time device IDs.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0_internal.h`
- Purpose: A0-specific constants for queue counts, descriptor formats, limits, IRQ numbers, RSS table geometry, and firmware expectations.
- Important symbols/config: MTU and ring constants, TXD/RXD bit masks, `HW_ATL_A0_TC_MAX`, `HW_ATL_A0_RSS_MAX`, descriptor minimum/maximum counts, expected FW version.
- Dependencies/integration: used by the A0 backend to encode descriptors and program hardware registers.
- Risks/study notes: these constants are effectively ABI for A0 descriptor handling; compare them directly with the B0 internal header to understand feature expansion and changed semantics.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.c`
- Purpose: B0-generation hardware backend with richer feature support: multi-TC QoS, VLAN RX/TX offload, LRO, PTP clocking/timestamps/GPIO, loopback, per-TC rate limits, thermal sensor access, and module EEPROM reads, in addition to the core A0-like ring/IRQ/filter work.
- Important symbols/config: capability presets `hw_atl_b0_caps_*`; QoS/rate-limit setup in `hw_atl_b0_hw_qos_set` and `hw_atl_b0_hw_init_tx_tc_rate_limit`; enhanced RX/TX descriptor handling; PTP helpers such as `hw_atl_b0_get_ptp_ts`, `hw_atl_b0_adj_clock_freq`, `hw_atl_b0_get_sync_ts`, `hw_atl_b0_rx_extract_ts`, `hw_atl_b0_extract_hwts`; exported ops table `hw_atl_ops_b0`.
- Dependencies/integration: selected by PCI probe for B0/B1-class devices; called via `aq_hw_ops` from NIC/PTP/ring code; PHY register helpers are used for some PTP/external timestamp functions.
- Risks/study notes: this file is the main hardware feature delta from A0; descriptor TX path interleaves GSO and VLAN context descriptors; RX logic supports stripped VLAN tags and LRO chain reconstruction; rate-limit math depends on link speed and TC masks; several helpers send firmware requests, so clock behavior spans hardware and firmware responsibilities.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.h`
- Purpose: declarations for B0 capability presets, ops table, and selected helper functions shared across the driver.
- Important symbols/config: `hw_atl_b0_caps_*`, aliases mapping `aqc* s` variants to the same caps, `hw_atl_ops_b0`, public helpers for ring init/receive, RSS control, MAC address set, flow control, loopback, IRQs, and packet filters.
- Dependencies/integration: used by PCI board matching and by code that needs specific B0 helper entrypoints beyond the ops table.
- Risks/study notes: aliasing `hw_atl_ops_b1` to `hw_atl_ops_b0` signals that “B1” devices reuse this implementation in the visible subset.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0_internal.h`
- Purpose: B0-specific constants for descriptor fields, queue limits, LRO/RSS layout, PTP buffer reservations, interrupt moderation bounds, and hardware register-related values.
- Important symbols/config: enlarged MTU, `HW_ATL_B0_TC_MAX 8`, VLAN/LRO/RSS masks, PTP buffer sizes, RXD status field definitions, interrupt moderation min/max, rate-control-related constants, expected FW version.
- Dependencies/integration: directly shapes B0 descriptor encoding/decoding and capability logic in `hw_atl_b0.c`.
- Risks/study notes: this is the reference for interpreting B0 RX/TX descriptor fields and packet-type bits; comparing these definitions with A0 explains why generic ring code can stay mostly shared while backend receive/transmit parsing diverges.
