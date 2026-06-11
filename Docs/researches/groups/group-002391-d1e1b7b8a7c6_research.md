## `sources/bpf-next/drivers/net/ethernet/apple/bmac.c`
- Purpose: PowerMac BMAC Ethernet driver using `macio` resources plus two DBDMA engines for RX/TX. It owns probe/open/close, chip init, MIF/SROM access, interrupt handling, multicast programming, and timeout recovery.
- Important symbols: `struct bmac_data` is the driver state; `N_RX_RING`/`N_TX_RING`, `RX_BUFLEN`, `TX_TIMEOUT` size the software/DMA rings; `dbdma_*` helpers abstract big-endian DBDMA register access; `bmac_probe`, `bmac_open`, `bmac_close`, `bmac_output`, `bmac_rxdma_intr`, `bmac_txdma_intr`, `bmac_misc_intr` are the main control/data paths.
- Dependencies/integration: depends on `bmac.h` register definitions, PowerMac `macio`/`pmac_call_feature`, OF properties for MAC address, Linux netdev/ethtool APIs, and old PowerPC DMA helpers like `virt_to_bus`/`bus_to_virt`. It registers as a `macio_driver` matched by OF names.
- Risks: `bmac_verify_checksum()` is effectively a stub and always returns success; TX timeout infrastructure is mostly dormant (`bmac_set_timeout()` is not used in the normal TX path); queued SKBs in `bp->queue` are not explicitly drained in `bmac_close()`; the driver uses legacy non-DMA-API address translation and many direct timing/MMIO assumptions.

## `sources/bpf-next/drivers/net/ethernet/apple/bmac.h`
- Purpose: register map and bit definitions for the Apple “Big Mac” controller.
- Important symbols: offsets like `XIFC`, `STATUS`, `TXCFG`, `RXCFG`, `BHASH*`; interrupt/status masks such as `RxErrorMask`, `TxErrorMask`, `EnableNormal`; MAC control bits like `TxMACEnable`, `RxMACEnable`, `RxPromiscEnable`, `RxHashFilterEnable`.
- Dependencies/integration: consumed directly by `bmac.c` for chip reset, FIFO setup, interrupt masking, multicast hash programming, and MAC address loading.
- Study notes: this header is the hardware contract for `bmread()`/`bmwrite()`. The status/interrupt bits are shared between `STATUS` and `INTDISABLE`, which explains the driver’s read-to-clear and mask programming style.

## `sources/bpf-next/drivers/net/ethernet/apple/mace.c`
- Purpose: PowerMac MACE Ethernet driver using `macio` and DBDMA, with classic ring management and MACE-specific TX/RX error handling.
- Important symbols: `struct mace_data` tracks mapped MACE/DBDMA registers, rings, timeout state, selected port, and chip revision; `BROKEN_ADDRCHG_REV` gates special address/filter programming; `mace_reset`, `mace_open`, `mace_close`, `mace_xmit_start`, `mace_interrupt`, `mace_rxdma_intr`, `mace_tx_timeout` define the lifecycle and data path.
- Dependencies/integration: depends on `mace.h` for register layout, `macio`/OF for resources and MAC address, Linux netdev APIs, and legacy `virt_to_bus`. It registers as a `macio_driver` named `"mace"`.
- Risks: heavy reliance on old bus-address helpers and hand-built DBDMA descriptors; RX length accounting depends on MACE appending status bytes and on subtle Ethernet-vs-802.3 handling; `dummy_buf` allows RX DMA to continue even under allocation failure, so packet loss is masked rather than flow-controlled.

## `sources/bpf-next/drivers/net/ethernet/apple/mace.h`
- Purpose: packed register layout and bitfield definitions for the Am79C940 MACE controller.
- Important symbols: `struct mace` models the spaced register file via `REG(x)`; bits like `XMTSV`, `UFLO`, `PROM`, `ENXMT`, `ENRCV`, `ADDRCHG`, `PHYADDR`, `LOGADDR`, `AUTO_PAD_XMIT`, `RS_*` define status/control semantics used all through `mace.c` and `macmace.c`.
- Dependencies/integration: shared by both PowerMac `mace.c` and Mac68k `macmace.c`.
- Study notes: the header shows why the drivers must serialize address/filter updates through `IAC`, and why receive paths must parse trailer status bytes.

## `sources/bpf-next/drivers/net/ethernet/apple/macmace.c`
- Purpose: Macintosh 68k onboard MACE driver using PSC DMA instead of DBDMA. It adapts the MACE programming model to fixed MMIO addresses and PSC RX/TX engines.
- Important symbols: `struct mace_data` tracks fixed MACE base, coherent TX/RX rings, PSC DMA slot state, and chip revision; `mace_load_rxdma_base`, `mace_rxdma_reset`, `mace_txdma_reset`, `mace_dma_intr` are PSC-specific; `struct mace_frame` documents the DMA frame layout.
- Dependencies/integration: depends on `mace.h`, Mac68k PSC helpers (`psc_write_*`, `psc_read_*`), fixed hardware constants `MACE_BASE`/`MACE_PROM`, coherent DMA allocation, and Linux platform-driver/netdev APIs.
- Risks: `mace_close()` disables hardware but does not free IRQs or coherent DMA buffers allocated in `mace_open()`, so repeated open/close leaks resources until device removal; `mace_set_multicast()` restores the old `maccc` value at the end, which discards a newly requested PROMISC bit; many PSC control values are magic constants with little local explanation.

## `sources/bpf-next/drivers/net/ethernet/aquantia/Kconfig`
- Purpose: build-time enablement for the Aquantia/Marvell Atlantic driver family.
- Important symbols: `NET_VENDOR_AQUANTIA` is the menu gate; `AQTION` is the actual driver tristate; `depends on PCI` and `depends on MACSEC || MACSEC=n` make MACsec support optional but compatible.
- Integration role: this is the top-level kernel config entry that causes `drivers/net/ethernet/aquantia/` to appear and, if enabled, builds the Atlantic PCI driver.
- Study notes: there is no per-chip granularity here; one `AQTION` switch covers the Atlantic subtree.

## `sources/bpf-next/drivers/net/ethernet/aquantia/Makefile`
- Purpose: wires the Aquantia vendor directory into Kbuild.
- Important symbols: `obj-$(CONFIG_AQTION) += atlantic/`.
- Integration role: when `CONFIG_AQTION=y/m`, the `atlantic` subdirectory is entered and built.
- Study notes: all functional composition is deferred to `atlantic/Makefile`.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/Makefile`
- Purpose: Kbuild recipe for the Atlantic driver object graph.
- Important symbols: `atlantic-objs` lists the core driver, hardware generations (`hw_atl/*`, `hw_atl2/*`), filtering, PHY, drvinfo, ethtool, and MACsec support; conditional additions are `aq_macsec.o` for `CONFIG_MACSEC` and `aq_ptp.o` for `CONFIG_PTP_1588_CLOCK`.
- Integration role: this file defines the driver’s compilation unit boundaries and feature-conditional object composition.
- Study notes: the visible files here are only part of the module; most hardware-specific logic lives in the listed `hw_atl*` objects.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_cfg.h`
- Purpose: central compile-time defaults and tunables for queueing, descriptors, RSS, interrupt moderation, WOL, MTU, and driver metadata.
- Important symbols: descriptor defaults `AQ_CFG_TXDS_DEF`/`AQ_CFG_RXDS_DEF`, frame limits `AQ_CFG_TX_FRAME_MAX`/`AQ_CFG_RX_FRAME_MAX`, RSS table/key sizes, IRQ moderation constants, service/polling timer intervals, and branding strings `AQ_CFG_DRV_*`.
- Dependencies/integration: included through `aq_common.h`, so effectively shared across the driver; ethtool, XDP, queue sizing, and hardware init all rely on these bounds.
- Risks/study notes: `AQ_CFG_RX_FRAME_MAX` is only 2 KiB and is explicitly used by XDP/LRO/MTU checks in `aq_main.c`; `AQ_CFG_FORCE_INTX` and similar knobs are compile-time only.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_common.h`
- Purpose: common IDs, speed bitmasks, and broad hardware-family constants.
- Important symbols: PCI vendor/device IDs for multiple AQC generations, `AQ_HWREV_*`, link/EEE masks like `AQ_NIC_RATE_10G` and `AQ_NIC_RATE_EEE_MSK`, and `HW_ATL_NIC_NAME`.
- Dependencies/integration: foundational include for most Atlantic files; device IDs support PCI matching elsewhere, while speed masks are consumed by ethtool/firmware logic.
- Study notes: the header shows one driver spans multiple Aquantia and later Marvell-branded IDs, including Atlantic and Antigua-era parts.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.c`
- Purpose: exposes temperature information via `hwmon` when the kernel has HWMON support.
- Important symbols: `aq_hwmon_read`, `aq_hwmon_read_string`, `aq_hwmon_is_visible`, `aq_drvinfo_init`; channels are `"PHY Temperature"` and `"MAC Temperature"`.
- Dependencies/integration: depends on `aq_nic_s`, `aq_fw_ops`, and `aq_hw_ops`; prefers firmware callbacks for temperatures, with MAC temperature falling back to a hardware op. `aq_drvinfo_init()` is the visible entry point.
- Risks/study notes: channel visibility is runtime-capability-driven; if neither FW nor HW callback exists, the channel disappears rather than returning a synthetic value.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.h`
- Purpose: minimal declaration header for drvinfo/hwmon setup.
- Important symbols: `int aq_drvinfo_init(struct net_device *ndev);`
- Integration role: lets the main NIC setup code conditionally initialize hwmon exposure without pulling in implementation details.
- Study notes: intentionally tiny; all policy is in `aq_drvinfo.c`.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.c`
- Purpose: full ethtool implementation for Atlantic: regs, stats, driver info, RSS, RX flow steering, coalescing, WOL, EEE, pause params, ring sizing, PTP timestamp info, module EEPROM, private flags, and MACsec/PTP-aware stat reporting.
- Important symbols: `aq_ethtool_ops`; stat-name tables; `aq_ethtool_n_stats()` and `aq_ethtool_get_strings()` dynamically size and label stats based on traffic classes, PTP rings, and MACsec state; setters route into `aq_nic_*`, `aq_hw_ops`, `aq_fw_ops`, `aq_filters_*`, and `aq_macsec_*`.
- Dependencies/integration: this is the user-facing control surface hung off `ndev->ethtool_ops` in `aq_main.c`. It depends heavily on `aq_nic` abstractions plus optional `aq_ptp`, `aq_filters`, and `aq_macsec`.
- Risks: `get_drvinfo()` sets `drvinfo->regdump_len = regs_count` while `get_regs_len()` returns `regs_count * sizeof(u32)`, so byte-count consistency is questionable; `aq_ethtool_set_rss()` copies indirection entries without visible validation against queue count; some restart paths (`set_priv_flags`, `set_ringparam`) close/open or reallocate live resources and rely on downstream error handling.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.h`
- Purpose: ethtool-facing declarations and module EEPROM constants.
- Important symbols: `extern const struct ethtool_ops aq_ethtool_ops;`, `AQ_PRIV_FLAGS_MASK`, SFF-8472 I2C addresses and offsets.
- Dependencies/integration: consumed by `aq_main.c` and `aq_ethtool.c`; the SFF constants are used by the module-info and EEPROM-read helpers.
- Study notes: private flags are constrained to loopback bits only via `AQ_PRIV_FLAGS_MASK`.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_filters.c`
- Purpose: software management plus hardware programming of ethtool RX classification rules for VLAN, EtherType, and L3/L4 flows.
- Important symbols: validation helpers `aq_rule_is_approve`, `aq_check_filter`, `aq_check_rule`; hardware programming paths `aq_add_del_fether`, `aq_add_del_fvlan`, `aq_add_del_fl3l4`; list-management routines `aq_add_rxnfc_rule`, `aq_del_rxnfc_rule`, `aq_get_rxnfc_*`; VLAN rebuild logic `aq_fvlan_rebuild()` and `aq_filters_vlans_update()`.
- Dependencies/integration: called from ethtool handlers in `aq_ethtool.c` and VLAN feature paths in `aq_main.c`; uses `aq_hw_ops` callbacks from `aq_hw.h` plus per-NIC state in `aq_nic_s`.
- Risks: replacement is not transactional, because `aq_update_table_filters()` may delete an existing rule before the new hardware programming succeeds; IPv4 and IPv6 L3/L4 rules are globally mutually exclusive in the shared table; VLAN offload rebuild can intentionally fall back to forced promiscuous behavior when active VLAN count exceeds hardware filter capacity.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_filters.h`
- Purpose: public interface for Atlantic RX filtering management.
- Important symbols: `enum aq_rx_filter_type`, `struct aq_rx_filter`, and helpers for add/delete/query/reapply/clear plus VLAN updates.
- Integration role: bridges ethtool and netdev VLAN code to the filtering implementation.
- Study notes: the exported surface separates logical rule bookkeeping from hardware callback details.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw.h`
- Purpose: core hardware abstraction layer for Atlantic NICs, defining capabilities, runtime state, statistics, filter slot layout, and the HW/FW operation tables.
- Important symbols: `struct aq_hw_caps_s`, `struct aq_hw_s`, `struct aq_hw_ops`, `struct aq_fw_ops`; filter location partitions `AQ_RX_FIRST_LOC_*`; flag bits like `AQ_HW_FLAG_ERR_UNPLUG`, media types, loopback flags, and chip-feature macros.
- Dependencies/integration: nearly every Atlantic subsystem depends on this API boundary. `aq_main.c`, `aq_ethtool.c`, `aq_filters.c`, `aq_macsec.c`, and `aq_hw_utils.c` all consume these contracts.
- Risks/study notes: most callbacks are optional and guarded ad hoc by callers, so capability mismatches are a recurring concern; the fixed RXNFC location partitioning is a visible ABI between software rule management and hardware programming.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.c`
- Purpose: low-level register and helper routines shared by hardware-specific code.
- Important symbols: `aq_hw_read_reg()`, `aq_hw_write_reg()`, `aq_hw_read_reg64()`, bitfield helpers, `aq_hw_invalidate_descriptor_cache()`, `aq_hw_err_from_flags()`, `aq_hw_num_tcs()`, `aq_hw_q_per_tc()`.
- Dependencies/integration: depends on `aq_hw.h`, uses MMIO accessors and the alive-check register from `aq_hw_caps_s`, and calls Atlantic LLH helpers for descriptor-cache invalidation.
- Risks/study notes: unplug detection is inferred from repeated `U32_MAX`/`U64_MAX` reads and a second alive-check register; the cache invalidation path polls in atomic context, so it is sensitive to hardware responsiveness.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.h`
- Purpose: declarations and tiny utility macros for the shared HW helper layer.
- Important symbols: prototypes for register helpers; `AQ_HW_SLEEP(_US_)`; `aq_pr_err`/`aq_pr_trace`.
- Dependencies/integration: included by common/hardware code across the Atlantic subtree.
- Risks/study notes: `AQ_HW_SLEEP(_US_)` expands to `mdelay(_US_)`, so the macro name suggests microseconds while the implementation delays in milliseconds.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_macsec.c`
- Purpose: MACsec offload state machine for Atlantic NICs, covering SecY/RXSC/TXSC/TXSA/RXSA creation, hardware programming, stats, PN synchronization, enablement, and periodic expiration handling.
- Important symbols: `aq_macsec_ops`; SW/HW mapping helpers (`aq_get_txsc_idx_from_secy`, `aq_to_hw_sc_idx`, `aq_rotate_keys`); configuration application paths (`aq_set_txsc`, `aq_set_rxsc`, `aq_update_txsa`, `aq_update_rxsa`, `aq_apply_macsec_cfg`); locked wrappers generated by `AQ_LOCKED_MDO_DEF`.
- Dependencies/integration: depends on Linux `macsec` core types/ops, firmware request support, hardware MACsec accessors from `macsec_api.h`, and `aq_nic_s`/`aq_hw_s`. Stats are surfaced via `aq_ethtool.c`.
- Risks: several add/update paths set SW busy bits or cache keys before HW programming completes, so failures can leave SW/HW state divergent; `aq_apply_secy_cfg()` ignores the return value of `apply_txsc_cfg()`; `aq_macsec_enable()` programs bypass records without checking the return of each `aq_mss_set_*` call; correctness is highly sensitive to endianness and key-rotation rules.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_macsec.h`
- Purpose: MACsec configuration/state/statistics types and public entry points.
- Important symbols: `AQ_MACSEC_MAX_SC`, `AQ_MACSEC_MAX_SA`, `enum aq_macsec_sc_sa`, stats structs, `struct aq_macsec_txsc`, `struct aq_macsec_rxsc`, `struct aq_macsec_cfg`, and init/enable/stats APIs.
- Dependencies/integration: only active when `CONFIG_MACSEC` is enabled; consumed by `aq_ethtool.c` and the broader NIC code.
- Study notes: the header makes clear that SW state caches per-SA keys and per-SC busy bitmaps, which explains the replay/reapply logic in `aq_macsec.c`.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_main.c`
- Purpose: top-level Atlantic netdev glue: alloc/open/close, TX dispatch, MTU/feature changes, multicast, VLAN callbacks, MQPRIO offload setup, XDP attach/detach, timestamp config, module init/exit, and driver workqueue creation.
- Important symbols: `aq_ndev_alloc`, `aq_ndev_open`, `aq_ndev_close`, `aq_ndev_start_xmit`, `aq_ndev_set_features`, `aq_ndo_setup_tc`, `aq_xdp_setup`, `aq_ndev_ops`, `aq_ndev_wq`, and exported static key `aq_xdp_locking_key`.
- Dependencies/integration: sits above `aq_nic`, `aq_pci_func`, `aq_ethtool`, `aq_filters`, `aq_ptp`, and `aq_hw_utils`. This file binds the visible Atlantic subsystems into a netdevice.
- Risks: feature-triggered restart paths call `aq_ndev_close()`/`aq_ndev_open()` and ignore the reopen result; `aq_ndev_change_mtu()` logs the current MTU instead of the requested one on one error path; PTP TX routing depends on header inspection in the fast path and is firmware/hardware limitation driven.

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_main.h`
- Purpose: small public header for the main netdev layer.
- Important symbols: `DECLARE_STATIC_KEY_FALSE(aq_xdp_locking_key)`, `aq_ndev_schedule_work`, `aq_ndev_alloc`, `aq_ndev_open`, `aq_ndev_close`.
- Integration role: exposes the top-level netdev entry points to the PCI and NIC layers.
- Study notes: intentionally thin; most policy lives in `aq_main.c` and the lower `aq_nic` layer.
