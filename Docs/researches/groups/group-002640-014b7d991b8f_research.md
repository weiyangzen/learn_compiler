## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/farch_regs.h`
Purpose: master Falcon/Siena hardware register map and on-wire/on-host layout description. It defines MMIO/SRAM table offsets, bitfield positions/widths, enum values, event formats, descriptor formats, and a small set of pseudo-register helpers.

Important symbols/configuration: the naming convention is the main API surface: `FR_*` register addresses, `FRF_*` register fields, `FFE_*` enum values, `FSF_*` structure/event fields, `FSE_*` event enums. Revision scoping is encoded in names (`A/B/C` min rev, optional max rev), and later pseudo-defines normalize split fields such as combined frame-size fields, queue doorbell dword offsets, SRAM bank-size aliases, and MAC-address split helpers.

Dependencies/integration role: this header is the contract consumed by low-level I/O helpers, queue setup, interrupt/event decoding, filter programming, MAC/PHY control, and register-dump logic. `nic.c` directly uses many `FR_*` constants to build dump tables; `io.h` helpers rely on register width assumptions documented here; filter/queue code will use the event/descriptor field macros.

Risks: the file is extremely manual and revision-dense, so aliasing the same offset for different chips/features is easy to misuse. Comments identify write-only, read-clear, indirect, and partially readable registers, but those semantics are not enforced by types. Any incorrect `LBN/WIDTH` pair silently corrupts bit packing, especially for mixed-width 128-bit CSRs and descriptor/event formats.

Study notes: treat this as the Falcon ABI reference. Start with queue/event registers (`EVQ_*`, `{RX,TX}_DESC_*`, pointer tables), then filter tables, then MAC/PHY/MDIO blocks. The pseudo-register section is especially important because it captures driver-specific access patterns that are not obvious from raw register definitions.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/filter.h`
Purpose: compact hardware-filter specification API shared across Falcon-family filter implementations.

Important symbols/configuration: `enum ef4_filter_match_flags` encodes supported match dimensions; `enum ef4_filter_priority` defines software replacement policy; `enum ef4_filter_flags` separates RX/TX plus RSS/scatter/override behavior. `struct ef4_filter_spec` is the core 64-byte description, with a packed bitfield header and aligned VLAN fields so match values can be hashed efficiently. Sentinel constants include `EF4_FILTER_RSS_CONTEXT_DEFAULT`, `EF4_FILTER_RX_DMAQ_ID_DROP`, and `EF4_FILTER_VID_UNSPEC`.

Dependencies/integration role: included from `net_driver.h`, so it becomes part of the generic NIC type/filter operation interface. The inline builders (`ef4_filter_init_rx/tx`, `ef4_filter_set_ipv4_local/full`, `ef4_filter_set_eth_local`, `ef4_filter_set_uc_def`, `ef4_filter_set_mc_def`) are the canonical way for higher layers to construct filter requests before passing them to NIC-specific `filter_insert` logic.

Risks: supported match combinations differ by NIC generation, but this header only describes the superset; invalid combinations are left for implementation-time rejection. The header also relies on broader include context for helpers like `memset`, `ether_addr_copy`, and `-EINVAL`, so it is not strongly self-contained.

Study notes: the bitfield packing and fixed 64-byte size matter because filter tables and software bookkeeping likely depend on hashable/stable layout. Default unicast/multicast filters are represented via `EF4_FILTER_MATCH_LOC_MAC_IG`, not normal MAC matching.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/io.h`
Purpose: low-level MMIO/SRAM access helpers for Falcon/EF10, with hardware-specific locking rules baked into the API.

Important symbols/configuration: `_ef4_writeq/_ef4_readq`, `_ef4_writed/_ef4_readd` are raw primitives; `ef4_writeo/ef4_reado` handle 128-bit CSRs under `efx->biu_lock`; `ef4_sram_writeq/ef4_sram_readq` serialize 64-bit SRAM access; `ef4_writed` is the unlocked 32-bit/special-doorbell path. Page-mapped helpers use `EF4_VI_PAGE_SIZE` and `EF4_PAGED_REG`. `BUILD_BUG_ON_ZERO` in `ef4_writeo_page`, `ef4_writed_page`, and `ef4_writed_page_locked` constrains callers to known-safe register offsets.

Dependencies/integration role: depends on `struct ef4_nic`, typed word wrappers (`ef4_oword_t`, `ef4_qword_t`, `ef4_dword_t`), and logging macros supplied elsewhere. It is the central enforcement point for BIU collector hazards described in the file header and is therefore foundational for queue doorbells, register dumps, SRAM tables, and control-plane CSR access.

Risks: correctness depends on using the right helper for the right register width and access semantics. Using unlocked 32-bit writes on ordinary 128-bit CSRs could lose writes; conversely, unnecessary locking on fast paths would hurt performance. The special treatment for RX/TX descriptor update and TIMER_COMMAND reflects hardware errata that are easy to regress if call sites bypass these wrappers.

Study notes: the introductory comment is the key design document. The split between “normal 128-bit CSR,” “64-bit SRAM,” and “special last-dword doorbell” explains many later register definitions and pseudo-register macros in `farch_regs.h`.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/mdio_10g.c`
Purpose: shared clause 45 MDIO utility implementation for 10G PHY management, reset sequencing, autonegotiation, and generic liveness/link helpers.

Important symbols/configuration: `ef4_mdio_id_oui()` reconstructs the OUI from clause 45 ID layout; `ef4_mdio_reset_mmd()` and `ef4_mdio_wait_reset_mmds()` provide sleep-based reset polling; `ef4_mdio_check_mmds()` validates expected device presence via `MDIO_DEVS1/2` plus per-MMD responsiveness; `ef4_mdio_links_ok()` masks link expectations based on loopback and PHY mode; `ef4_mdio_set_link_ksettings()` only permits certain TP/autoneg changes; `ef4_mdio_an_reconfigure()` writes AN advertise/base-page and restarts AN.

Dependencies/integration role: uses `struct ef4_nic`, `efx->mdio`, `efx->phy_op`, loopback macros, flow-control helpers, and ethtool conversion helpers. It is the generic PHY control layer that device-specific PHY drivers such as `qt202x_phy.c` call for reset, liveness, loopback, and advertised-link management.

Risks: many helpers assume working MDIO read/write callbacks and valid `mmd_mask` contents. Error handling mixes negative MDIO read failures with register-value checks; callers must respect sleep context because reset helpers use `msleep()`. `ef4_mdio_set_link_ksettings()` is intentionally narrow and rejects non-TP or non-autoneg cases, which could surprise callers expecting fuller ethtool support.

Study notes: pay attention to how loopback mode prunes `mmd_mask` in `ef4_mdio_links_ok()`; that is a key policy bridge between MAC/PHY test modes and ordinary link-state interpretation.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/mdio_10g.h`
Purpose: public header for the shared clause 45 MDIO helper layer.

Important symbols/configuration: lightweight inline wrappers `ef4_mdio_read()`, `ef4_mdio_write()`, and `ef4_mdio_read_id()` abstract the `mdio_if_info` callbacks. `ef4_mdio_phyxgxs_lane_sync()` reads PHYXS lane alignment twice before checking `MDIO_PHYXS_LNSTAT_ALIGN`. The rest of the file exposes the generic helper APIs implemented in `mdio_10g.c`, plus inline `ef4_mdio_set_flag()` over `mdio_set_flag()`.

Dependencies/integration role: includes `<linux/mdio.h>` and `efx.h`, so it sits at the boundary between Linux MDIO helpers and the driver’s `ef4_nic` abstraction. PHY-specific drivers include this file to avoid open-coding clause 45 access, reset, and AN handling.

Risks: the inline wrappers assume `efx->mdio` has been initialized correctly by PHY probe/setup. `ef4_mdio_phyxgxs_lane_sync()` intentionally discards the first read, so callers should understand it is compensating for latch/update behavior rather than doing redundant work.

Study notes: this header is thin by design; most of its value is in codifying the expected shape of `efx->mdio` and the shared helper vocabulary used by PHY drivers.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/mtd.c`
Purpose: generic MTD partition registration/removal glue for Falcon-family NIC flash/EEPROM access.

Important symbols/configuration: `ef4_mtd_add()` populates `mtd_info` fields from NIC-type callbacks, registers each partition, and chains them on `efx->mtd_list`; `ef4_mtd_remove()` unregisters all partitions in list order and frees the original partition array; `ef4_mtd_sync()` logs sync failures; `ef4_mtd_erase()` delegates erase to `efx->type->mtd_erase()`.

Dependencies/integration role: depends on `struct ef4_nic`, `struct ef4_mtd_partition`, the `ef4_nic_type` MTD callback set, and Linux MTD core registration APIs. It provides the architecture-neutral control plane so board/NIC-specific code only needs to supply per-partition behavior and naming.

Risks: removal spins indefinitely on `-EBUSY` with one-second sleeps, which is robust but can stall teardown. `ef4_mtd_remove()` assumes the partition storage was heap-allocated as one block whose first element is the first list entry. Failure rollback in `ef4_mtd_add()` also depends on list ordering remaining intact.

Study notes: this file is intentionally small; the real device behavior lives behind `efx->type->mtd_*`. The important pattern is that MTD exposure is modeled as a NIC-type capability, not as standalone SPI/NVRAM code.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/net_driver.h`
Purpose: central driver-wide type and interface header for the Falcon-era `ef4` stack.

Important symbols/configuration: defines queue/channel/NIC limits, MTU and RX alignment constants, DMA buffer abstractions, TX/RX queue data structures, channel structures, PHY operations, filter interfaces, flow-control flags, and the very large `struct ef4_nic_type` vtable. It also provides many inline helpers/macros for queue/channel iteration, buffer lookup, feature calculation, and frame-length computation.

Dependencies/integration role: this is the architectural hub. It includes `enum.h`, `bitfield.h`, and `filter.h`, plus numerous kernel networking headers. Every subsystem in the subset depends on `struct ef4_nic`, `struct ef4_channel`, queue structs, or the `ef4_nic_type`/`ef4_phy_operations` callback contracts defined here.

Risks: this header is dense and highly coupled. Many fields are protected by different locks (`rtnl`, `mac_lock`, `biu_lock`, queue-local cacheline discipline), so misuse can create subtle races. The callback tables are broad, making partial NIC implementations easy to get wrong if any required method or invariant is omitted.

Study notes: treat `struct ef4_nic` plus `struct ef4_nic_type` as the core object model. The comments are unusually valuable: they describe ownership, fast-path cacheline partitioning, queue semantics, and lock expectations that are not enforced by types.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/nic.c`
Purpose: generic NIC-support implementation for buffer allocation, interrupt hookup/teardown, register dump enumeration, and hardware-stat decoding.

Important symbols/configuration: `ef4_nic_alloc_buffer()`/`ef4_nic_free_buffer()` manage coherent DMA buffers; `ef4_nic_event_present()`, `ef4_nic_event_test_start()`, and `ef4_nic_irq_test_start()` support self-tests; `ef4_nic_init_interrupt()` and `ef4_nic_fini_interrupt()` abstract legacy/MSI/MSI-X setup, including optional RFS CPU rmap allocation; `ef4_nic_regs` and `ef4_nic_reg_tables` define revision-filtered register-dump coverage; `ef4_nic_get_regs_len()` and `ef4_nic_get_regs()` serialize hardware state; `ef4_nic_describe_stats()` and `ef4_nic_update_stats()` convert typed DMA stats layouts into ethtool-facing arrays.

Dependencies/integration role: it binds together `farch_regs.h`, `io.h`, and the generic object model from `net_driver.h`/`nic.h`. The register-dump logic is the clearest consumer of the huge register header, and the interrupt code relies on `efx->type` handlers to complete the NIC-specific half of the contract.

Risks: register-dump coverage is manually curated; omissions or wrong revision bounds will silently produce incomplete dumps. Table dumping depends on step-size conventions (`4/8/16/32`) and assumes only known access types. Interrupt init failure unwinding is careful but nontrivial, especially when RFS mappings are present.

Study notes: the `ef4_nic_reg` and `ef4_nic_reg_table` arrays are a good map of which hardware blocks this driver actively considers stable/readable. They also reveal which registers are avoided because they are write-only, read-clear, indirect, or too large.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/nic.h`
Purpose: Falcon-family NIC support header layered on top of the generic driver model, adding Falcon-specific revision IDs, board/SPI/NIC-private data, queue/event helpers, and public prototypes.

Important symbols/configuration: `ef4_event_present()` uses a two-dword all-ones test to avoid DMA reordering issues; `ef4_nic_may_push_tx_desc()` implements the queue-empty heuristic behind TX push optimization; `PHY_TYPE_*`, `FALCON_XMAC_LOOPBACKS`, `EF4_PAGE_SIZE`, `EF4_BUF_SIZE`, and `FALCON_STAT_*` enumerate Falcon-specific capabilities/state. `struct falcon_board_type`, `struct falcon_board`, `struct falcon_spi_device`, and `struct falcon_nic_data` capture board/peripheral/private state.

Dependencies/integration role: includes `net_driver.h` and declares the Falcon-specific implementations that populate `ef4_nic_type` callbacks: TX/RX/event paths, filter ops, interrupts, stats, resets, and buffer helpers. This is the Falcon-specific facade used by other source files in the subset.

Risks: several helpers rely on subtle invariants, especially queue empty detection and TX push safety. The private-data model (`efx->nic_data` cast to `falcon_nic_data`) is unchecked and easy to misuse if revision/type setup is wrong. Many declarations imply behavior controlled elsewhere, so the header alone is not enough to validate correctness.

Study notes: start with the inline event/TX/RX helpers and `falcon_nic_data`; they explain how the generic `ef4_nic` object is specialized for Falcon hardware and boards.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/phy.h`
Purpose: narrow public header for board-supported PHY implementations and a few PHY-specific LED/GPIO control helpers.

Important symbols/configuration: exports `falcon_sfx7101_phy_ops`, `falcon_qt202x_phy_ops`, and `falcon_txc_phy_ops`. It also defines Quake LED mode constants (`QUAKE_LED_*`) and TXC GPIO direction constants, plus function declarations for `tenxpress_set_id_led()`, `falcon_qt202x_set_led()`, and TXC GPIO setters.

Dependencies/integration role: this is the PHY implementation registry visible to Falcon board/NIC code. Board-specific init paths can choose one of these `ef4_phy_operations` tables and use the helper entry points for LED or GPIO manipulation.

Risks: the header is declarative only; LED/GPIO constants are magic-numbered hardware encodings, so using the wrong family helper with the wrong PHY would misprogram registers.

Study notes: this file is mostly an index into the PHY backends. The interesting implementation detail lives in `qt202x_phy.c`.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/qt202x_phy.c`
Purpose: AMCC/Quake QT2022/QT2025 PHY backend implementing probe/init/reconfigure/poll/module-EEPROM access and a QT2025C-specific firmware/mode-management path.

Important symbols/configuration: `QT202X_REQUIRED_DEVS` and `QT202X_LOOPBACKS` define the supported MDIO devices and loopbacks. `struct qt202x_phy_data` tracks prior PHY mode, QT2025C bug state, timer, and decoded firmware version. QT2025C support adds heartbeat/status polling (`qt2025c_wait_heartbeat()`, `qt2025c_wait_fw_status_good()`, `qt2025c_wait_reset()`), firmware restart, firmware ID decode, bug 17190 workaround, and dynamic mode switching via `qt2025c_select_phy_mode()`. Generic flows are `qt202x_reset_phy()`, `qt202x_phy_probe()`, `qt202x_phy_init()`, `qt202x_phy_poll()`, and `qt202x_phy_reconfigure()`.

Dependencies/integration role: consumes the shared MDIO helper layer, Falcon board info (`falcon_board()`), PHY mode/loopback policy from `ef4_nic`, and exposes `falcon_qt202x_phy_ops` to the generic NIC/board code. It is a concrete implementation of the `ef4_phy_operations` contract from `net_driver.h`.

Risks: this backend contains heavy hardware/firmware sequencing with many magic register writes and board-revision branches. The QT2025C mode switch intentionally reproduces boot EEPROM behavior; any missing write or delay can strand the PHY. The bug-17190 workaround actively toggles PMA/PMD loopback after persistent bad state, so it is a recovery hack rather than a pure status check.

Study notes: separate QT2025C-specific behavior from the older QT2022 path first. The file is valuable because it shows how the driver layers generic MDIO primitives, board wiring differences, firmware-health polling, and loopback/low-power policy into one PHY backend.
