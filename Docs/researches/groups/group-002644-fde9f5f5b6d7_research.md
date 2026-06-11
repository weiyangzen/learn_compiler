## `sources/bpf-next/drivers/net/ethernet/sfc/selftest.c`
- Purpose: implements driver self-tests split into online checks (`phy_alive`, NVRAM, interrupt delivery, event queue IRQ/DMA) and offline disruptive checks (chip tests, PHY tests, loopback modes).
- Important symbols: `IRQ_TIMEOUT`, `LOOPBACK_TIMEOUT_MS`, `struct efx_loopback_payload`, `struct efx_loopback_state`, `efx_selftest()`, `efx_test_loopbacks()`, `efx_loopback_rx_packet()`, async helpers `efx_selftest_async_*()`.
- Dependencies: heavily uses `efx->type` callbacks (`test_nvram`, `test_chip`, `monitor`, `check_mac_fault`), MCDI PHY helpers, channel iteration macros, TX enqueue path, and port reconfiguration via `__efx_reconfigure_port()`.
- Integration role: this is the execution engine behind ethtool self-test reporting; loopback RX validation relies on `efx->loopback_selftest` being visible to the RX path, and offline mode detaches/reattaches the netdev around hardware state changes.
- Risks: timing-sensitive code tolerates large IRQ latency with exponential backoff; loopback validation is strict on packet shape/length and can fail from stray packets or flush races; state publication uses barriers and shared pointers, so ordering bugs here would be hard to reproduce.
- Study notes: follow the lifecycle `efx_selftest()` -> optional detach/chip test -> PHY/loopback -> restore PHY/loopback state. The loopback path is easiest to understand by tracing `efx_iterate_state()` -> `efx_begin_loopback()` -> `efx_loopback_rx_packet()` -> `efx_end_loopback()`.

## `sources/bpf-next/drivers/net/ethernet/sfc/selftest.h`
- Purpose: declares the self-test ABI shared across the driver and ethtool support.
- Important symbols: `struct efx_loopback_self_tests`, `EFX_MAX_PHY_TESTS`, `struct efx_self_tests`, plus prototypes for `efx_selftest()` and async self-test hooks.
- Dependencies: sized by `EFX_MAX_TXQ_PER_CHANNEL`, `EFX_MAX_CHANNELS`, and `LOOPBACK_TEST_MAX`, so it is tightly coupled to queue/channel topology and loopback enum definitions.
- Integration role: result arrays map directly onto ethtool string/data generation in `ethtool_common.c`; value convention is explicit: `1` pass, `-1` fail, `0` not run.
- Risks/study notes: array sizing is part of the ABI between collection and reporting, so any channel/loopback count change must keep these structures in sync.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/Kconfig`
- Purpose: kernel build-time feature switches for the Siena (`sfc-siena`) driver family.
- Important configuration: `SFC_SIENA` main tristate; optional `SFC_SIENA_MTD`, `SFC_SIENA_MCDI_MON`, `SFC_SIENA_SRIOV`, `SFC_SIENA_MCDI_LOGGING`.
- Dependencies: requires `PCI` and `PTP_1588_CLOCK`; optional blocks depend on `MTD`, `HWMON`, `PCI_IOV`; selects `MDIO` and `CRC32`.
- Integration role: gates which objects and code paths are compiled, especially MTD exposure, SR-IOV support, sensor exposure, and sysfs-controlled MCDI tracing.
- Risks/study notes: mixed built-in/module constraints (`!(SFC_SIENA=y && MTD=m)` style) matter for linkability; review these first when features appear “missing” at runtime.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/Makefile`
- Purpose: defines the Siena module object graph.
- Important symbols: `sfc-siena-y` core object list; conditional additions for `mtd.o` and `siena_sriov.o`; final target `obj-$(CONFIG_SFC_SIENA) += sfc-siena.o`.
- Dependencies: pulls in shared driver pieces (`selftest.o`, `ethtool_common.o`, `efx_common.o`) plus Siena-specific front-end files.
- Integration role: shows that top-level `selftest.c` is reused by Siena builds, while most runtime plumbing is under `siena/`.
- Risks/study notes: this is the quickest file to confirm whether a source change actually affects the Siena module.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/bitfield.h`
- Purpose: central bitfield access/manipulation layer for little-endian NIC register/DMA structures up to 128 bits.
- Important symbols: `efx_dword_t`, `efx_qword_t`, `efx_oword_t`; extraction macros `EFX_*_FIELD`, population macros `EFX_POPULATE_*`, mutation macros `EFX_SET_*`, masks `EFX_MASK32/64`.
- Dependencies: relies on kernel endian helpers and `BITS_PER_LONG` to select 32-bit vs 64-bit implementations; intended for MMIO/DMA register definitions elsewhere.
- Integration role: this is binary-tooling-critical infrastructure; register layouts and descriptor packing in the rest of the driver are expressed through these macros rather than native C bitfields.
- Risks: macro-heavy API has shift-width edge cases, architecture-dependent branches, and many variadic wrappers; misuse can silently corrupt on-wire/register encoding.
- Study notes: learn the pattern `FIELD_LBN/WIDTH` -> `EFX_LOW_BIT/HIGH_BIT` -> extract/populate/set. The header avoids C bitfields specifically to preserve layout control and cross-arch efficiency.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx.c`
- Purpose: main Siena PCI/netdev driver entry point: probe/remove, net_device ops, module params, PM hooks, notifier wiring, and netdev registration.
- Important symbols: module params (`interrupt_mode`, `rss_cpus`, `efx_separate_tx_channels`, IRQ moderation defaults, `phy_flash_cfg`, `debug`), lifecycle functions `efx_pci_probe()`, `efx_pci_remove()`, `efx_register_netdev()`, `efx_net_open()/stop()`, XDP entrypoints.
- Dependencies: orchestrates `efx_common`, `efx_channels`, MCDI/port helpers, SR-IOV hooks, MTD, PTP, and type-specific ops through `efx->type`.
- Integration role: bridges PCI discovery to a registered Linux netdev, sets feature flags/XDP capability, manages associated multi-function devices via primary/secondary lists, and installs the ethtool/netdev ops tables.
- Risks: error unwinding is deep and stateful; probe retries and reset-pending checks can mask timing bugs; XDP setup is constrained by MTU and prior `rxq_info` failures; PM resume path must re-enable device, reset, init, then thaw in the right order.
- Study notes: trace the happy path as `efx_pci_probe()` -> `efx_siena_init_struct()` -> `efx_siena_init_io()` -> `efx_pci_probe_post_io()` -> `efx_register_netdev()`. Most runtime behavior then enters via `ndo_open`, ethtool ops, or reset work.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx.h`
- Purpose: public Siena driver interface for TX/RX helpers, filter wrappers, IRQ moderation APIs, MTD hooks, XDP TX, and small state helpers.
- Important symbols: `efx_enqueue_skb()` via `INDIRECT_CALL_1`, queue size bounds `EFX_RXQ_MIN_ENT`, `EFX_TXQ_MIN_ENT`, `EFX_TXQ_MAX_ENT`, filter wrapper inlines, device attach/detach helpers.
- Dependencies: depends on `efx_nic_type` callback table semantics and many shared struct definitions from `net_driver.h`/`filter.h`.
- Integration role: thin abstraction layer used across the Siena codebase so callers do not open-code callback dispatch or common safety checks.
- Risks/study notes: several helpers encode policy, not just plumbing, especially queue size formulas and `efx_device_detach_sync()`. `INDIRECT_CALL_1` means TX enqueue may resolve differently by NIC type.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_channels.c`
- Purpose: owns interrupt-mode selection, channel topology, event queue lifecycle, NAPI processing, XDP TX queue mapping, and channel reallocation.
- Important symbols: global tunables `efx_siena_interrupt_mode`, `efx_siena_rss_cpus`, adaptive IRQ thresholds; core functions `efx_siena_probe_interrupts()`, `efx_allocate_msix_channels()`, `efx_siena_set_channels()`, `efx_siena_realloc_channels()`, `efx_poll()`.
- Dependencies: interacts with PCI MSI/MSI-X APIs, topology/CPU masks, NAPI, RX/TX queue code, MCDI mode switching, SR-IOV sizing, and NIC-specific eventq operations.
- Integration role: translates system resources plus module params into concrete RX/TX/XDP channel layout, then drives per-channel event processing and interrupt affinity at runtime.
- Risks: resource accounting for MSI-X vectors, VIs, XDP event queues, and shared vs dedicated TX queues is subtle; reallocation clones channel state and swaps pointers, so rollback correctness matters; adaptive moderation updates only on RX channels after 1000 IRQs.
- Study notes: split the file into four concerns: interrupt allocation, channel object management, start/stop paths, and NAPI/event processing. `efx_set_xdp_channels()` is the key mapping function for understanding queue numbering.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_channels.h`
- Purpose: exports the Siena channel/interrupt/NAPI management surface.
- Important symbols: probe/remove/enable/disable interrupt APIs, channel setup/teardown APIs, eventq start/stop, reallocation, and global interrupt/RSS tunables.
- Dependencies: consumers include core driver setup, ethtool ringparam handling, reset paths, and self-test logic.
- Integration role: this is the boundary between generic lifecycle code (`efx.c`, `efx_common.c`) and the channel/event implementation.
- Risks/study notes: header is small, but every exported function participates in lifecycle ordering; call sites should be read alongside this file to understand when queues exist vs are only configured.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_common.c`
- Purpose: shared Siena runtime logic for MAC/port reconfiguration, datapath start/stop, monitoring, resets, stats, PCI BAR/DMA setup, sysfs MCDI logging, PCI error recovery, and feature checks.
- Important symbols: reset workqueue helpers, `efx_siena_start_all()/stop_all()`, `efx_siena_reset*()`, `efx_siena_init_struct()/fini_struct()`, `efx_siena_init_io()/fini_io()`, `efx_siena_features_check()`, `efx_siena_change_mtu()`.
- Dependencies: central coordinator across netdev, workqueues, PCI, MCDI, channel control, type callbacks, PTP, filters, and self-test async hooks.
- Integration role: this file is the operational core beneath `efx.c`; it turns registered objects into a working datapath and handles recovery when the device, firmware, or PCI bus misbehaves.
- Risks: reset sequencing is lock-sensitive (`mac_lock`, `filter_sem`, RTNL) and state-sensitive (`STATE_*`, `reset_pending`); datapath sizing changes MTU/XDP/scatter behavior together; PCI error handling forces full stop/reset semantics.
- Study notes: understand the pairings: `start_all/stop_all`, `reset_down/reset_up`, `init_io/fini_io`, `init_struct/fini_struct`. The state machine around `reset_pending` and `STATE_READY/RECOVERY/DISABLED` is the main control plane.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_common.h`
- Purpose: declarations and small helpers for the shared Siena runtime layer.
- Important symbols: DMA/EQ size constants, reset APIs, `efx_check_disabled()`, NAPI scheduling helpers, MAC/feature/MTU APIs, and exported PCI error handlers.
- Dependencies: consumed by core probe code, ethtool, interrupt/channel code, and NIC-specific backends.
- Integration role: provides the contract for the shared control plane implemented in `efx_common.c`.
- Risks/study notes: constants here define queue-size ceilings/floors used by ethtool and allocation code; `efx_schedule_channel_irq()` also writes `event_test_cpu`, which ties directly into self-test interrupt accounting.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/enum.h`
- Purpose: enumerates loopback modes and reset types, plus helper masks/macros around them.
- Important symbols: `enum efx_loopback_mode`, `LOOPBACK_TEST_MAX`, `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, `LOOPBACK_*` macros; `enum reset_type` with method/reason split and `RESET_TYPE_MAX_METHOD`.
- Dependencies: used by self-test selection/reporting, port reconfiguration logic, and reset scheduling.
- Integration role: establishes shared symbolic values that feed bitmask checks, array sizing, and string tables in other files.
- Risks: comments note required synchronization with related defines; reset enum ordering is semantically important because reset scopes are cleared with bit arithmetic.
- Study notes: `RESET_TYPE_MCDI_TIMEOUT` is intentionally outside the normal scope hierarchy; that exception explains several special-case branches in reset code.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool.c`
- Purpose: Siena-specific ethtool ops table and handlers for coalescing, ring sizes, WoL, timestamp info, LEDs, register dumps, and selected PHY/FEC hooks.
- Important symbols: `efx_siena_ethtool_ops`, `EFX_ETHTOOL_EEPROM_MAGIC`, `efx_ethtool_set_coalesce()`, `efx_ethtool_set_ringparam()`, `efx_ethtool_phys_id()`.
- Dependencies: delegates most substantive work to `efx_common`, `ethtool_common`, PTP, MCDI, and type callbacks.
- Integration role: binds Linux ethtool API expectations to driver internals, especially queue reallocation and IRQ moderation policies.
- Risks: coalescing behavior preserves historical nonstandard `*_usecs_irq` compatibility; ringparam changes trigger full channel reallocation and minimum TX queue enforcement; WoL/FEC support depends entirely on backend callbacks.
- Study notes: read this with `ethtool_common.c`; this file is the concise front-end, while stats/self-test/filter/RSS details live in the common companion.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool_common.c`
- Purpose: shared Siena ethtool implementation for stats, self-test strings/data, pause settings, flow steering rules, RSS config, module EEPROM/info, reset, and link settings.
- Important symbols: `struct efx_sw_stat_desc`, `efx_siena_ethtool_self_test()`, `efx_ethtool_fill_self_tests()`, `efx_siena_ethtool_get_stats()`, `efx_ethtool_set_class_rule()`, RSS helpers `get/set_rxfh*()`.
- Dependencies: consumes `selftest.h`, filter APIs from `efx.h`, MCDI PHY/module helpers, per-channel/per-queue stats, and loopback/reset enums.
- Integration role: converts driver-internal structures into ethtool-visible names, counters, and RX classification rules; it is effectively the ethtool ABI formatter for Siena.
- Risks: filter rule translation is strict and rejects partial masks for many fields; self-test string ordering must stay identical between count, string fill, and data fill; stats collection mixes locked NIC stats with unlocked per-queue packet counts.
- Study notes: the self-test and RXNFC code are the densest parts. For RX flow steering, follow the reversible mapping between `struct efx_filter_spec` and `struct ethtool_rx_flow_spec`.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool_common.h`
- Purpose: declares the shared ethtool support surface used by `ethtool.c` and possibly other Siena files.
- Important symbols: prototypes for driver info, self-test, pause params, stats/string-set access, link/FEC APIs, RXNFC/RSS APIs, reset, and module EEPROM/info.
- Dependencies: mirrors the division of labor implemented in `ethtool_common.c`.
- Integration role: stable interface layer between the ethtool ops table and the larger support implementation.
- Risks/study notes: useful as an index of supported ethtool features; when auditing feature coverage, compare this header against the ops table in `ethtool.c`.
