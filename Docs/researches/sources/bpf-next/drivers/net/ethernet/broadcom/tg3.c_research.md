# Research: sources/bpf-next/drivers/net/ethernet/broadcom/tg3.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/broadcom/tg3.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/broadcom/tg3.c/chunk-95a449f2e847-00001-of-00002_research.md` |
| 2 | 262144-483310 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/broadcom/tg3.c/chunk-95a449f2e847-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-95a449f2e847-00001-of-00002`

## `sources/bpf-next/drivers/net/ethernet/broadcom/tg3.c`

This chunk is the first half of the Broadcom Tigon3 `tg3` Ethernet driver. It covers module identity, PCI device matching, low-level register access, APE/ASF firmware coordination, MDIO/PHY handling, NVRAM access, firmware loading, interrupt/NAPI paths, TX/RX descriptor processing, PTP timestamping, power management, reset sequencing, and the beginning of hardware reinitialization.

Important symbols and configuration:
- Module metadata: `DRV_MODULE_NAME`, `TG3_MAJ_NUM`, `TG3_MIN_NUM`, `MODULE_FIRMWARE(...)`, `tg3_debug`.
- Device binding: `tg3_pci_tbl[]` maps many Broadcom/Altima/SysKonnect/Apple PCI IDs, with `driver_data` flags for 10/100-only variants.
- Ring sizing: `TG3_TX_RING_SIZE`, `TG3_RX_STD_RING_SIZE(tp)`, `TG3_RX_JMB_RING_SIZE(tp)`, `TG3_DEF_*_PENDING`, `TG3_RX_*_MAP_SZ`.
- Feature flags are accessed through typed wrappers: `_tg3_flag`, `_tg3_flag_set`, `_tg3_flag_clear`, and macros `tg3_flag*`.
- Firmware names: `tigon/tg3.bin`, `tg357766.bin`, `tg3_tso.bin`, `tg3_tso5.bin`.
- EtHTool metadata: `ethtool_stats_keys[]`, `ethtool_test_keys[]`.
- Reset kinds: `RESET_KIND_SHUTDOWN`, `RESET_KIND_INIT`, `RESET_KIND_SUSPEND`.

Core dependencies are Linux kernel networking, PCI, DMA mapping, firmware loading, PHY/MDIO, ethtool, NAPI, PTP clock, VLAN, checksum/GSO, hwmon-gated APE scratchpad support, and Broadcom PHY constants. The file includes local hardware definitions from `tg3.h`, which supplies register offsets, bit masks, structs such as `struct tg3`, descriptor layouts, firmware headers, and chip-revision helpers used throughout this chunk.

Register access is heavily abstracted because different chips require direct MMIO, indirect PCI config access, mailbox flushing, posted-write flushing, or 5906 mailbox offsets. Key helpers include `tg3_write32/read32`, `tg3_write_indirect_reg32`, `tg3_write_indirect_mbox`, `_tw32_flush`, `tw32_mailbox_flush`, `tg3_write_mem`, and `tg3_read_mem`. Many paths explicitly serialize indirect access with `tp->indirect_lock`, use readbacks to flush posted writes, and special-case hardware bugs such as `PCIX_TARGET_HWBUG`, `ICH_WORKAROUND`, `MBOX_WRITE_REORDER`, and `TXD_MBOX_HWBUG`.

Firmware and management integration is a major role. APE locking/event helpers (`tg3_ape_lock`, `tg3_ape_unlock`, `tg3_ape_send_event`, `tg3_ape_driver_state_change`) coordinate with the on-board management processor. ASF/firmware mailbox helpers (`tg3_generate_fw_event`, `tg3_wait_for_event_ack`, `tg3_ump_link_report`, `tg3_stop_fw`, `tg3_write_sig_*`) maintain driver state across reset, shutdown, suspend, and link updates. Firmware loading paths support legacy RX/TX CPU firmware, TSO firmware, and fragmented 57766 firmware via `tg3_load_firmware_cpu`.

PHY handling spans direct MDIO operations, phylib integration, copper PHY setup, fiber/SerDes setup, EEE configuration, loopback, APD, automdix, wirespeed, OTP tuning, and numerous chip-specific workarounds. Key entry points are `tg3_mdio_init/fini`, `tg3_phy_init/start/stop/fini`, `tg3_phy_reset`, `tg3_setup_phy`, `tg3_setup_copper_phy`, `tg3_setup_fiber_phy`, and `tg3_setup_fiber_mii_phy`. The code distinguishes copper, MII SerDes, PHY SerDes, FET, 10/100-only, jumbo-capable, and 5717+/57765-class behavior.

The data path is descriptor-ring based. TX completion is handled by `tg3_tx`, TX submission by `__tg3_start_xmit` and `tg3_start_xmit`, with descriptor construction in `tg3_tx_set_bd`/`tg3_tx_frag_set`. RX buffer provisioning and recycling are handled by `tg3_alloc_rx_data`, `tg3_recycle_rx`, `tg3_rx_prodring_alloc/free/init/fini`, and packet processing by `tg3_rx`. NAPI poll functions (`tg3_poll`, `tg3_poll_msix`, `tg3_poll_work`) combine TX reclaim, RX receive, link polling, RSS refill transfer, and reset scheduling. Interrupt handlers cover INTx, tagged INTx, MSI, one-shot MSI, test ISR, and optional netpoll.

The reset and power-management logic is broad and hardware-specific. `tg3_power_up`, `tg3_power_down_prepare`, `tg3_power_down`, `tg3_chip_reset`, `tg3_halt`, `tg3_abort_hw`, and `tg3_reset_hw` coordinate PCI power states, GPIO Vaux/Vmain switching, WoL, clock overrides, PHY low-power mode, NVRAM/APE locks, firmware handshakes, interrupt quiescing, and reinitialization of descriptor rings and hardware blocks. The visible `tg3_reset_hw` body is truncated mid-statement, so later reset programming is not available in this chunk.

PTP support appears for capable chips through `tg3_ptp_caps`, `tg3_ptp_init/resume/fini`, `tg3_refclk_read/write`, `tg3_ptp_adjfine`, `tg3_ptp_adjtime`, `tg3_ptp_gettimex`, `tg3_ptp_settime`, and `tg3_ptp_enable`. TX and RX timestamp conversion uses `tg3_hwclock_to_timestamp`; TX timestamps may be completed asynchronously via `tg3_ptp_ts_aux_work` if the hardware timestamp has not advanced at completion time.

Risks and fragile areas:
- Extensive chip-revision branching means small changes can regress only one ASIC family.
- Ordering is critical: the code relies on `rmb`, `wmb`, `smp_mb`, `smp_wmb`, readbacks, and mailbox flushes around DMA descriptors, interrupt reenable, and posted MMIO.
- TX DMA workarounds for 4GB boundary, 40-bit addressing, short DMA, 5701 alignment, and TSO bugs are easy to break if descriptor accounting changes.
- RX recycling transfers ownership by moving DMA mappings between rings; incorrect barriers or index masking can corrupt buffers.
- Power/reset paths intentionally drop and reacquire locks around `synchronize_irq`; interrupt handlers also check `CHIP_RESETTING` and `irq_sync`.
- NVRAM writes manipulate write-enable, page erase, endian conversion, and GPIO write-protect state; failures must unwind locks/access bits correctly.
- Firmware and APE interactions use timeouts and shared-memory/event conventions that are not self-describing without `tg3.h` and hardware documentation.

Study notes:
- Start with the access macros (`tw32`, `tr32`, mailbox helpers), because most higher-level behavior depends on whether writes are direct, indirect, or flushed.
- Track ownership separately for host memory rings, NIC SRAM RCBs, and status blocks; the driver intentionally separates RX producer descriptors from RX return/status descriptors.
- For link behavior, distinguish phylib (`USE_PHYLIB`) from the driver’s internal copper/fiber setup paths.
- For TX, follow the normal path first: queue mapping to `tg3_napi`, descriptor budget, DMA map head/frags, flags/MSS/VLAN/PTP, barrier, producer update, mailbox poke.
- For RX, follow opaque ring keys and descriptor cookies; the packet status ring points back to producer-ring buffers rather than being the original producer descriptor.
- Treat reset/power code as the integration spine: it touches firmware, PCI config, clocks, PHY, rings, interrupts, statistics, and management state.

### Chunk 2: `chunk-95a449f2e847-00002-of-00002`

## `sources/bpf-next/drivers/net/ethernet/broadcom/tg3.c`

**Purpose:** This chunk covers much of the Broadcom Tigon3 Ethernet driver lifecycle: hardware reset/init tail, open/close, interrupt setup, timer maintenance, ethtool operations, diagnostics/self-tests, NVRAM/EEPROM discovery, PHY probing, PCI probe/remove, suspend/resume, shutdown, and PCI error recovery.

**Important symbols/configuration:**
- Hardware bring-up: `tg3_init_hw`, `tg3_start`, `tg3_stop`, `tg3_open`, `tg3_close`, `tg3_restart_hw`, `tg3_reset_task`.
- Interrupt mode selection: `tg3_ints_init`, `tg3_enable_msix`, `tg3_test_msi`, `tg3_request_irq`; supports INTx, MSI, MSI-X, RSS/TSS queue scaling.
- Periodic work: `tg3_timer`, `tg3_periodic_fetch_stats`, `tg3_chk_missed_msi`, ASF/APE heartbeat handling.
- Ettool/netdev ABI: `tg3_ethtool_ops`, `tg3_netdev_ops`, including link settings, rings, pause, RSS hash indirection, channels, EEPROM access, coalescing, EEE, stats, self-test, hwtstamp.
- Diagnostics: `tg3_test_nvram`, `tg3_test_registers`, `tg3_test_memory`, `tg3_test_dma`, `tg3_test_loopback`, `tg3_self_test`.
- NVRAM/firmware metadata: `tg3_nvram_init`, chip-specific `tg3_get_*_nvram_info`, `tg3_read_vpd`, `tg3_read_fw_ver`.
- Probe/setup: `tg3_get_invariants`, `tg3_detect_asic_rev`, `tg3_phy_probe`, `tg3_get_device_address`, `tg3_init_one`.
- Power/error paths: `tg3_suspend`, `tg3_resume`, `tg3_shutdown`, `tg3_io_error_detected`, `tg3_io_slot_reset`, `tg3_io_resume`.

**Dependencies:** This is Linux kernel driver code depending heavily on PCI, netdev, ethtool, DMA mapping, PHY/MDIO, firmware loading, hwmon, PTP, DMI quirks, timers/workqueues, NAPI, and low-level MMIO helpers/macros such as `tr32`, `tw32`, `tg3_flag`, `tg3_asic_rev`, and register constants defined elsewhere.

**Integration role:** The visible code binds the PCI device to a `net_device`, discovers chip revision and board capabilities, configures DMA/register access workarounds, initializes PHY/NVRAM/firmware metadata, exposes standard network and ethtool interfaces, and coordinates runtime state transitions. `module_pci_driver(tg3_driver)` registers the PCI driver using `tg3_pci_tbl` from outside the chunk.

**Risks and tricky areas:**
- Many code paths are chip-revision-specific; regressions can affect only narrow Broadcom ASIC families.
- Locking is delicate: paths mix `rtnl_lock`, `netdev_lock`, `tg3_full_lock`, spinlocks, timers, workqueues, IRQ teardown, and NAPI state.
- Hardware reset/restart paths release and reacquire locks in annotated functions; ordering matters for deadlock and use-after-free avoidance.
- EEPROM/NVRAM access handles mixed endian formats, unaligned ethtool reads/writes, protected regions, and multiple flash vendors.
- DMA setup includes many platform/chipset workarounds, including 32/40/64-bit masks and boundary tuning.
- Self-tests modify hardware state, halt CPUs, reset PHY/MAC, and then attempt to restore the running device.
- Firmware loading changes advertised capabilities: missing TSO/EEE firmware can disable features instead of failing open on some chips.
- PCI error recovery and shutdown paths must work when MMIO may be unavailable or device power state is changing.

**Study notes:**
- Read `tg3_get_invariants()` first to understand how flags drive almost every later branch.
- Then follow probe order in `tg3_init_one()`: PCI enable, MMIO map, invariants, DMA mask, features, MAC address, DMA test, timer, netdev registration.
- Runtime flow is `tg3_open()` → `tg3_power_up()` → `tg3_start()` → IRQ/NAPI allocation → `tg3_init_hw()`/`tg3_reset_hw()`.
- Most ethtool setters either update cached config and restart hardware, or program live registers under `tg3_full_lock`.
- The visible chunk is partial: many critical helpers, register definitions, firmware loaders, ring allocation, TX/RX paths, and PHY helpers are referenced but not shown.
