## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mac.c`
- Purpose: ASIC MAC/queue datapath bring-up, link state handling, pause-storm protection, firmware-backed sensor reads, and MAC/PCS/FEC/stat collection.
- Important symbols/config: `fbnic_mac_init_axi/qm/rxb/txb()` program AXI request/payload sizing, QM timing, FIFO layout, DWRR, MTU workaround, and queue calendars; `fifo_config[]` hard-codes RX buffer partitioning; `fbnic_mac_asic` is the concrete vtable bound by `fbnic_mac_init()`.
- Dependencies/integration: heavy use of register macros plus `rd32/wr32/wrfl`; couples to `fbnic_netdev` via `netdev_priv()` for FEC state, to firmware completion/mailbox APIs for sensors, and to phylink via `prepare/get_link/link_up/link_down`.
- Risks/study notes: many hardware assumptions are embedded in literals and comments (`704` outstanding beats, `4 * HZ` PMD training delay, MTU `+1` workaround, fixed pause/drop/ECN thresholds). Stats handling mixes clear-on-read and delta-from-old-register semantics, so reset/read ordering matters.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mac.h`
- Purpose: public MAC interface and constants shared across MAC, phylink, and PCI/service code.
- Important symbols/config: pause-storm conversion macros (`FBNIC_MAC_RXB_PS_TO`, default/max timeouts), jumbo limit `FBNIC_MAX_JUMBO_FRAME_SIZE`, PMD/link/FEC/AUI enums, `enum fbnic_sensor_id`, and `struct fbnic_mac` hook table.
- Dependencies/integration: forward-declares `struct fbnic_dev`; prototypes are consumed by phylink, PCI service task, and MAC init paths.
- Risks/study notes: several enums are bitmask-like rather than plain ordinals (`FEC`, `AUI`), so callers rely on bit semantics such as `FBNIC_AUI_MODE_R2` and `FBNIC_AUI_MODE_PAM4`.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mdio.c`
- Purpose: creates a synthetic Clause 45 MDIO bus exposing PMA/PMD and PCS views backed by MMIO registers rather than a discrete MDIO-attached PHY.
- Important symbols/config: `fbnic_mdio_read_pmd()` fabricates PMD identity/status and lane detect based on `fbd->pmd_state` and `fbn->aui`; `fbnic_mdio_read_pcs()/write_pcs()` remap the Synopsys vendor page bit (`DW_VENDOR`) onto the device-specific bit (`FBNIC_PCS_VENDOR`).
- Dependencies/integration: uses Linux `mii_bus` APIs, `pcs-xpcs.h` IDs, `fbnic_rd32/fbnic_wr32`, and `fbnic_netdev` private state; `fbnic_mdiobus_create()` is called during PCI probe before phylink creation.
- Risks/study notes: PMD writes are effectively no-ops beyond debug logging; PCS writes reject reserved registers and out-of-range addresses, so feature support is intentionally narrow.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_netdev.c`
- Purpose: netdevice lifecycle, RX mode/MAC filter synchronization, MTU/XDP/hwtstamp control, aggregate stats export, queue/stat ops wiring, and registration.
- Important symbols/config: `__fbnic_open()/fbnic_stop()` sequence resource allocation, firmware ownership, time/PTP, MAC IRQs, BMC RPC init, RSS/phylink; `__fbnic_set_rx_mode()` drives TCAM/MACDA/TCE rule programming; `fbnic_bpf()` only supports `XDP_SETUP_PROG`; `fbnic_netdev_ops` and `fbnic_stat_ops` define the kernel-facing surface.
- Dependencies/integration: orchestrates helpers from MAC, firmware, phylink, RPC, TX/RX, RSS, PTP, and BMC code; uses `fbnic_check_split_frames()` to reject XDP configurations incompatible with HDS threshold.
- Risks/study notes: RX mode sync uses bounded TCAM space and falls back to promisc/allmulti on `-ENOSPC`; DSN-derived MAC registration fails hard on invalid address to avoid provisioning ambiguity.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_netdev.h`
- Purpose: shared netdevice-private state definition and function declarations for the fbnic datapath/control plane.
- Important symbols/config: `struct fbnic_net` holds queue/ring pointers, NAPI vectors, phylink/PCS state, RSS tables/keys, time conversion cache, hwtstamp config, queue counts, and aggregate software stats.
- Dependencies/integration: includes CSR/RPC/TXRX headers because the private struct embeds those concepts directly; exported prototypes connect PCI, phylink, PTP, RX-mode, and datapath modules.
- Risks/study notes: `aui`/`fec` and `tx_pause` are cached policy/current-state values used across phylink and queue configuration, so stale updates would affect both link and drop-mode behavior.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_pci.c`
- Purpose: top-level PCI driver: probe/remove, PM suspend/resume, AER recovery, CSR access wrappers, service task scheduling, and failure-mode handling.
- Important symbols/config: `fbnic_rd32()/fbnic_fw_rd32()` treat all-ones MMIO reads as device loss and null out CSR bases; `fbnic_probe()` initializes devlink, IRQs, MAC, firmware mailbox/logging, stats, hwmon, MDIO, netdev, and PTP; service task polls stats, pause-storm state, FW heartbeat, BMC RPC, and NAPI depletion.
- Dependencies/integration: central coordinator for all subsystems in this subset; PM/AER paths reuse `__fbnic_open()`, `fbnic_up()`, queue reset, mailbox setup, and MAC reinit.
- Risks/study notes: probe intentionally returns success in “init failure mode” after partial failures so devlink remains available for recovery/firmware update; MMIO loss handling detaches the netdev and waits for reset instead of continuing unsafe access.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_phylink.c`
- Purpose: phylink glue between the synthetic PCS/MDIO layer and MAC control hooks.
- Important symbols/config: `fbnic_phylink_select_interface()` maps AUI encoding to Linux `phy_interface_t`; `fbnic_phylink_mac_ops` wires `prepare`, `finish`, `link_up`, and `link_down`; `fbnic_phylink_pmd_training_complete_notify()` advances PMD state from training to send-data after a time-gated stability check.
- Dependencies/integration: consumes `fbnic_mac` hooks, MDIO-backed `xpcs_create_pcs_mdiodev()`, and cached `fbn->aui/fec`; `phylink_pcs_change()` is used to nudge phylink once PMD training completes.
- Risks/study notes: `mac_config()` is empty, so most reconfiguration responsibility lives in firmware/MAC prep rather than phylink callbacks. PMD state transitions rely on memory barriers and `cmpxchg`, worth tracing carefully when studying link flaps.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_rpc.c`
- Purpose: programs RSS tables/keys, action TCAM, MACDA/IP TCAMs, BMC coexistence rules, and sync helpers for host/BMC MAC/IP filters.
- Important symbols/config: `fbnic_rss_reinit()` builds host/xcast RSS rules and optional timestamp destinations; `fbnic_bmc_rpc_init()` reserves MACDA/action entries for BMC addresses; `__fbnic_uc_sync/__fbnic_mc_sync/__fbnic_ip4_sync/__fbnic_ip6_sync()` allocate/update TCAM slots while preserving ordering constraints.
- Dependencies/integration: called from netdev RX-mode changes, open path, service task, and crash recovery; uses firmware capability bits such as `fw_cap.all_multi`, `need_bmc_tcam_reinit`, and `need_bmc_macda_sync`.
- Risks/study notes: this file encodes subtle packing/priority rules: shared MACDA space between host and BMC, reverse/forward TCE TCAM rewrite modes, and IPv4/IPv6 prefix ordering logic using inverted masks. These are high-risk areas for silent filtering regressions.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_rpc.h`
- Purpose: shared TCAM/RSS data structures, state enums, layout constants, and helper prototypes for RPC/filter programming.
- Important symbols/config: TCAM state machine (`DISABLED/VALID/ADD/DELETE`), MAC/IP/action/TCE entry counts, `struct fbnic_mac_addr`, `struct fbnic_ip_addr`, `struct fbnic_act_tcam`, RSS rule indexes, MAC owner bits, and reserved MACDA/action table regions.
- Dependencies/integration: consumed by netdev RX-mode code and RPC implementation; macros expose hardware field layouts used to pack TCAM entries.
- Risks/study notes: address ownership bits intentionally overlap action-table indices for host RSS rules, so the bitmap doubles as both ownership tracking and update targeting. Reserved indices for BMC, broadcast, host MAC, and promisc are core invariants.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_time.c`
- Purpose: NIC PTP/PHC implementation plus software expansion of truncated 40-bit datapath timestamps into 64-bit nanoseconds.
- Important symbols/config: `FBNIC_TS_HIGH_REFRESH_JIF` defines periodic refresh cadence for cached high bits; `fbnic_ptp_info` implements `adjfine`, `adjtime`, `gettimex64`, `settime64`, and aux work; `fbnic_ptp_reset()` initializes free-running counter/addend/output behavior.
- Dependencies/integration: uses `fbnic_rd32/wr32`, `struct fbnic_net` fields `time_high/time_offset/time_seq`, and Linux PTP worker/clock APIs; `fbnic_time_start/stop()` are called from open/stop paths.
- Risks/study notes: correctness depends on periodic refresh staying ahead of 40-bit wrap and on lock/seqcount discipline around `time_offset`. `fbnic_ptp_fresh_check()` only warns on refresh stalls; it does not self-heal timestamp ambiguity.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_tlv.c`
- Purpose: generic page-backed TLV message builder/parser used for firmware messaging, plus a self-test message/parser pair.
- Important symbols/config: alloc/build helpers (`fbnic_tlv_msg_alloc`, `fbnic_tlv_attr_put_*`, nesting helpers), parse/validate helpers (`fbnic_tlv_attr_validate`, `fbnic_tlv_attr_parse`, `_parse_array`, `fbnic_tlv_msg_parse`), and the embedded `fbnic_tlv_test_*` round-trip test machinery.
- Dependencies/integration: relies on format definitions from `fbnic_tlv.h`; uses kernel page allocation, endian helpers, and random generation. No transport is shown here, only message construction/decoding.
- Risks/study notes: message header length is in dwords while attribute length is in bytes, and nested attributes temporarily store dword counts before close-out. That mixed-unit convention is easy to misuse when extending the format.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_tlv.h`
- Purpose: TLV wire-format definitions, parser metadata types, helpers/macros, and test message IDs.
- Important symbols/config: `struct fbnic_tlv_hdr` bitfield layout, `FBNIC_TLV_MSG_ALIGN/SIZE`, `enum fbnic_tlv_type`, `struct fbnic_tlv_index`, `struct fbnic_tlv_parser`, builder/getter prototypes, and convenience macros like `fbnic_tlv_attr_put_int` / `fta_get_uint`.
- Dependencies/integration: used by TLV builder/parser code and likely by firmware mailbox code outside this subset; includes endian-sensitive bitfield handling.
- Risks/study notes: bitfield layout depends on `__LITTLE_ENDIAN_BITFIELD`/`__BIG_ENDIAN_BITFIELD`, so ABI assumptions are explicit. `FBNIC_TLV_RESULTS_MAX` bounds parser result arrays globally.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_txrx.c`
- Purpose: core datapath implementation for TX, RX, XDP, NAPI, queue allocation, DMA/page-pool management, interrupt rearming, queue enable/disable, flush, and runtime queue restart.
- Important symbols/config: TX path (`fbnic_xmit_frame_ring`, offload/timestamp mapping, completion cleaning), RX path (`fbnic_clean_rcq`, XDP execution, checksum/hash/timestamp population), ring/resource management (`fbnic_alloc_napi_vectors/resources`, `fbnic_enable/disable/fill/flush`), and queue mgmt ops for dynamic RX queue memory replacement.
- Dependencies/integration: deeply tied to `fbnic_netdev`, PTP time cache (`fbnic_ts40_to_ns()`), page-pool/XDP APIs, BQL/netdev queue APIs, and register layouts from `fbnic_csr.h`.
- Risks/study notes: multiple ring types share `struct fbnic_ring`, so behavior depends on flags and doorbell offset. High-risk logic includes descriptor accounting, partial cleanup around timestamps/XDP_TX, page-pool bias accounting, and idle polling/flush recovery.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_txrx.h`
- Purpose: shared queue/ring/XDP/stat structure definitions and datapath-facing constants/prototypes.
- Important symbols/config: queue sizing defaults/minima, descriptor budgeting (`FBNIC_MAX_SKB_DESC`, `FBNIC_MAX_RX_PKT_DESC`), HDS threshold constants, `struct fbnic_pkt_buff`, `struct fbnic_queue_stats`, `struct fbnic_rx_buf`, `struct fbnic_ring`, `struct fbnic_q_triad`, and `struct fbnic_napi_vector`.
- Dependencies/integration: included by netdev and datapath code; queue mgmt ops and enable/disable/resource APIs are exported for lifecycle control.
- Risks/study notes: `struct fbnic_ring` is intentionally polymorphic via unions for TX/RX/BDQ/RCQ use. Study any field with care in context, especially `deferred_head`, `page_pool`, and `buffer` union members.

## `sources/bpf-next/drivers/net/ethernet/micrel/Kconfig`
- Purpose: Kconfig menu for Micrel Ethernet drivers, unrelated to fbnic but part of the manifest subset.
- Important symbols/config: vendor gate `NET_VENDOR_MICREL`; device options `KS8842`, `KS8851`, `KS8851_MLL`, and `KSZ884X_PCI` with dependency/select clauses.
- Dependencies/integration: controls whether the corresponding Micrel driver objects are built and which common kernel subsystems they require (`SPI`, `PCI`, `PHYLIB`, `PTP_1588_CLOCK_OPTIONAL`, etc.).
- Risks/study notes: `NET_VENDOR_MICREL` has a broad dependency expression and defaults `y`, so the menu is usually visible; actual driver enablement still depends on each child symbol.

## `sources/bpf-next/drivers/net/ethernet/micrel/Makefile`
- Purpose: maps Micrel Kconfig symbols to object files.
- Important symbols/config: `CONFIG_KS8842 -> ks8842.o`, `CONFIG_KS8851 -> ks8851_common.o ks8851_spi.o`, `CONFIG_KS8851_MLL -> ks8851_common.o ks8851_par.o`, `CONFIG_KSZ884X_PCI -> ksz884x.o`.
- Dependencies/integration: directly reflects the Kconfig options in the neighboring `Kconfig`; shared `ks8851_common.o` is linked for both SPI and multiplexed-bus variants.
- Risks/study notes: no conditional complexity beyond symbol-to-object mapping; useful mainly as build linkage confirmation for the Micrel subtree.
