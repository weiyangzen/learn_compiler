## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rx.c`
- Purpose: EF100 RX datapath implementation, from event completion through prefix parsing, checksum/FCS handling, representor dispatch, GRO submission, and RX ring doorbell updates.
- Key symbols: `PREFIX_*` macros decode packed RX prefix fields from `ef100_regs.h`; `ef100_rx_buf_hash_valid()` exposes RSS-hash validity; `__ef100_rx_packet()` is the main packet-consume path; `ef100_rx_packet()` prepares a buffer after DMA sync; `efx_ef100_ev_rx()` consumes merged RX events; `ef100_rx_write()` posts RX descriptors and rings the hardware doorbell.
- Dependencies: tightly coupled to `struct efx_channel`, `efx_rx_queue`, `efx_rx_buffer`, DMA helpers from `rx_common.h`, MMIO writes from `io.h`, EF100 register field definitions, and optional representor support under `CONFIG_SFC_SRIOV`.
- Integration role: `efx_rx_flush_packet()` in `efx.h` indirect-calls `__ef100_rx_packet()` for EF100 NICs; event processing in `efx_channels.c` eventually reaches `efx_ef100_ev_rx()`; representor traffic is diverted with `efx_ef100_find_rep_by_mport()` / `efx_ef100_rep_rx_packet()`.
- Risks: heavy reliance on packed-prefix bitfield layout and endian conversions; `receive_skb` special channels are explicitly unsupported and discarded; ingress mport mismatch drops traffic; checksum handling treats a specific L3-class code as an IP-header-checksum error; ownership differs for representor RX, so buffer lifecycle is easy to get wrong.
- Study notes: trace RX in two phases: event path (`efx_ef100_ev_rx()` -> `ef100_rx_packet()`) and flush path (`efx_rx_flush_packet()` -> `__ef100_rx_packet()`); note the `wmb()` ordering before RX doorbell writes and before credit-grant work scheduling.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rx.h`
- Purpose: public EF100 RX interface for the rest of the driver.
- Key symbols: declares `ef100_rx_buf_hash_valid()`, `efx_ef100_ev_rx()`, `ef100_rx_write()`, and `__ef100_rx_packet()`.
- Dependencies: includes `net_driver.h` for core driver types.
- Integration role: consumed by `efx.h` for indirect-call wiring and by EF100-specific setup code.
- Risks: no local guards beyond include guard; semantics of `__ef100_rx_packet()` are non-obvious unless paired with `efx_rx_flush_packet()` in `efx.h`.
- Study notes: read this header together with `efx.h` to see how generic RX code dispatches to EF100 implementations.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_sriov.c`
- Purpose: minimal EF100 SR-IOV enable/disable/configure path.
- Key symbols: `efx_ef100_pci_sriov_enable()` enables PCI SR-IOV and optionally creates VF representors when `grp_mae` exists; `efx_ef100_pci_sriov_disable()` blocks disable if VFs are assigned unless forced; `efx_ef100_sriov_configure()` is the netdev-facing entry.
- Dependencies: uses PCI SR-IOV helpers, `struct ef100_nic_data`, VF representor creation/destruction from `ef100_rep.h`, and PF state in `struct efx_nic`.
- Integration role: attached via NIC-type `sriov_configure` hook and ultimately reached from `.sriov_configure` in the PCI driver.
- Risks: partial failure during representor creation triggers cleanup of all reps and SR-IOV disable; `vf_count` is set before `pci_enable_sriov()` and reset only on failure; disable path intentionally leaves SR-IOV enabled if VFs are assigned.
- Study notes: EF100 SR-IOV here is much thinner than EF10; most policy appears to live in representor/MAE code not shown.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_sriov.h`
- Purpose: EF100 SR-IOV function declarations.
- Key symbols: `efx_ef100_sriov_configure()` and `efx_ef100_pci_sriov_disable()`.
- Dependencies: includes `net_driver.h`.
- Integration role: lets generic SR-IOV glue call EF100-specific routines.
- Risks: no feature-detection helpers here; callers must know whether the NIC type supports these operations.
- Study notes: intentionally small header, reflecting the limited EF100 SR-IOV surface in this subset.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_tx.c`
- Purpose: EF100 TX datapath implementation, including queue init, descriptor construction, TSOv3 support, representor egress override descriptors, TX completion handling, and enqueue/backpressure logic.
- Key symbols: `ef100_tx_probe()` allocates descriptor memory with one extra slot; `ef100_tx_init()` binds Linux TX queue and sets `tso_version = 3`; `ef100_tx_can_tso()` validates hardware TSO limits and reserves a TSO descriptor buffer; `ef100_make_send_desc()` / `ef100_make_tso_desc()` encode EF100 send/TSO descriptors; `ef100_tx_make_descriptors()` writes prefix/send/seg descriptors; `__ef100_enqueue_skb()` is the main enqueue path.
- Dependencies: uses skb/GSO helpers, DMA mapping helpers from `tx_common.h`, EF100 register/descriptor macros, Linux BQL APIs, and representor metadata from `ef100_rep.h`.
- Integration role: exposed through `ef100_tx.h`, selected by `efx_enqueue_skb()` indirect call in `efx.h`, and completed by `ef100_ev_tx()` from the event path.
- Risks: descriptor sequencing is subtle, especially when mixing representor prefix descriptors, raw/XDP sends, and TSO; checksum adjustment in `ef100_make_tso_desc()` mutates the TCP checksum field before hardware segmentation; queue-stop logic intentionally drops representor traffic rather than backpressuring it.
- Study notes: follow enqueue in this order: TSO eligibility -> optional representor prefix reservation -> DMA map -> descriptor materialization -> BQL/doorbell push. Memory barriers (`wmb`, `smp_mb`) are correctness-critical around `write_count` and doorbells.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_tx.h`
- Purpose: EF100 TX public interface.
- Key symbols: declares probe/init/write helpers, `ef100_ev_tx()`, `ef100_enqueue_skb()`, `__ef100_enqueue_skb()`, and `ef100_tx_max_skb_descs()`.
- Dependencies: includes `net_driver.h` and `ef100_rep.h`.
- Integration role: imported by `efx.h` so generic TX code can indirect-call EF100 implementations.
- Risks: `ef100_tx_max_skb_descs()` is declared here but implemented elsewhere in the larger driver; queue sizing macros in `efx.h` depend on it.
- Study notes: this header defines the contract between generic queue management and EF100’s custom descriptor format.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef10_regs.h`
- Purpose: register and descriptor ABI for EF10-family hardware.
- Key symbols: large set of `ER_*`, `ERF_*`, `ESF_*`, `ESE_*` constants for MMIO registers, event formats, RX/TX descriptors, interrupt/timer indirection workaround fields, and RX prefix layout constants.
- Dependencies: pure macro header; consumed by EF10/EF100 lower layers and generic queue/event code.
- Integration role: defines the bitfield contract used by descriptor population/extraction macros everywhere else.
- Risks: this is hardware ABI, so any misread of widths/bit positions breaks DMA rings, event decoding, or MMIO programming; some names overlap across revisions and rely on comments for interpretation.
- Study notes: separate mental models help: MMIO registers (`ER_*`), event fields (`ESF_*` on event entries), descriptor fields (`ESF_*`/`ERF_*`), and enumerators (`ESE_*`). The RX/TX paths in other files are much easier to follow once these groups are recognized.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef10_sriov.c`
- Purpose: full EF10 SR-IOV and virtual-switching implementation, including vport/vswitch/vadaptor lifecycle, VF MAC/VLAN administration, privilege masks, and VF link-state management.
- Key symbols: helper RPC wrappers like `efx_ef10_vswitch_alloc()`, `efx_ef10_vport_alloc()`, `efx_ef10_evb_port_assign()`; lifecycle entry points `efx_ef10_vswitching_probe_*`, `restore_*`, `remove_*`; SR-IOV hooks `efx_ef10_sriov_configure/init/fini`; administrative setters `efx_ef10_sriov_set_vf_mac()`, `set_vf_vlan()`, `set_vf_spoofchk()`, `set_vf_link_state()`, `get_vf_config()`.
- Dependencies: heavily depends on MCDI command definitions, `struct efx_ef10_nic_data`, `struct ef10_vf`, PCI SR-IOV helpers, netdev lifecycle functions, filter-table hooks, and VF-side `efx_nic` handles.
- Integration role: provides PF control-plane behavior for EF10 VFs and virtual switching; used from netdev SR-IOV ndo hooks and NIC-type callbacks.
- Risks: state restoration is complex and partially transactional; VLAN/MAC updates temporarily tear down VF datapath pieces and can leave a VF requiring reset if restore fails; assigned VFs are treated specially, so cleanup and disable semantics differ depending on guest attachment.
- Study notes: the important split is between host-created switching objects (`vswitch`, `vport`, `vadaptor`) and PCI SR-IOV state. Failure paths often restore in reverse order; reading `set_vf_vlan()` is the clearest example.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef10_sriov.h`
- Purpose: EF10 SR-IOV declarations plus PF-side cached VF state definition.
- Key symbols: `struct ef10_vf` stores VF-associated `efx`, `pci_dev`, `vport_id`, assignment flag, MAC, and VLAN; declarations for SR-IOV config/init/fini, VF admin operations, and vswitch/vadaptor helpers.
- Dependencies: includes `net_driver.h`; relies on Linux Ethernet constants for `ETH_ALEN`.
- Integration role: shared contract between SR-IOV control paths and other EF10 management code.
- Risks: `efx_ef10_sriov_wanted()` is currently hardcoded `false` in this subset, so callers relying on it must understand that VF/RSS resource gating is effectively disabled here.
- Study notes: use this file to map the high-level responsibilities before diving into the much larger `ef10_sriov.c`.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx.c`
- Purpose: top-level PCI/netdev driver entry for the SFC family, covering probe/remove, netdev registration, PM hooks, IRQ moderation configuration, XDP attachment, queue stats, and module registration for both EF10 and EF100 PCI drivers.
- Key symbols: `efx_probe_all()` / `efx_remove_all()` orchestrate NIC/port/filter/channel bring-up and teardown; `efx_net_open()` / `efx_net_stop()` are ndo start/stop; `efx_register_netdev()` wires `efx_netdev_ops` and `efx_stat_ops`; `efx_pci_probe()` / `efx_pci_remove()` are the PCI lifecycle; `efx_pci_sriov_configure()` forwards SR-IOV changes into NIC-type hooks.
- Dependencies: pulls together nearly all driver subsystems: channels, RX/TX common code, SR-IOV, devlink, MCDI, XDP, PM, MTD, and per-NIC `type` callbacks.
- Integration role: this is the central coordinator; almost every subsystem in the subset hangs off `struct efx_nic_type` callbacks invoked here.
- Risks: many multi-stage probe paths with nested cleanup; PM/reset/SR-IOV/devlink interactions depend on careful state sequencing; module init registers two PCI drivers, so unload order matters.
- Study notes: read probe in layers: `efx_pci_probe()` -> `efx_pci_probe_post_io()` -> `efx_pci_probe_main()` -> `efx_probe_all()`. The `efx_nic_type` callback table is the real architecture boundary.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx.h`
- Purpose: central public driver header for common TX/RX dispatch, queue sizing macros, filter wrappers, MTD glue, representor attach/detach helpers, and miscellaneous inline helpers.
- Key symbols: `efx_enqueue_skb()` and `efx_rx_flush_packet()` use `INDIRECT_CALL_*` to switch between generic and EF100-specific fast paths; queue sizing macros `EFX_RXQ_MIN_ENT`, `EFX_TXQ_MIN_ENT()`, `EFX_TXQ_MAX_ENT()`; filter wrapper inlines; `efx_device_detach_sync()` / `efx_device_attach_if_not_resetting()`.
- Dependencies: includes `ef100_rx.h`, `ef100_tx.h`, `efx_common.h`, `filter.h`, and Linux indirect-call wrapper support.
- Integration role: common include point used across the driver to hide per-NIC dispatch details.
- Risks: queue sizing depends on NIC-specific descriptor limits; representor attach/detach ordering is encoded in inline helpers and easy to overlook during reset/open/close analysis.
- Study notes: this file is the best map of which operations are generic and which are hardware-specialized through `efx->type`.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_channels.c`
- Purpose: channel, interrupt, event queue, NAPI, and datapath queue-allocation logic shared across the driver.
- Key symbols: `efx_probe_interrupts()` chooses MSI-X/MSI/legacy and sizes RX/TX/XDP channels; `efx_allocate_msix_channels()` models resource pressure; `efx_probe_eventq()` / `init/start/stop/fini/remove_eventq()` manage event queues; `efx_probe_channels()` / `remove_channels()` manage per-channel resources; `efx_realloc_channels()` resizes rings; `efx_poll()` runs NAPI and adaptive IRQ moderation.
- Dependencies: relies on PCI IRQ APIs, queue helpers from RX/TX common code, NIC eventq hooks, XDP queue mapping, and optional RFS acceleration.
- Integration role: this is the runtime datapath scheduler and queue topology manager used by probe, reset, ethtool ring resizing, and open/close flows.
- Risks: resource accounting for MSI-X, XDP queues, separate TX channels, and extra channels is subtle; channel reallocation temporarily swaps cloned channel objects and must preserve special channels like PTP; NAPI completion and IRQ moderation depend on correct ordering.
- Study notes: the key abstractions are `channel` as an event/NAPI context and `tx_queue`/`rx_queue` as DMA rings attached to it. Understanding `efx_set_xdp_channels()` helps explain queue numbering elsewhere.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_channels.h`
- Purpose: declarations for channel/interrupt/eventq/NAPI management and an inline helper for RX hardware-drop accounting.
- Key symbols: `efx_get_queue_stat_rx_hw_drops()` sums CRC, truncation, overlength, no-desc truncation, and bad-mport counters.
- Dependencies: expects `struct efx_nic` / `struct efx_channel` definitions from `net_driver.h`.
- Integration role: imported by core lifecycle code, ethtool ring resize code, and stats paths.
- Risks: the inline drop counter encodes what the driver considers “HW drops”; readers must not assume it matches firmware counters.
- Study notes: useful as an index into the larger `efx_channels.c` implementation.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_common.c`
- Purpose: shared core logic for MAC configuration, MTU/feature changes, monitor work, start/stop datapath, reset orchestration, PCI IO setup/teardown, representor attach/detach, and PCI error recovery.
- Key symbols: workqueue management (`efx_create_reset_workqueue()` etc.); MAC helpers (`efx_mac_reconfigure()`, `efx_set_mac_address()`, `efx_set_rx_mode()`); datapath control (`efx_start_all()`, `efx_stop_all()`, `efx_start_datapath()`); reset engine (`efx_reset_down()`, `efx_reset_up()`, `efx_reset()`, `efx_schedule_reset()`); IO setup (`efx_init_io()`, `efx_fini_io()`).
- Dependencies: central dependency hub for MCDI, channel control, PTP, filters, selftest, representors, PCI error handlers, and per-NIC callbacks.
- Integration role: provides the common operational semantics that `efx.c` invokes during probe/open/close/reset/PM.
- Risks: reset code is lock-heavy and stateful; EF100 is a special case that skips generic reset-down/up sequencing; feature and MTU changes stop and restart the full datapath; IO teardown intentionally avoids disabling the PCI device when VFs are assigned.
- Study notes: the reset path is the most important cross-cutting logic in the subset. Also note duplicated `debug` module param naming here and in `efx.c`; they are separate translation-unit statics.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_common.h`
- Purpose: declarations and small inlines for common driver lifecycle, reset, scheduling, MTU/features, and representor helpers.
- Key symbols: size constants for DMA/event queues; `EFX_ASSERT_RESET_SERIALISED`; `efx_check_disabled()`; `efx_schedule_channel()` / `efx_schedule_channel_irq()`.
- Dependencies: depends on common driver structs and optional MCDI logging configuration.
- Integration role: shared header for the operational core in `efx_common.c`.
- Risks: `EFX_ASSERT_RESET_SERIALISED` is advisory and RTNL-based; misuse outside the expected state machine will not be caught in non-debug builds.
- Study notes: the inline helpers here define several important concurrency assumptions used by the rest of the driver.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_devlink.c`
- Purpose: devlink integration for board/firmware info reporting, firmware flash updates, and EF100 devlink port registration for PF/VF representors.
- Key symbols: `efx_devlink_info_get()` aggregates board config, stored NVRAM versions, and running firmware versions; the `*_running_v2/v3/v4/v5()` helpers decode different `MC_CMD_GET_VERSION` output layouts; `efx_devlink_flash_update()` delegates to `efx_reflash_flash_firmware()`; under `CONFIG_SFC_SRIOV`, `efx_devlink_add_port()` registers PF/VF mports and supports VF MAC get/set via devlink port ops.
- Dependencies: uses devlink APIs, MCDI version/NVRAM helpers, EF100 MAE/mport metadata, RTC helpers for build dates, and reflash logic from `efx_reflash.c`.
- Integration role: `efx.c` creates/registers devlink during probe and tears it down during remove; EF100 representor code can attach devlink ports here.
- Risks: version parsing depends on varying MCDI output lengths and flags; devlink info intentionally suppresses per-call hard failures into a generic extack message; VF MAC devlink ops are only permitted on local VF mports.
- Study notes: read this together with `efx_reflash.c`; devlink in this driver is mostly management-plane plumbing around MCDI.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_devlink.h`
- Purpose: devlink public declarations and custom version-string keys.
- Key symbols: custom version labels like `EFX_DEVLINK_INFO_VERSION_FW_MGMT_SUC`, `EFX_DEVLINK_INFO_VERSION_FPGA_REV`, `EFX_DEVLINK_INFO_VERSION_SOC_*`; lifecycle helpers `efx_probe_devlink_and_lock()`, `efx_fini_devlink_and_unlock()`.
- Dependencies: includes `net_driver.h` and `<net/devlink.h>`.
- Integration role: lets probe/remove and EF100 representor code interact with devlink without pulling in implementation details.
- Risks: version key naming becomes userspace ABI once exposed via devlink info.
- Study notes: small header, but the string constants matter for management tooling compatibility.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_reflash.c`
- Purpose: firmware update implementation behind devlink flash, including image-format detection, header/CRC validation, NVRAM partition selection, erase/write chunking, and status reporting.
- Key symbols: parsers for three container formats: `efx_reflash_parse_reflash_header()`, `efx_reflash_parse_snic_header()`, `efx_reflash_parse_snic_bundle_header()`; `efx_reflash_parse_firmware_data()` scans the blob for the first valid outer container; `efx_reflash_erase_partition()` and `efx_reflash_write_partition()` chunk operations to respect MCDI limits; `efx_reflash_flash_firmware()` is the top-level devlink entry.
- Dependencies: uses firmware blobs, CRC32, devlink flash status APIs, format constants from `fw_formats.h`, and MCDI NVRAM RPC helpers.
- Integration role: invoked only from devlink flash update, but it depends on NIC capabilities (`BUNDLE_UPDATE`, `flash_auto_partition`, `mcdi_max_ver`) and NVRAM metadata exposed by firmware.
- Risks: parser stops at the first recognizable outer image even if that partition type is unsupported; write alignment and erase alignment rules are strict; failure after `update_start` must still call finish/abort; format support is intentionally narrow (`BOOTROM` and `BUNDLE` for reflash headers).
- Study notes: this file is effectively userspace-facing firmware ABI enforcement. The overflow checks and CRC handling are central; study those before the NVRAM write loop.

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_reflash.h`
- Purpose: public declaration for firmware flashing entry point.
- Key symbols: `efx_reflash_flash_firmware()`.
- Dependencies: includes `net_driver.h` and `<linux/firmware.h>`.
- Integration role: used by devlink flash support.
- Risks: interface is intentionally thin; all policy and validation live in the `.c`.
- Study notes: read only as a call boundary marker.

## `sources/bpf-next/drivers/net/ethernet/sfc/enum.h`
- Purpose: common driver enums and bitmask macros for loopback modes and reset types.
- Key symbols: `enum efx_loopback_mode` with internal/wireside grouping macros; `enum reset_type` encoding both reset methods and reset reasons, with `RESET_TYPE_MAX_METHOD` separating scope-ordered methods from later reason-only values.
- Dependencies: pure macro/enum header.
- Integration role: consumed across the driver for PHY loopback control and reset scheduling/reporting.
- Risks: reset enum ordering is semantically significant because `efx_reset()` clears pending bits based on method ordering; comments explicitly note `RESET_TYPE_MCDI_TIMEOUT` violates the hierarchy and must be handled specially.
- Study notes: understanding the reset enum ordering makes the bitmask logic in `efx_schedule_reset()` and `efx_reset()` much clearer.

## `sources/bpf-next/drivers/net/ethernet/sfc/ethtool.c`
- Purpose: ethtool operations for registers, IRQ coalescing, ring sizing, WoL, FEC stats, timestamps, RSS/filter ops, module EEPROM access, and other standard netdev tuning/reporting.
- Key symbols: `efx_ethtool_get/set_coalesce()` bridge ethtool settings to `efx_init_irq_moderation()`; `efx_ethtool_get/set_ringparam()` expose queue depths and trigger `efx_realloc_channels()`; `efx_ethtool_phys_id()` controls LED identification; `efx_ethtool_ops` is the full ops table.
- Dependencies: uses common driver helpers, ring/channel logic, selftest/filter support, and per-NIC callback hooks.
- Integration role: attached in `efx_register_netdev()` and forms the main runtime tuning interface for admins.
- Risks: coalescing semantics deliberately reinterpret some legacy ethtool fields for compatibility; ring resizing can trigger full channel reallocation and datapath restart; TX queue minimum is silently raised to `EFX_TXQ_MIN_ENT(efx)`.
- Study notes: this file is a good map of which controls are purely generic versus delegated to NIC-type callbacks.
