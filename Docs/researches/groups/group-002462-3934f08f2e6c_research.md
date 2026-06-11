## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hnae.c`
- Purpose: core HNAE framework implementation. It registers the `hnae` device class, manages AE device discovery by firmware node, allocates ring descriptors/buffers, and owns handle/queue lifetime.
- Important symbols/config: `hnae_bops` is the default buffer-op vtable; `hnae_get_handle()` / `hnae_put_handle()` are the main framework entry points; `hnae_ae_register()` validates mandatory AE ops (`get_handle`, `toggle_ring_irq`, `get_status`, `adjust_link`) before exposing an AE device.
- Dependencies/integration: depends on `hnae.h` types plus Linux class/device/DMA APIs; integrates AE-specific logic through `struct hnae_ae_ops` callbacks and optional custom `struct hnae_buf_ops`.
- Risks/study notes: queue/ring init has careful rollback, but `hnae_get_handle()` returns `ERR_PTR(-ENOMEM)` on any queue-init failure, losing the original error. RX-only buffer freeing in `hnae_fini_ring()` means TX buffer lifetime is expected to be handled elsewhere. `find_ae()` matches OF or ACPI fwnodes only.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hnae.h`
- Purpose: framework ABI/header for descriptors, rings, queues, handles, AE ops, and inline buffer helpers.
- Important symbols/config: `struct hnae_desc` is the packed HW descriptor format; `struct hnae_ae_ops` is the large driver-facing vtable; `RINGF_DIR`, `ring_dist()`, `ring_space()`, and `hnae_*buffer*()` helpers define ring semantics and buffer attach/detach flow.
- Dependencies/integration: pulled in by both the generic framework and DSAF-specific implementation; ties queue/ring code to Linux DMA, PHY, ethtool, and netdev types.
- Risks/study notes: many constants/macros are hardware-layout critical. `assert()` disappears outside `DEBUG`, so runtime validation is limited. `qs[]` is a flexible array owned by AE implementations, and ring logic assumes one permanently unused slot to distinguish full vs empty.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_ae_adapt.c`
- Purpose: adapts DSAF/PPE/RCB/MAC blocks to the generic HNAE interface by filling `struct hnae_ae_ops`.
- Important symbols/config: `hns_ae_get_handle()` allocates `struct hnae_vf_cb` with embedded `hnae_handle`; `hns_dsaf_ops` is the concrete AE ops table; `hns_dsaf_ae_init()` switches IRQ control callbacks based on `dsaf_ver`.
- Dependencies/integration: sits directly between `hnae.c` and lower DSAF subsystems, calling into `hns_dsaf_*`, `hns_mac_*`, `hns_ppe_*`, and `hns_rcb_*`.
- Risks/study notes: VF/ring-pair allocation walks `used_by_vf` linearly with no visible locking here. Behavior is heavily split by `AE_VERSION_1` vs `AE_VERSION_2` and by `HNAE_PORT_SERVICE` vs debug port. Link adjustment on v2 drains traffic before reprogramming MAC state.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.c`
- Purpose: GMAC backend implementing the `struct mac_driver` callbacks for 1G-class ports via direct register programming.
- Important symbols/config: `g_gmac_stats_string[]` defines the ethtool stats ABI/order; `hns_gmac_init()`, `hns_gmac_enable()/disable()`, and `hns_gmac_adjust_link()` program core MAC state; `hns_gmac_get_regs()` exports a fixed 96-register dump.
- Dependencies/integration: uses `dsaf_read_dev()` / `dsaf_set_dev_*()` register helpers and plugs into the generic MAC layer through `hns_gmac_config()`.
- Risks/study notes: speed programming uses hard-coded register values (`0x6`, `0x7`, `0x8`). Promiscuous handling is limited to debug-port behavior. Stats and register dump counts must stay aligned with `hns_dsaf_gmac.h` and consumer code.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.h`
- Purpose: small GMAC-specific definition header.
- Important symbols/config: `enum hns_port_mode` is the hardware mode encoding used by info/readback and link programming; `enum hns_gmac_duplex_mdoe` models duplex state; `ETH_GMAC_DUMP_NUM` fixes the register-dump size at 96.
- Dependencies/integration: consumed by `hns_dsaf_gmac.c` and the generic MAC layer for port-mode interpretation.
- Risks/study notes: the enum values are part of the hardware programming contract. `ETH_GMAC_DUMP_NUM` must match the exact output shape of `hns_gmac_get_regs()`.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.c`
- Purpose: generic MAC control layer above GMAC/XGMAC backends. It parses firmware config, attaches PHYs, manages MAC addresses/multicast, and exposes unified helpers to AE/DSAF code.
- Important symbols/config: `hns_mac_get_info()` loads OF/ACPI properties like `phy-handle`, `serdes-syscon`, `media-type`, and `mc-mac-mask`; `hns_mac_init_ex()` selects `hns_gmac_config()` vs `hns_xgmac_config()`; `hns_mac_change_vf_addr()` / `hns_mac_set_multi()` bridge MAC operations into DSAF TCAM programming.
- Dependencies/integration: depends on DSAF misc ops, DSAF TCAM helpers, PHY/MDIO APIs, and backend `mac_driver` implementations.
- Risks/study notes: firmware parsing has multiple compatibility paths, including legacy DT without per-port subnodes and ACPI-specific PHY registration. Broadcast/multicast handling is split between MAC registers and DSAF tables. Start/stop has virtualization-aware reference counting via `virt_dev_num`.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.h`
- Purpose: shared MAC-layer contract and state definitions.
- Important symbols/config: `enum mac_mode` encodes interface+speed; `struct mac_driver` is the backend callback table; `struct hns_mac_cb` is the main per-port state object; `struct mac_hw_stats` layout is used by offset-based stats export.
- Dependencies/integration: included by DSAF core, misc, and MAC backend code; exposes the interface between generic MAC logic and specific GMAC/XGMAC drivers.
- Risks/study notes: offset-based stats (`MAC_STATS_FIELD_OFF`) make field order ABI-sensitive for ethtool stats. `addr_entry_idx[]` tracks per-VF MAC programming state. Callback naming is a bit uneven (`set_pause_enable` vs `get_pause_enable`), so call sites need careful reading.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.c`
- Purpose: main DSAF platform driver. It parses device config, initializes hardware blocks, manages soft TCAM mirrors, exposes MAC table operations, and wires together DSAF, MAC, PPE, and AE initialization.
- Important symbols/config: `hns_dsaf_get_cfg()` reads `mode`, `desc-num`, `buf-size`, reset offsets, and memory resources; `hns_dsaf_init_hw()` sequences reset, common config, inode/SBM/TBL/VOQ init; `hns_dsaf_set_mac_uc_entry()`, `hns_dsaf_add_mac_mc_port()`, and related delete helpers implement the software-managed TCAM API.
- Dependencies/integration: central integration point for `hns_dsaf_misc`, `hns_dsaf_mac`, `hns_dsaf_ppe`, `hns_dsaf_rcb`, and the AE adapter.
- Risks/study notes: this file contains most hardware policy and many magic thresholds/register layouts. Soft TCAM state in `soft_mac_tbl` must remain synchronized with hardware updates under `tcam_lock`. Promiscuous mode on v2 uses reserved fuzzy TCAM entries near the end of the table.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.h`
- Purpose: primary DSAF data model and public helper header.
- Important symbols/config: defines `struct dsaf_device`, `struct hnae_vf_cb`, TCAM key/data structs, DSAF mode enums, stats structs, and inline helpers like `hns_dsaf_tbl_tcam_addr_cfg()` and `hns_ae_get_vf_cb()`.
- Dependencies/integration: bridges the HNAE framework with DSAF-specific MAC/PPE/TCAM logic; many other files depend on these types.
- Risks/study notes: constants here are hardware-contract material, especially mode enums, mask sizes, and TCAM key bitfields. `struct hnae_vf_cb` requires `ae_handle` to stay last for `container_of()` assumptions. Good file to study first for ownership boundaries and terminology.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.c`
- Purpose: board/platform helper layer for resets, LEDs, PHY-interface detection, SFP presence, and serdes loopback, with separate OF and ACPI implementations.
- Important symbols/config: `hns_misc_op_get()` builds the `struct dsaf_misc_op` vtable; ACPI DSM operations are keyed by `hns_dsaf_acpi_dsm_guid`; reset helpers (`hns_dsaf_rst*`, `hns_dsaf_ge_srst*`, `hns_ppe_srst*`) abstract subcontroller bit layouts.
- Dependencies/integration: consumed by DSAF core and MAC code through `dsaf_dev->misc_op`; uses regmap/syscon for OF and DSM calls for ACPI.
- Risks/study notes: behavior varies substantially by firmware interface, chip version, and debug mode. Missing DSM objects often degrade to warnings rather than hard failure. Serdes loopback programming is very hardware-specific, including lane mapping and v2 access-selection behavior.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.h`
- Purpose: small public header for misc/platform support.
- Important symbols/config: LED/CPLD offsets and bit definitions (`DSAF_LED_*`, `MAC_SFP_PORT_OFFSET`), plus prototypes for `hns_misc_op_get()` and `hns_dsaf_find_platform_device()`.
- Dependencies/integration: included where platform-specific helpers are needed, especially DSAF core and MAC code.
- Risks/study notes: despite its size, these constants are part of the board-control ABI with `hns_dsaf_misc.c`; mismatches would break LED or SFP handling.
