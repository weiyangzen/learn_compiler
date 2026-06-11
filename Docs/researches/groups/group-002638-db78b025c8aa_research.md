## `sources/bpf-next/drivers/net/ethernet/sfc/ethtool_common.c`
Purpose: common ethtool support for newer `sfc` NICs, covering driver info, stats, self-tests, pause/FEC/link settings, RX classification filters, RSS configuration/contexts, reset, and module EEPROM/info access.

Important symbols/configuration:
- `struct efx_sw_stat_desc` and `efx_sw_stat_desc[]`: declarative table mapping software stats to `efx_nic`, `efx_channel`, or `efx_tx_queue` fields via offsets plus reader callbacks.
- `efx_ethtool_fill_self_tests()`, `efx_fill_test()`, `efx_fill_loopback_test()`: keep self-test string layout and result layout consistent.
- `efx_describe_per_queue_stats()`: adds per-channel TX/RX packet counters plus XDP TX queue packet counters.
- RX flow classification helpers:
  - `efx_ethtool_get_class_rule()`: converts internal `efx_filter_spec` to ethtool flow specs.
  - `efx_ethtool_set_class_rule()`: validates ethtool flow specs and converts them back to internal filter specs.
- RSS support:
  - `efx_ethtool_get_rxfh_fields()`: reports hash tuple fields per flow type and RSS context.
  - `efx_ethtool_get_rxfh()`, `efx_ethtool_set_rxfh()`: default RSS key/indir handling.
  - `efx_ethtool_create_rxfh_context()`, `modify`, `remove`: custom RSS context lifecycle via type hooks.
- Locking-sensitive entry points use `efx->mac_lock` or `efx->stats_lock`; some comments require `rtnl_lock`.

Dependencies:
- Core driver types/macros from `net_driver.h`, `nic.h`, `rx_common.h`.
- Firmware/PHY/MCDI plumbing via `mcdi.h`, `mcdi_port_common.h`.
- Self-test implementation via `selftest.h`.
- Many operations defer to NIC-type methods or MCDI helpers: `describe_stats`, `update_stats`, `rx_push_rss_config`, `rx_push_rss_context_config`, `map_reset_flags`, `efx_mcdi_phy_*`, `efx_mcdi_port_reconfigure()`.

Integration role:
- This is the shared ethtool implementation layer for non-Falcon `sfc` devices.
- It bridges user-visible ethtool ABI to internal driver state, firmware-backed link/FEC/module operations, filter tables, and RSS context management.
- It also aggregates HW stats, SW stats, per-queue counters, and PTP stats into one ethtool stats surface.

Risks:
- Offset-based stat extraction assumes field layout/types stay aligned with descriptor macros; silent breakage is possible if structures evolve incorrectly.
- `efx_ethtool_fill_self_tests()` dereferences `tests` even though some callers pass `NULL`; in this partial view that only works if callers always provide storage for actual use, so this is a study point to verify elsewhere.
- RX filter conversion code only accepts exact full/empty masks for most fields; partial masks are rejected by design and unsupported cases fall into `WARN_ON(1)`.
- Stats collection mixes locked and unlocked phases: software stats are under `stats_lock`, per-queue packet counters and XDP counters are collected after unlocking.

Study notes:
- Compare this file with Falcon’s `falcon/ethtool.c` to see the evolution from PHY-op based control to MCDI-based control and from simple RSS to multi-context RSS.
- Follow `efx_filter_spec` definitions and NIC-type `rx_push_*` hooks to understand what filter/RSS capabilities the hardware actually exposes.
- The ethtool-facing ABI surface here is large; it is a good anchor for learning which driver subsystems are considered user-configurable.

## `sources/bpf-next/drivers/net/ethernet/sfc/ethtool_common.h`
Purpose: header declaring the shared ethtool helper API exported by `ethtool_common.c`.

Important symbols/configuration:
- Declares entry points grouped around driver info, logging, pause/FEC/link settings, stats, RX flow classification, RSS, reset, and module EEPROM/info.
- `efx_ethtool_get_stats()` marks the `stats` parameter unused with GCC-style `__attribute__((unused))`, documenting that only the `data` array matters in this implementation.
- Includes RSS context lifecycle functions, showing this common layer supports newer ethtool APIs beyond simple `get/set_rxfh`.

Dependencies:
- Requires kernel netdevice/ethtool types and driver-private `struct efx_nic`, `struct efx_self_tests`.
- Consumed by NIC-specific ethtool ops implementations or common driver glue.

Integration role:
- Defines the callable interface for wiring `struct ethtool_ops` in device-specific code.
- Makes the common ethtool logic reusable across multiple `sfc` NIC families.

Risks:
- Pure declaration file; main maintenance risk is drift between prototypes and implementation, especially for newer ethtool APIs with `netlink_ext_ack` and RSS context objects.

Study notes:
- Use this header as the API map before reading `ethtool_common.c`.
- Compare declared functions with Falcon’s standalone `falcon/ethtool.c` to identify which ethtool functionality was generalized later.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/Kconfig`
Purpose: Kconfig entries for the Falcon-generation Solarflare driver and its optional MTD support.

Important symbols/configuration:
- `config SFC_FALCON`: tristate main driver option; depends on `PCI`, selects `MDIO`, `CRC32`, `I2C`, `I2C_ALGOBIT`.
- `config SFC_FALCON_MTD`: optional flash/EEPROM exposure as MTD devices; depends on compatible `MTD` linkage and defaults to `y`.

Dependencies:
- Kernel config dependencies show the driver needs PCI transport, MDIO management, checksum support, and bitbanged I2C infrastructure.
- MTD support is explicitly constrained to avoid invalid built-in/module combinations.

Integration role:
- Governs whether `sfc-falcon` is built and whether onboard nonvolatile storage support is compiled in.
- Selected symbols hint at hardware-management paths used elsewhere in the Falcon subtree.

Risks:
- `SFC_FALCON_MTD` exposes firmware storage to userspace; useful for updates, but a misused interface is operationally sensitive.
- Dependency expression `!(SFC_FALCON=y && MTD=m)` is important for avoiding illegal linkage states.

Study notes:
- Read together with the Falcon `Makefile` and `#ifdef CONFIG_SFC_FALCON_MTD` blocks in C headers/sources to see feature gating end to end.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/Makefile`
Purpose: build recipe for the Falcon driver objects.

Important symbols/configuration:
- `sfc-falcon-y`: core object list, including datapath (`tx.o`, `rx.o`), device logic (`efx.o`, `nic.o`, `farch.o`, `falcon.o`), ethtool/selftest, PHY drivers, board support.
- `sfc-falcon-$(CONFIG_SFC_FALCON_MTD) += mtd.o`: conditional inclusion of flash/EEPROM support.
- `obj-$(CONFIG_SFC_FALCON) += sfc-falcon.o`: emits the aggregate module/object when enabled.

Dependencies:
- Tied directly to `CONFIG_SFC_FALCON` and `CONFIG_SFC_FALCON_MTD`.
- Object composition reveals subsystem boundaries within the Falcon implementation.

Integration role:
- Defines the translation unit composition of the `sfc-falcon` module.
- Shows that Falcon ethtool support is not shared with `ethtool_common.c`; it uses its own `falcon/ethtool.c`.

Risks:
- Build ordering is mostly conventional; the main maintenance risk is stale object lists when new Falcon-specific sources are added.

Study notes:
- This file is a quick index for the Falcon codebase: it tells you which `.c` files matter for probe, datapath, PHY, selftest, and tooling.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/bitfield.h`
Purpose: low-level register/DMA bitfield manipulation framework for Falcon-era hardware, abstracting 32/64/128-bit little-endian register layouts.

Important symbols/configuration:
- Types:
  - `ef4_dword_t`, `ef4_qword_t`, `ef4_oword_t`: little-endian 32/64/128-bit container unions.
- Field metadata helpers:
  - `EF4_LOW_BIT`, `EF4_WIDTH`, `EF4_HIGH_BIT`, `EF4_MASK32`, `EF4_MASK64`.
- Extraction helpers:
  - `EF4_EXTRACT_*`, `EF4_*WORD_FIELD*`, zero/all-ones predicates.
- Construction/population helpers:
  - `EF4_INSERT_*`, `EF4_POPULATE_*`, `EF4_ZERO_*`, `EF4_SET_*`.
- Architecture-sensitive aliases use `BITS_PER_LONG` to prefer 64-bit or 32-bit operations.
- `DMA_ADDR_T_WIDTH` and `EF4_DMA_TYPE_WIDTH(width)` avoid undefined/overflowing shifts when DMA addresses are narrower than field widths.

Dependencies:
- Relies on Linux endian types/macros (`__le32`, `__le64`, `cpu_to_le*`, `le*_to_cpu`) and kernel integer typedefs.
- Intended for use by register-definition headers and NIC access code.

Integration role:
- Core binary-tooling/ABI-adjacent infrastructure: this is the main way the driver encodes and decodes device register fields and DMA descriptors without native 128-bit arithmetic.
- Centralizes endian correctness and field packing semantics across the Falcon driver.

Risks:
- Macro-heavy design is powerful but brittle: wrong field metadata silently corrupts hardware programming.
- Width-dependent shifts and mask generation are carefully guarded, but callers still need valid field definitions.
- The API assumes little-endian hardware layout; misuse on host-endian data would be wrong.

Study notes:
- This header is worth understanding early because many Falcon register definitions and descriptor operations will be expressed through these macros rather than explicit bit arithmetic.
- Track how specific register field names define `*_LBN`/`*_WIDTH`; this header turns those constants into actual encode/decode logic.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/efx.c`
Purpose: main Falcon driver implementation. It owns module init/exit, PCI probe/remove, netdevice lifecycle, NAPI/event queues, channel/queue setup, port/MAC/PHY control, interrupt selection, reset and recovery flows, suspend/resume, and high-level stats maintenance.

Important symbols/configuration:
- Global/module parameters:
  - `ef4_separate_tx_channels`, `rss_cpus`, `phy_flash_cfg`, `irq_adapt_low_thresh`, `irq_adapt_high_thresh`, `debug`, `interrupt_mode`.
  - `rx_irq_mod_usec`, `tx_irq_mod_usec`, `ef4_monitor_interval`.
- User-visible string tables:
  - `ef4_loopback_mode_names[]`, `ef4_reset_type_names[]`.
- Event/NAPI pipeline:
  - `ef4_process_channel()`, `ef4_poll()`, `ef4_probe/init/start/stop/fini/remove_eventq()`.
- Channel/queue lifecycle:
  - `ef4_alloc_channel()`, `ef4_copy_channel()`, `ef4_probe_channel()`, `ef4_probe_channels()`, `ef4_realloc_channels()`.
- Datapath control:
  - `ef4_start_datapath()`, `ef4_stop_datapath()`.
- Port/MAC/PHY:
  - `ef4_link_status_changed()`, `ef4_mac_reconfigure()`, `__ef4_reconfigure_port()`, `ef4_probe/init/start/stop/fini/remove_port()`.
- Interrupt strategy:
  - `ef4_probe_interrupts()`, `ef4_enable/disable/soft_enable/soft_disable_interrupts()`, `ef4_set_channels()`.
- Reset/recovery:
  - `ef4_reset_down()`, `ef4_reset_up()`, `ef4_reset()`, `ef4_schedule_reset()`, `ef4_reset_work()`, `ef4_try_recovery()`.
- PCI/netdev integration:
  - `ef4_pci_probe()`, `ef4_pci_remove()`, `ef4_register_netdev()`, `ef4_net_open()`, `ef4_net_stop()`, `ef4_watchdog()`, `ef4_change_mtu()`, `ef4_set_features()`.

Dependencies:
- Strongly depends on type-specific ops in `efx->type` and `efx->phy_op`; this file is orchestration rather than hardware-detail implementation.
- Uses helpers from `nic.*`, `selftest.*`, RX/TX queue files, filter subsystem, MTD support, Linux PCI/netdevice/NAPI/power-management APIs.
- Compile-time feature gates include `CONFIG_SFC_FALCON_MTD`, `CONFIG_RFS_ACCEL`, `CONFIG_EEH`.

Integration role:
- This is the top-level control plane for the Falcon driver.
- It connects kernel subsystems to Falcon-specific hardware backends: PCI binds to `ef4_pci_driver`, netdevice ops to `ef4_netdev_ops`, ethtool to `ef4_ethtool_ops`, PM/error recovery to `ef4_pm_ops` and `ef4_err_handlers`.
- It also defines sequencing rules for bringing hardware up/down cleanly and preserving filter/port state across reset.

Risks:
- Concurrency and ordering are central: state transitions rely on RTNL, `mac_lock`, `stats_lock`, `filter_sem`, workqueues, timers, and interrupt/NAPI synchronization.
- Reset paths are intricate; partial failures can disable the NIC (`STATE_DISABLED`) and depend on method scope semantics from `enum reset_type`.
- `ef4_realloc_channels()` performs live channel cloning/swapping and rollback; this is a high-complexity path for queue resizing.
- Interrupt mode fallback changes queue/channel topology dynamically, so code consuming `n_channels`, `n_rx_channels`, `n_tx_channels`, and `tx_channel_offset` must remain consistent.
- PM and PCI error recovery reuse reset/startup flows; regressions here can strand the device in recovery or disabled states.

Study notes:
- Read this file as the lifecycle state machine for the driver.
- Follow `efx->type` and `efx->phy_op` method calls to see which logic is generic orchestration versus hardware-specific implementation.
- The channel/eventq/NAPI sections are the clearest entry point for understanding the runtime datapath.
- The reset and probe/remove sequences are the key reliability paths.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/efx.h`
Purpose: Falcon driver internal public header, declaring major subsystem entry points, constants, inline helpers, and filter wrappers.

Important symbols/configuration:
- Queue sizing constants: `EF4_MAX_DMAQ_SIZE`, `EF4_DEFAULT_DMAQ_SIZE`, `EF4_MIN_DMAQ_SIZE`, `EF4_MAX_EVQ_SIZE`, `EF4_MIN_EVQ_SIZE`, `EF4_TSO_MAX_SEGS`, `EF4_RXQ_MIN_ENT`, `EF4_TXQ_MIN_ENT(efx)`.
- TX/RX subsystem APIs: queue probe/init/fini/xmit/RX refill helpers.
- Filter wrapper inlines:
  - `ef4_filter_insert_filter()`, `remove_id_safe()`, `get_filter_safe()`, `count_rx_used()`, `get_rx_id_limit()`, `get_rx_ids()`.
- RFS support is compiled conditionally; when enabled, exposes `ef4_filter_rfs()` and expiration helpers.
- Global/lifecycle helpers:
  - reset, IRQ moderation, eventq start/stop, `ef4_schedule_reset()`, `ef4_update_sw_stats()`.
- Inline scheduling and detach helpers:
  - `ef4_schedule_channel()`, `ef4_schedule_channel_irq()`, `ef4_device_detach_sync()`, `ef4_rwsem_assert_write_locked()`.

Dependencies:
- Includes `net_driver.h` and `filter.h`; therefore it sits near the center of the Falcon internal API graph.
- Many declarations correspond directly to implementations in `efx.c`, `tx.c`, `rx.c`, and filter code.

Integration role:
- Serves as the shared internal contract between Falcon subsystems.
- The inline filter wrappers encapsulate delegation to `efx->type` methods while keeping call sites concise.

Risks:
- Constants here influence ABI-like behavior toward hardware rings and queue sizing; accidental changes would have broad effects.
- Inline wrappers hide dependence on populated `efx->type` methods; missing or inconsistent type ops would break many call sites.

Study notes:
- This is the best compact index of Falcon subsystem boundaries.
- Use it to map which concerns live in `efx.c` versus specialized TX/RX/filter/MTD files.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/enum.h`
Purpose: shared enumerations and helper macros for Falcon loopback modes and reset types.

Important symbols/configuration:
- `enum ef4_loopback_mode`: enumerates internal, external, and wireside loopbacks; `LOOPBACK_TEST_MAX` caps the tested subset at `LOOPBACK_PMAPMD`.
- Loopback classification macros:
  - `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, `LOOPBACKS_EXTERNAL(_efx)`,
  - `LOOPBACK_MASK`, `LOOPBACK_INTERNAL`, `LOOPBACK_EXTERNAL`,
  - `LOOPBACK_CHANGED`, `LOOPBACK_OUT_OF`.
- `enum reset_type`: distinguishes reset methods/scopes from reset reasons; `RESET_TYPE_MAX_METHOD` divides the two categories.

Dependencies:
- Used throughout the driver for self-tests, link handling, reset scheduling, and user-visible naming.
- String tables in `efx.c` must stay aligned with these enums.

Integration role:
- Provides the symbolic state vocabulary used by ethtool self-tests and reset orchestration.
- The macros let control code ask semantic questions about loopback mode classes without open-coding bit logic.

Risks:
- The comment explicitly warns to keep related defines synchronized with the enum; drift between enum values, string tables, and masks would misreport modes or mis-handle reset scope.
- Reset ordering is semantic, not just numeric; `ef4_schedule_reset()` and bit-clearing logic rely on that ordering.

Study notes:
- Read this before the reset and self-test code; much of their branching becomes clearer once the enum semantics are known.
- The reset enum is particularly important because “reason” values are later mapped to “method” values.

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/ethtool.c`
Purpose: Falcon-specific ethtool implementation for older `ef4` devices, exposing diagnostics, stats, self-tests, queue sizing, pause/WoL, RX classifier control, RSS, module EEPROM/info, and link settings.

Important symbols/configuration:
- `struct ef4_sw_stat_desc` and `ef4_sw_stat_desc[]`: Falcon software stats table; smaller and older than the shared `sfc` version.
- `EF4_ETHTOOL_EEPROM_MAGIC`: ethtool EEPROM magic constant, though not exercised in the visible excerpt.
- Driver info and register access:
  - `ef4_ethtool_get_drvinfo()`, `get_regs_len()`, `get_regs()`.
- Self-test/stat helpers:
  - `ef4_fill_test()`, `ef4_fill_loopback_test()`, `ef4_ethtool_fill_self_tests()`, `ef4_describe_per_queue_stats()`, `ef4_ethtool_get_stats()`, `ef4_ethtool_self_test()`.
- Interrupt moderation and ring sizing:
  - `ef4_ethtool_get/set_coalesce()`, `get/set_ringparam()`.
- Link/pause/WoL/reset:
  - `get/set_link_ksettings()`, `get/set_pauseparam()`, `get/set_wol()`, `reset()`.
- RX classification/RSS:
  - `get/set_rxnfc()`, `get_class_rule()`, `set_class_rule()`, `get_rxfh_fields()`, `get_rxfh_indir_size()`, `get/set_rxfh()`.

Dependencies:
- Uses Falcon internals from `efx.h`, filter code, `nic.h`, `selftest.h`, and PHY ops via `efx->phy_op`.
- Many operations route through type hooks (`describe_stats`, `update_stats`, `rx_push_rss_config`, `set_id_led`, `map_reset_flags`) or PHY ops.

Integration role:
- Provides the concrete `const struct ethtool_ops ef4_ethtool_ops` bound in `ef4_register_netdev()`.
- Translates user ethtool requests into Falcon queue resizing, flow-control changes, RSS programming, register dumps, and filter table changes.

Risks:
- Like the shared version, filter translation is strict and only supports exact mask patterns; unsupported rules are rejected.
- `ef4_ethtool_fill_self_tests()` dereferences `tests` despite callers in this file sometimes passing `NULL`; this is a visible point that merits verification against actual call paths or macro behavior elsewhere.
- RSS support is hardware-revision sensitive: older Falcon revisions report limited or no RSS tuple configurability and disallow key changes.
- `set_ringparam()` can trigger full channel reallocation, making ethtool queue resizing an operationally heavy action.

Study notes:
- This file is a useful contrast with `ethtool_common.c`: same broad responsibilities, but older hardware uses `phy_op` rather than MCDI, lacks RSS contexts, and has narrower stats/RSS capabilities.
- Start from `ef4_ethtool_ops` to see the complete user-facing ethtool surface for Falcon.
