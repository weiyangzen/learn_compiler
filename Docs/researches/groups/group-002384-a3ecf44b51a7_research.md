## `sources/bpf-next/drivers/net/ethernet/altera/altera_tse.h`
- Purpose: central hardware/driver contract for the Altera Triple-Speed Ethernet (TSE) MAC: register layout, bit definitions, DMA abstraction, per-device private state, and MMIO helpers.
- Important symbols: `struct altera_tse_mac` and `struct altera_tse_mdio` mirror the device register map; `MAC_CMDCFG_*` encodes `command_config`; `struct altera_dmaops` abstracts SGDMA vs MSGDMA; `struct altera_tse_private` is the runtime state carried by `netdev_priv()`.
- Dependencies: Linux net stack (`netdevice.h`, `skbuff` via `struct sk_buff`), PHY/phylink (`phy.h`, `phylink.h`), DMA APIs, list/spinlock primitives, MMIO accessors.
- Integration role: all other TSE sources consume this header for register offsets via `tse_csroffs()`, ring buffer bookkeeping, and DMA backend callbacks.
- Risks: register structs are ABI-like MMIO overlays, so field order/size is critical; the simple `csrrd*/csrwr*` helpers do raw offset arithmetic without additional validation; optional register blocks are documented but still part of the struct, so readers must know which IP configuration is actually present.
- Study notes: trace `command_config`, `tx_cmd_stat`, `rx_cmd_stat`, and the `dmaops` vtable first; those are the main seams between MAC control, DMA engines, and phylink.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_tse_ethtool.c`
- Purpose: exposes TSE driver information, register dumps, stats, message level control, and link settings through ethtool.
- Important symbols: `stat_gstrings`, `tse_fill_stats()`, `tse_get_regs()`, `tse_ethtool_{get,set}_link_ksettings()`, and `tse_ethtool_ops`.
- Dependencies: `altera_tse.h` MMIO helpers, Linux ethtool API, and phylink’s ethtool bridge (`phylink_ethtool_ksettings_*`).
- Integration role: `altera_tse_set_ethtool_ops()` is called from probe, so user space gets stats and register visibility without touching core TX/RX logic.
- Risks: 64-bit counters are assembled from separate MSB/LSB reads without a latch, so values can be inconsistent under traffic; `tse_get_regs()` blindly dumps the first 128 32-bit registers even though some TSE register regions are optional/reserved.
- Study notes: the stat names map directly onto `struct altera_tse_mac` counters; useful for understanding which hardware counters the driver trusts versus which kernel `net_device_stats` fields it updates in software.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_tse_main.c`
- Purpose: main platform driver for TSE, covering probe/remove, MDIO bus setup, phylink integration, MAC reset/init, NAPI RX/TX servicing, DMA ring management, and netdev operations.
- Important symbols: `tse_open()`, `tse_shutdown()`, `tse_start_xmit()`, `tse_rx()`, `tse_tx_complete()`, `altera_tse_probe()`, `alt_tse_phylink_ops`, and the two `altera_dmaops` instances for SGDMA/MSGDMA.
- Dependencies: device tree resources/properties, DMA APIs, NAPI, phylink/PCS (`lynx_pcs` via `mdio_regmap`), and backend-specific DMA implementations from `altera_sgdma.h` / `altera_msgdma.h`.
- Integration role: this is the glue layer joining platform resources, MAC register programming, PHY/PCS discovery, DMA backend dispatch, and the Linux networking lifecycle.
- Risks: `free_skbufs()` frees RX/TX buffer contents but only `kfree`s `tx_ring`, so `rx_ring` appears leaked on shutdown/error; the `phylink_of_phy_connect()` failure path jumps to `tx_request_irq_error` and frees only `rx_irq`, leaving `tx_irq` allocated; `priv->hash_filter` is forcibly reset to `0`, effectively disabling the DT-controlled hash multicast path; `tse_set_rx_mode_hashfilter()` sets promiscuous mode but never visibly clears it.
- Study notes: read the open/shutdown path together with the DMA vtable, then follow `tse_poll()` and `altera_isr()` to understand the interrupt-to-NAPI handoff; phylink callbacks are minimal and mostly update speed/duplex bits in `command_config`.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_utils.c`
- Purpose: tiny MMIO bit-manipulation helpers for TSE registers.
- Important symbols: `tse_set_bit()`, `tse_clear_bit()`, `tse_bit_is_set()`, `tse_bit_is_clear()`.
- Dependencies: `altera_tse.h` for `csrrd32/csrwr32`.
- Integration role: used by MAC init/reset and RX mode code to update register bits without duplicating read-modify-write logic.
- Risks: helpers do no locking internally, so callers must already hold the appropriate spinlock when touching shared MAC registers.
- Study notes: these are convenience wrappers, not abstractions with side effects; concurrency correctness lives entirely at call sites.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_utils.h`
- Purpose: declarations for the MMIO bit helpers used across the TSE driver.
- Important symbols: the four helper prototypes only.
- Dependencies: basic kernel type/compiler headers.
- Integration role: shared utility header between `altera_utils.c` and `altera_tse_main.c`.
- Risks: none beyond the locking expectations inherited from the implementation.
- Study notes: minimal header; most real context is in `altera_tse.h`.

## `sources/bpf-next/drivers/net/ethernet/amazon/Kconfig`
- Purpose: Kconfig entry point for Amazon Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_AMAZON` gates vendor submenu visibility; `ENA_ETHERNET` is the real build option, `tristate`, dependent on `PCI_MSI`, little-endian CPUs, and optional PTP clock support, while selecting `DIMLIB` and `NET_DEVLINK`.
- Dependencies: kernel Kconfig symbols for MSI, endianness, PTP, devlink, and dynamic interrupt moderation library.
- Integration role: controls whether `drivers/net/ethernet/amazon/ena/` is compiled.
- Risks: `ENA_ETHERNET` is unavailable on big-endian builds by design; PTP support is optional at dependency level, so runtime PHC paths must still handle absence cleanly.
- Study notes: the `select NET_DEVLINK` line explains why devlink support is wired into ENA sources.

## `sources/bpf-next/drivers/net/ethernet/amazon/Makefile`
- Purpose: top-level make dispatch for Amazon Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_ENA_ETHERNET) += ena/`.
- Dependencies: `CONFIG_ENA_ETHERNET` from Kconfig.
- Integration role: includes the ENA subdirectory only when enabled.
- Risks: none; straightforward build plumbing.
- Study notes: confirms ENA is the only Amazon Ethernet driver in this subset.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/Makefile`
- Purpose: build recipe for the ENA driver objects.
- Important symbols/configuration: `ena-y := ena_netdev.o ena_com.o ena_eth_com.o ena_ethtool.o ena_xdp.o ena_phc.o ena_devlink.o ena_debugfs.o`.
- Dependencies: `CONFIG_ENA_ETHERNET`.
- Integration role: shows the driver split between core admin/comms (`ena_com*`), netdev logic, ethtool, XDP, PHC, devlink, and debugfs.
- Risks: object ordering matters only insofar as unresolved symbol relationships are satisfied by the linker; no special conditionals are visible here.
- Study notes: this list is a useful map of the subsystem boundaries; only a subset of them is present in this prompt.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_admin_defs.h`
- Purpose: hardware/admin-queue ABI definition file for ENA devices.
- Important symbols: admin opcodes/status enums, feature/capability IDs, RSS/LLQ/PHC/AENQ enums, and the full set of AQ/ACQ descriptor structures such as `ena_admin_aq_entry`, `ena_admin_get_feat_resp`, `ena_admin_feature_llq_desc`, `ena_admin_phc_resp`.
- Dependencies: `BIT`, `GENMASK`, and `struct ena_common_mem_addr` from `ena_common_defs.h`.
- Integration role: this header is the contract consumed by `ena_com.c` for constructing admin commands and decoding device responses; it is effectively wire-format/firmware ABI.
- Risks: layout stability is critical; any field/bit mismatch breaks device communication. Many structures carry packed protocol semantics without explicit `__packed`, relying on natural layout, so source-level changes must preserve exact alignment/order.
- Study notes: start with `ena_admin_aq_feature_id`, `ena_admin_aq_caps_id`, and the `*_MASK` macros, then map them to the helpers in `ena_com.c` that submit `GET_FEATURE`, `SET_FEATURE`, and `GET_STATS`.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_com.c`
- Purpose: ENA communication layer implementation for admin queues, async event queues, IO queue creation/destruction, MMIO readless support, RSS configuration, LLQ setup, host attributes, stats retrieval, interrupt moderation, and PHC access.
- Important symbols: `ena_com_execute_admin_command()`, `ena_com_admin_init()/destroy()`, `ena_com_create_io_queue()/destroy_io_queue()`, `ena_com_get_dev_attr_feat()`, `ena_com_config_dev_mode()`, `ena_com_rss_init()`, `ena_com_dev_reset()`, `ena_com_phc_*()`, and the internal completion-context machinery around `struct ena_comp_ctx`.
- Dependencies: `ena_com.h`, DMA-coherent memory, MMIO register definitions, admin descriptor ABI from `ena_admin_defs.h`, queue descriptor types from other ENA headers, and kernel completion/spinlock/time helpers.
- Integration role: this is the driver’s device-facing core. Higher layers prepare contexts and buffers; `ena_com.c` turns them into admin/IO queue state, MMIO doorbells, and DMA-backed control structures.
- Risks: many failure paths transition `admin_queue->running_state` to false, so recovery logic must be robust; polling and interrupt completion modes share state and need precise ordering; readless MMIO and PHC both busy-wait under spin protection and are sensitive to timeout tuning; several allocation paths retry the same allocator call immediately, which does not add resilience.
- Study notes: read in layers: admin queue setup/submission/completion first, then IO queue creation, then feature negotiation (`get_feature`, LLQ, RSS, PHC). The code is heavily feature-gated by `supported_features` and `capabilities`.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_com.h`
- Purpose: public interface and core data model for the ENA communication layer.
- Important symbols: `struct ena_com_dev`, `struct ena_com_admin_queue`, `struct ena_com_io_sq/cq`, `struct ena_rss`, `struct ena_com_phc_info`, `struct ena_com_dev_get_features_ctx`, and the exported API prototypes for admin, IO, RSS, PHC, stats, and interrupt moderation.
- Dependencies: ENA ABI headers (`ena_common_defs.h`, `ena_admin_defs.h`, `ena_eth_io_defs.h`, `ena_regs_defs.h`) plus standard Linux DMA/MMIO/netdevice infrastructure.
- Integration role: shared contract between `ena_com.c`, `ena_eth_com.c`, and upper driver layers such as `ena_netdev.c`.
- Risks: many inline helpers assume queue sizes are powers of two and that callers have already validated indices; `struct ena_com_dev` is large and central, so initialization ordering matters a lot.
- Study notes: this header is the best map of subsystem responsibilities. The division between admin queue control (`ena_com_*`) and fast-path descriptor preparation (`ena_eth_com_*`) is explicit.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_common_defs.h`
- Purpose: tiny shared ABI header for ENA common memory-address representation and spec version constants.
- Important symbols: `ENA_COMMON_SPEC_VERSION_MAJOR/MINOR`, `struct ena_common_mem_addr`.
- Dependencies: none beyond basic integer types brought in by includers.
- Integration role: the 48-bit DMA address structure is embedded throughout ENA admin commands.
- Risks: the comment notes 48-bit addressing; callers must validate device DMA width before populating this structure.
- Study notes: small but foundational; `ena_com_mem_addr_set()` in `ena_com.c` is the main helper that writes this type.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_debugfs.c`
- Purpose: optional debugfs exposure for ENA PHC statistics.
- Important symbols: `phc_stats_show()`, `ena_debugfs_init()`, `ena_debugfs_terminate()`.
- Dependencies: compiled only under `CONFIG_DEBUG_FS`; depends on `ena_adapter` from `ena_netdev.h` and PHC helpers from `ena_phc.h`.
- Integration role: creates a per-device debugfs directory and a read-only `phc_stats` file, surfacing counters maintained by `ena_com_phc_get_timestamp()`.
- Risks: no error handling for failed `debugfs_create_dir/file`; this is typical for debugfs but means missing nodes fail silently.
- Study notes: useful for correlating PHC busy/error behavior with the low-level stats fields in `struct ena_com_stats_phc`.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_debugfs.h`
- Purpose: debugfs interface header with no-op fallbacks when debugfs is disabled.
- Important symbols: `ena_debugfs_init()` and `ena_debugfs_terminate()`.
- Dependencies: `CONFIG_DEBUG_FS`, `ena_netdev.h`, debugfs/netdevice headers.
- Integration role: lets the main driver call debugfs hooks unconditionally.
- Risks: none significant; fallback stubs intentionally hide feature absence.
- Study notes: standard kernel pattern for optional instrumentation.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_devlink.c`
- Purpose: ENA devlink integration for driver-init parameters, PHC enable validation, devlink port registration, and reload-based driver reinitialization.
- Important symbols: `ena_devlink_enable_phc_validate()`, `ena_devlink_params_get()`, `ena_devlink_reload_down()`, `ena_devlink_reload_up()`, `ena_devlink_alloc()/free()/register()/unregister()`.
- Dependencies: devlink core, PCI device identity, ENA adapter lifecycle helpers (`ena_destroy_device`, `ena_restore_device`), and PHC support checks.
- Integration role: exposes a generic `ENABLE_PHC` devlink parameter and maps devlink reload to destroy/restore of the ENA device while keeping port registration synchronized.
- Risks: reload assumes `ena_destroy_device()` / `ena_restore_device()` are safe under the surrounding `rtnl_lock`; PHC enable validation is driver-init only, so runtime toggling semantics are intentionally restricted.
- Study notes: the file is mostly control-plane glue. The critical path is how devlink param state feeds `ena_phc_enable()` before device init.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_devlink.h`
- Purpose: devlink-facing declarations for ENA.
- Important symbols: `ENA_DEVLINK_PRIV(devlink)` accessor macro and the alloc/register/free helper prototypes.
- Dependencies: `ena_netdev.h` and `<net/devlink.h>`.
- Integration role: lets the rest of the driver treat devlink as a thin wrapper around `struct ena_adapter *`.
- Risks: the private area stores a pointer-to-pointer style payload; callers must only use it with devlinks allocated by `ena_devlink_alloc()`.
- Study notes: small header; nearly all behavior is in `ena_devlink.c`.

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_com.c`
- Purpose: ENA fast-path descriptor handling for TX preparation, LLQ bounce-buffer writes, RX completion parsing, and RX descriptor posting.
- Important symbols: `ena_com_prepare_tx()`, `ena_com_rx_pkt()`, `ena_com_add_single_rx_desc()`, `ena_com_cq_empty()`, plus LLQ helpers such as `ena_com_write_bounce_buffer_to_dev()` and `ena_com_create_meta()`.
- Dependencies: `ena_eth_com.h` and, transitively, ENA queue/data structures from `ena_com.h` and ETH descriptor definitions from `ena_eth_io_defs.h`.
- Integration role: operates on already-created IO SQ/CQ objects from `ena_com.c`, filling descriptors in host memory or LLQ device memory and decoding completion descriptors back into driver-owned RX/TX contexts.
- Risks: LLQ mode is sensitive to header sizing, descriptor packing, and burst limits; phase/head/tail management assumes power-of-two queue sizes and exact descriptor accounting; RX packet assembly can fail hard on malformed descriptor sequences (`FIRST` unexpectedly set mid-packet).
- Study notes: study host-memory TX and LLQ TX separately. The control flow around `have_meta`, `sq_update_tail`, and bounce-buffer closing explains how ENA minimizes metadata writes while still supporting inline headers.
