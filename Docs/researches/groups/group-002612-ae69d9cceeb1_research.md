## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.c`
- Purpose: maintains the `ionic_lif` software shadow of Rx filters, syncs it with firmware admin queue state, and replays filters after reset/reinit.
- Important symbols: `ionic_rx_filter_free`, `ionic_rx_filter_replay`, `ionic_rx_filter_save`, lookup helpers (`*_by_vlan`, `*_by_addr`, `*_rxsteer`), add/delete paths (`ionic_lif_filter_add`, `ionic_lif_filter_del`), and deferred reconciler `ionic_rx_filter_sync`.
- Dependencies: Linux `hlist`/spinlocks, `devm_kzalloc`, `hash_32`, endian helpers, admin queue helpers (`ionic_adminq_post_wait*`), and `lif->identity->eth.max_ucast_filters`.
- Integration role: this is the L2 filter state machine for VLAN/MAC programming. It stores the original add command in each `ionic_rx_filter`, so reset replay and later delete/sync operations can reuse the exact firmware payload.
- Risks: MAC hashing uses `*(u32 *)addr`, so bucket selection depends on only 4 of 6 bytes and assumes unaligned loads are acceptable; `MAC_VLAN` is only partially handled here; counters such as `nvlans`/`nucast`/`nmcast` track intended state more than guaranteed FW state because several FW delete/add errors are intentionally tolerated.
- Study notes: `NEW`/`OLD` entries are copied to temporary lists in `ionic_rx_filter_sync` so FW I/O happens outside the lock; VLAN capacity is learned opportunistically from `-ENOSPC`; replay rebuilds the `by_id` hash with new FW-assigned `filter_id` values.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.h`
- Purpose: defines the in-memory Rx filter model and public filter-management API for the Ionic driver.
- Important symbols: `enum ionic_filter_state` (`SYNCED`, `NEW`, `OLD`), `struct ionic_rx_filter`, `struct ionic_rx_filters`, `IONIC_RX_FILTER_HASH_BITS/HLISTS`, and exported helpers for init/deinit/replay/sync/lookups.
- Dependencies: relies on `struct ionic_rx_filter_add_cmd`, `struct ionic_admin_ctx`, `struct ionic_lif`, and kernel `hlist`/spinlock types from included driver headers.
- Integration role: this header is the contract between filter-control code and the rest of the LIF code; the `cmd` copy inside each filter is the ABI-critical replay/delete payload.
- Risks: exposes raw hash-table sizing as fixed constants, so each `lif` allocates 1024 buckets for both `by_hash` and `by_id`; API surface is intentionally narrow and does not expose every helper defined in the `.c`.
- Study notes: `IONIC_RXQ_INDEX_ANY` hints this filter layer can describe steering state beyond simple MAC/VLAN admission, even though this file subset mostly exercises MAC/VLAN handling.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_stats.c`
- Purpose: defines the driver’s software-visible statistics groups and implements name/count/value extraction for ethtool-style reporting.
- Important symbols: descriptor arrays `ionic_lif_stats_desc`, `ionic_port_stats_desc`, `ionic_tx_stats_desc`, `ionic_rx_stats_desc`; aggregators `ionic_get_lif_stats`, `ionic_sw_stats_get_*`; exported table `ionic_stats_groups`.
- Dependencies: `ionic_stats.h` descriptor macros, per-queue stats arrays on `struct ionic_lif`, `ionic_get_stats64`, and port stats from `lif->ionic->idev.port_info->stats`.
- Integration role: converts internal counter layouts into a stable string/value ordering. `ionic_stats_groups` is the dispatch table other code can iterate to populate ethtool output.
- Risks: `MAX_Q(lif)` uses `real_num_tx_queues` for both Tx and Rx traversal, so queue symmetry is assumed; stats are read locklessly and are snapshot/best-effort rather than strongly synchronized.
- Study notes: software LIF stats are aggregated first, then raw little-endian port stats are read directly, then per-Tx/per-Rx queue counters are appended. String order and value order are deliberately identical.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_stats.h`
- Purpose: shared stats metadata definitions: descriptor macros, group callback interface, and offset-based counter readers.
- Important symbols: `IONIC_*_STAT_DESC` macros, `struct ionic_stats_group_intf`, `IONIC_READ_STAT64`, `IONIC_READ_STAT_LE64`, and `struct ionic_stat_desc`.
- Dependencies: `offsetof`, `ETH_GSTRING_LEN`, endian conversion helpers, and the various stats struct types named in the macros.
- Integration role: provides the generic mechanism used by `ionic_stats.c` to describe counters without hardcoding per-field access logic in every reporting path.
- Risks: offset-based casts have no type safety; if a descriptor points at the wrong field type or a struct layout changes, reads silently become wrong.
- Study notes: this is a lightweight reflection layer for C structs; the interface is intentionally minimal: count, strings, values.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_txrx.c`
- Purpose: main Ionic datapath implementation for Tx, Rx, NAPI servicing, DMA mapping/unmapping, page-pool buffer management, XDP, checksum offload, TSO, HW timestamping, and interrupt moderation feedback.
- Important symbols: doorbell helpers (`ionic_txq_poke_doorbell`, `ionic_rxq_poke_doorbell`), Rx builders (`ionic_rx_build_skb`, `ionic_rx_copybreak`, `ionic_run_xdp`, `ionic_rx_fill`), Tx mappers/cleaners (`ionic_tx_map_skb`, `ionic_tx_clean`, `ionic_tx_tso`, `ionic_tx`), CQ service functions, and entrypoints `ionic_start_xmit` / `ionic_xdp_xmit`.
- Dependencies: Linux skb/NAPI/page_pool/XDP/DMA APIs, driver queue/CQ abstractions, descriptor encoders like `encode_txq_desc_cmd`, interrupt crediting, and PHC timestamp conversion via `ionic_lif_phc_ktime`.
- Integration role: this is the runtime fast path. It consumes queue state configured elsewhere, updates per-queue stats consumed by `ionic_stats.c`, and exposes the ndo/XDP transmit entrypoints plus NAPI poll handlers declared in `ionic_txrx.h`.
- Risks: correctness depends on strict queue ownership and ring index invariants; DMA map/unmap paths are delicate across normal skb and XDP flows; `ionic_tx_descs_needed` may linearize a GSO skb in place; the visible XDP frag sync loop uses `buf_info->page_offset` for later frags, which is worth checking closely for multi-buffer XDP correctness.
- Study notes: small Rx packets use copybreak into a linear skb and immediately recycle the page; larger packets stay in page-pool-backed frags for GRO. TSO stores mapping ownership on the first descriptor only and relies on completion walking up to `comp_index` to reclaim everything.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_txrx.h`
- Purpose: declares the externally used Tx/Rx datapath entrypoints for the Ionic driver.
- Important symbols: `ionic_rx_fill`, `ionic_rx_empty`, `ionic_tx_empty`, NAPI handlers, `ionic_start_xmit`, `ionic_rx_service`, `ionic_xdp_xmit`, and `ionic_tx_flush`.
- Dependencies: forward declaration of `struct bpf_prog`; concrete queue/CQ/netdev types come from other driver/kernel headers.
- Integration role: boundary between datapath implementation and the rest of the driver; callers only need this header to hook NAPI and ndo/xdp operations.
- Risks: small surface area means callers must already respect queue/CQ lifecycle assumptions established elsewhere; no comments here document locking or context requirements.
- Study notes: the presence of both `ionic_rx_service` and NAPI handlers shows some call sites want single-completion service while others want poll-loop orchestration.

## `sources/bpf-next/drivers/net/ethernet/qlogic/Kconfig`
- Purpose: build-time configuration menu for QLogic/Marvell Ethernet drivers under `drivers/net/ethernet/qlogic`.
- Important symbols: top-level `NET_VENDOR_QLOGIC`; driver options `QLA3XXX`, `QLCNIC`, `NETXEN_NIC`, `QED`, `QEDE`; feature toggles such as `QLCNIC_SRIOV`, `QLCNIC_DCB`, `QLCNIC_HWMON`, `QED_SRIOV`.
- Dependencies: mostly `PCI`; some entries select `FW_LOADER`, `ZLIB_INFLATE`, `CRC8`, `CRC32`, `NET_DEVLINK`, or depend on `DCB`, `PCI_IOV`, `PTP_1588_CLOCK_OPTIONAL`.
- Integration role: feeds the `Makefile` object selection and determines which subdirectories/drivers are even visible to the kernel config system.
- Risks: several feature booleans default to `y` under their parent, so enabling a driver can implicitly enable extra functionality unless a config explicitly turns it off; hidden bools like `QED_LL2` rely on other Kconfig logic not shown here.
- Study notes: `NET_VENDOR_QLOGIC` is only a menu gate; the help text explicitly says it mainly controls whether the child questions are asked.

## `sources/bpf-next/drivers/net/ethernet/qlogic/Makefile`
- Purpose: maps QLogic Kconfig symbols to the concrete driver objects/subdirectories that should be built.
- Important symbols: `obj-$(CONFIG_QLA3XXX)`, `obj-$(CONFIG_QLCNIC)`, `obj-$(CONFIG_NETXEN_NIC)`, `obj-$(CONFIG_QED)`, `obj-$(CONFIG_QEDE)`.
- Dependencies: the Kconfig symbols defined in the adjacent `Kconfig`.
- Integration role: top-level build router for the QLogic Ethernet vendor subtree.
- Risks: minimal; this file is simple dispatch logic only.
- Study notes: `QED` and `QEDE` are split, so the Ethernet driver depends on a separately built core directory.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/Makefile`
- Purpose: builds the NetXen NIC driver as one composite object.
- Important symbols: `netxen_nic-y := netxen_nic_hw.o netxen_nic_main.o netxen_nic_init.o netxen_nic_ethtool.o netxen_nic_ctx.o`.
- Dependencies: enabled by `CONFIG_NETXEN_NIC` from parent Kconfig/Makefile.
- Integration role: shows the driver’s source partitioning: hardware access, main netdev logic, init/firmware setup, ethtool surface, and context-management code.
- Risks: none beyond normal multi-object linkage expectations.
- Study notes: only five translation units are linked, so `netxen_nic.h` is the main shared header glue.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic.h`
- Purpose: central NetXen driver header covering firmware/ASIC constants, DMA descriptor layouts, ring/context structures, adapter state, firmware command enums, minidump metadata, and shared function prototypes.
- Important symbols: descriptor structs `cmd_desc_type0`, `rcv_desc`, `status_desc`; context mailbox structs `nx_hostrq_*` / `nx_cardrsp_*`; `struct netxen_adapter`; board/revision enums; CRB command enums (`NX_CDRP_CMD_*`); lock/access macros `NXRD32`/`NXWR32` and semaphore wrappers.
- Dependencies: Linux PCI/net/skb/firmware/ethtool headers plus `netxen_nic_hdr.h` and `netxen_nic_hw.h`.
- Integration role: this is both the internal driver contract and part of the firmware/hardware ABI. Many structs here are DMA-visible and must match device expectations exactly.
- Risks: extremely macro-heavy and layout-sensitive; changes to struct packing, endian handling, or constant values can break firmware communication; `netxen_nic_get_brd_name_by_type` uses `strcpy` into a caller-provided buffer and assumes enough space.
- Study notes: the file clearly supports two eras of hardware behavior: older P2 “legacy context” setup and newer firmware-command-driven context creation. The adapter struct also embeds minidump state, function-pointer-based hw ops, and ring ownership.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_ctx.c`
- Purpose: implements firmware command submission/polling, Rx/Tx context creation/destruction, coherent ring/context allocation, PHY/MTU control commands, and minidump template setup.
- Important symbols: `netxen_issue_cmd`, `netxen_poll_rsp`, `nx_fw_cmd_create_rx_ctx`, `nx_fw_cmd_create_tx_ctx`, `netxen_alloc_hw_resources`, `netxen_free_hw_resources`, `netxen_setup_minidump`, and static register tables `ctx_addr_sig_regs` / `recv_crb_registers`.
- Dependencies: DMA coherent allocation, register macros from `netxen_nic_hdr.h`, adapter access wrappers, API semaphore locking, and revision checks (`NX_IS_REVISION_P2`).
- Integration role: this is the firmware-facing control plane behind device bring-up/reset and several ethtool operations. It translates driver ring allocations into mailbox structures or legacy CRB programming depending on chip revision.
- Risks: command polling can hold the API lock for up to `NX_OS_CRB_RETRY_COUNT` ms; context setup has many staged coherent allocations and split cleanup paths; `netxen_get_minidump_template` logs mismatches but still returns success, so later checksum validation is the real safeguard.
- Study notes: newer hardware returns CRB producer/consumer register addresses in DMA responses; older P2 devices use hardcoded register tables and a signature register write to publish context memory.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_ethtool.c`
- Purpose: NetXen ethtool implementation for metadata, link settings, register dumps, EEPROM reads, ring sizing, pause settings, self-tests, driver stats, WoL, interrupt coalescing, and firmware dump control/extraction.
- Important symbols: `netxen_nic_gstrings_stats`, `netxen_nic_get_link_ksettings`, `netxen_nic_get_regs`, `netxen_nic_set_ringparam`, `netxen_set_intr_coalesce`, dump helpers, and exported `netxen_nic_ethtool_ops`.
- Dependencies: adapter state from `netxen_nic.h`, register macros from `netxen_nic_hdr.h`, EEPROM/flash helpers, context reset helper, and firmware control helpers like `nx_fw_cmd_set_gbe_port`.
- Integration role: primary userspace control/observability surface. It consumes driver stats, live CRB/MMIO state, and minidump support established in the context code.
- Risks: board- and revision-specific branches are dense, so unsupported board IDs fail noisily; stats use offset/size table reads into `struct netxen_adapter`; firmware dump controls accept magic numeric flags that can trigger reset/dump behavior from userspace.
- Study notes: link mode reporting is not generic; it maps board IDs, module types, and live link-event state into ethtool semantics. Dump data is single-consumption because the capture buffer is freed after extraction.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hdr.h`
- Purpose: low-level hardware register/address map header for NetXen ASICs, including CRB hub/agent addressing, MMIO windows, NIC/NIU registers, PCIe semaphore/interrupt registers, flash opcodes, and link-state helpers.
- Important symbols: `NETXEN_NIC_REG`, `NETXEN_NIC_REG_2`, `NX_CDRP_*_OFFSET`, CRB window macros, NIU/XGE register definitions, link-state macros, semaphore register macros, and `NX_LEGACY_INTR_CONFIG`.
- Dependencies: kernel integer types only; consumed by all NetXen sources that touch hardware.
- Integration role: hardware ABI layer beneath `netxen_nic.h`. Context setup, ethtool register dumps, PHY/link handling, and firmware command plumbing all depend on these exact offsets and windowing rules.
- Risks: pure macro arithmetic with many function/port-indexed expressions; callers can silently hit wrong MMIO regions if they choose the wrong window or revision path. This file encodes hardware contracts directly rather than discovering them dynamically.
- Study notes: it mixes ASIC topology, register rebasing, flash commands, and interrupt routing in one place. Reading it alongside `netxen_nic_ctx.c` makes the legacy-vs-firmware-managed context split much easier to follow.
