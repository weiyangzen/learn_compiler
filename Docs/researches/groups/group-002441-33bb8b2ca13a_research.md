## `sources/bpf-next/drivers/net/ethernet/cirrus/cs89x0.c`
- Purpose: full Linux netdev driver for Cirrus/Crystal CS8900/CS8920 ISA and platform variants, covering probe, EEPROM/config discovery, media selection, RX/TX paths, interrupt handling, optional ISA DMA, and module/platform registration.
- Important symbols/config: `struct net_local` is the per-device state hub; `ALLOW_DMA` gates ISA DMA code on `CONFIG_ISA_DMA_API`; `net_debug` drives `cs89_dbg`; `FORCE_*` flags and boot/module params (`cs89x0_dma`, `cs89x0_media`, `io`, `irq`, `dma`, `use_dma`, `dmasize`) override EEPROM defaults.
- Hardware access/integration: `readreg`/`writereg`, `readwords`/`writewords`, and `reset_chip` implement packet-page register access via `cs89x0.h` constants; `cs89x0_probe1()` validates chip signature, reads EEPROM/MAC/IRQ/media state, then registers `net_device_ops`; ISA glue is in `cs89x0_ioport_probe()` and optional built-in/module init, while platform glue uses DT compatibles `cirrus,cs8900`/`cirrus,cs8920`.
- Data path: `net_interrupt()` drains the chip ISQ until empty; `net_rx()` handles programmed-I/O receive; `net_send_packet()` writes a single queued frame and relies on TX completion interrupts to reopen the queue; `set_multicast_list()` toggles promiscuous/all-multicast acceptance by rewriting `PP_RxCTL`/`PP_RxCFG`.
- Media/DMA logic: `detect_tp`/`detect_aui`/`detect_bnc` and `send_test_pkt()` choose a usable medium from EEPROM/forced settings; DMA helpers configure ISA channels, circular DMA buffers, and buffer-event-driven `dma_rx()`.
- Risks/study notes: busy-wait loops on `jiffies` appear in EEPROM/media/test-packet paths; interrupt handler is intentionally unbounded until ISQ empties; open/close cleanup has several goto paths and mixed IRQ/DMA teardown; very legacy assumptions remain (ISA mappings, command-line overrides, EEPROM quirks), so behavior depends heavily on board wiring and hidden register semantics from the header.

## `sources/bpf-next/drivers/net/ethernet/cirrus/cs89x0.h`
- Purpose: hardware ABI header for CS89x0 packet-page registers, I/O ports, EEPROM layout, event bits, media flags, and ISA/DMA configuration values shared by multiple Cirrus drivers in this subset.
- Important symbols: register offsets such as `PP_*`, direct I/O ports like `RX_FRAME_PORT`/`ADD_PORT`/`DATA_PORT`, chip IDs `CS8900`/`CS8920`/`CS8920M`, event bits (`RX_OK`, `TX_OK`, `READY_FOR_TX_NOW`), media config bits (`A_CNF_*`), and EEPROM offsets like `START_EEPROM_DATA`, `ISA_CNF_OFFSET`, `IRQ_MAP_EEPROM_DATA`.
- Dependencies: consumed directly by `cs89x0.c` and `mac89x0.c`; constants encode both packet-page memory mode and ISA-style register-window access.
- Integration role: this file is the contract between driver logic and silicon layout; probe, interrupt decode, media detection, DMA enablement, and EEPROM parsing all rely on these symbolic offsets and masks.
- Risks/study notes: many names reflect vendor datasheet terminology and legacy bus assumptions; the header mixes multiple access models and chip generations in one namespace, so using the wrong register/mask for CS8900 vs CS8920 can silently misprogram hardware.

## `sources/bpf-next/drivers/net/ethernet/cirrus/ep93xx_eth.c`
- Purpose: platform driver for the EP93xx on-chip Ethernet MAC using descriptor rings, DMA-mapped packet buffers, NAPI RX polling, MII/MDIO management, and ethtool/netdev integration.
- Important symbols/config: fixed queue sizes `RX_QUEUE_ENTRIES=64`, `TX_QUEUE_ENTRIES=8`, register block definitions `REG_*`, descriptor/status layouts (`ep93xx_rdesc`, `ep93xx_tdesc`, `ep93xx_rstat`, `ep93xx_tstat`), and `struct ep93xx_priv` holding MMIO base, coherent descriptor memory, buffer arrays, locks, NAPI, and `mii_if_info`.
- Data/control flow: `ep93xx_start_hw()` resets MAC, programs descriptor/status ring base addresses, enables RX/TX DMA engines, writes MAC/max-frame/filter registers, and turns on interrupts; `ep93xx_irq()` schedules NAPI for RX and services TX completion; `ep93xx_poll()` drains RX via `ep93xx_rx()` and reenables interrupts when budget is not exhausted.
- Dependencies/integration: relies on platform resources, DT `phy-handle` with PHY `reg`, generic MII helpers (`generic_mii_ioctl`, `mii_ethtool_*`, `mii_link_ok`), coherent DMA APIs, and standard `net_device_ops`/`ethtool_ops`; probe reads factory MAC from MMIO offset `0x50`.
- Buffer model: descriptors are coherent, packet payload buffers are individually `kmalloc`+`dma_map_single`; RX copies from DMA buffers into fresh SKBs, TX copies SKB data into preallocated DMA buffers before enqueue.
- Risks/study notes: TX queue fullness is tracked by `tx_pending` with stop/wake semantics; RX path assumes one-buffer frames and logs critical errors for unexpected multi-buffer conditions; cleanup is sensitive because probe uses plain `ioremap`/`request_mem_region` rather than managed teardown for all resources.

## `sources/bpf-next/drivers/net/ethernet/cirrus/mac89x0.c`
- Purpose: stripped-down Macintosh/NuBus-specific CS89x0 driver for legacy Dayna/LC-style cards, reusing CS89x0 register definitions but removing most ISA/media-autodetect complexity.
- Important symbols/config: local `struct net_local` keeps only debug/message level, chip identity, RX mode/config, and send command tuning; `readreg_io`/`writereg_io` use NuBus slot I/O space, while `readreg`/`writereg` use shared-memory packet page access via `dev->mem_start`.
- Probe/integration: `mac89x0_device_probe()` hardcodes NuBus slot `0xE`, skips probing if a real NuBus function resource exists, verifies the CS8900 signature at ISA-like offset `DEFAULTIOBASE`, enables shared memory, reads chip revision and EEPROM MAC, derives IRQ via `SLOT2IRQ`, and registers a platform-style netdev.
- Data path: `net_open()` writes MAC/IRQ/setup registers, enables RX/TX/interrupts; `net_send_packet()` writes frame data directly into shared memory packet RAM; `net_interrupt()` drains ISQ events and updates stats; `net_rx()` copies from shared memory receive window into an SKB.
- Dependencies: depends on NuBus accessors (`nubus_readw/writew`), old Mac interrupt helpers, and `cs89x0.h`; no DMA or media-sense paths are present.
- Risks/study notes: probe logic is intentionally platform-specific and “brain-damaged ISA-like”; IRQ protection uses `local_irq_save` rather than fine-grained locking; receive allocation uses `alloc_skb(length, GFP_ATOMIC)` without extra headroom/alignment unlike newer drivers.

## `sources/bpf-next/drivers/net/ethernet/cisco/Kconfig`
- Purpose: top-level Cisco Ethernet vendor menu.
- Important symbols/config: `NET_VENDOR_CISCO` is a bool gated by `PCI`, defaults to `y`, and conditionally includes `drivers/net/ethernet/cisco/enic/Kconfig`.
- Integration role: purely build-time plumbing; selecting `N` hides Cisco subdriver questions without directly changing kernel behavior otherwise.
- Risks/study notes: no runtime logic; dependency on `PCI` means Cisco Ethernet support is entirely skipped on non-PCI builds.

## `sources/bpf-next/drivers/net/ethernet/cisco/Makefile`
- Purpose: build glue for Cisco Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_ENIC) += enic/` delegates all actual objects to the `enic` subdirectory.
- Integration role: couples Kconfig’s `CONFIG_ENIC` to recursive build inclusion.
- Risks/study notes: no logic beyond directory selection.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/Kconfig`
- Purpose: enables the Cisco VIC Ethernet NIC driver.
- Important symbols/config: `CONFIG_ENIC` is a `tristate`, depends on `PCI`, and selects `PAGE_POOL`, signaling that the runtime driver uses page-pool-backed RX buffer allocation.
- Integration role: single feature switch for the whole `enic` subtree.
- Risks/study notes: the `PAGE_POOL` select is important because `enic_main.c` allocates per-RQ page pools during open.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/Makefile`
- Purpose: object list for the ENIC driver.
- Important symbols/config: builds monolithic `enic.o` from `enic_main.o`, queue/intr/resource/vNIC helpers, ethtool/classifier code, and RX/TX specializations.
- Integration role: shows architectural split: main PCI/netdev logic plus `vnic_*` abstractions and ENIC-specific queue/resource glue.
- Risks/study notes: several referenced objects are outside this prompt, so visible files are only part of the runtime behavior.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/cq_desc.h`
- Purpose: base completion-queue descriptor ABI for Cisco vNIC hardware.
- Important symbols: `enum cq_desc_types`, `struct cq_desc` (16-byte generic CQ entry), and bit masks for descriptor type, color, queue number, and completed index extraction.
- Dependencies: included by `cq_enet_desc.h` and, indirectly, RX/TX CQ service code elsewhere in the ENIC tree.
- Integration role: defines the raw on-device completion format that higher-level queue code decodes.
- Risks/study notes: `type_specfic` is a raw byte array; consumers must cast according to CQ type and entry size, so type/size mismatches are a primary correctness hazard.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/cq_enet_desc.h`
- Purpose: Ethernet-specific completion descriptor layouts layered on top of the generic CQ descriptor format.
- Important symbols: `struct cq_enet_wq_desc`, receive completion layouts for 16/32/64-byte entries, capability macros `VNIC_RQ_CQ_ENTRY_SIZE_*`, and flag masks for SOP/EOP, RSS type, bytes written, VLAN strip state, checksum/FCoE interpretation, and packet metadata.
- Dependencies: includes `cq_desc.h`; used by ENIC RX completion logic and by code deciding extended CQ entry format (`enic_ext_cq()` is declared elsewhere).
- Integration role: supplies the bitfield contract for RX metadata delivery such as RSS hash, checksum validation, VLAN TCI, timestamps, and truncation.
- Risks/study notes: several fields are overloaded depending on mode/FCoE support; correct parsing depends on negotiated CQ entry size and patch level.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic.h`
- Purpose: central ENIC private header defining device identity constants, queue/resource limits, private state, statistics structures, interrupt numbering, VF/port-profile state, and helper inlines.
- Important symbols/config: `struct enic` aggregates PCI device, vNIC config, mapped BARs, queues (`enic_wq`, `enic_rq`, `vnic_cq`, `vnic_intr`), NAPI array, RSS key, VXLAN offload state, SR-IOV/admin-channel metadata, work/timer objects, and locks (`devcmd_lock`, `enic_api_lock`); subsystem device IDs drive media reporting in ethtool.
- Dependencies: pulls in many hidden `vnic_*` headers plus `page_pool`; directly shared across `enic_main.c`, `enic_dev.c`, `enic_ethtool.c`, classifier code, and port-profile code.
- Integration role: this is the ENIC internal API surface; queue mapping helpers (`enic_cq_rq`, `enic_cq_wq`, `enic_msix_*`) encode how RX/TX queues, CQs, and interrupt vectors are related.
- Risks/study notes: the structure is large and cross-cutting; lifetime/locking of fields like `enable_count`, `enic_api_busy`, `pp`, and per-queue stats depends on conventions enforced in multiple C files rather than encapsulation.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_api.c`
- Purpose: exports one serialized proxy helper for issuing devcmds on behalf of a VF index through a parent netdev.
- Important symbols: `enic_api_devcmd_proxy_by_index()` waits until `enic_api_busy` clears, then takes `devcmd_lock`, brackets `vnic_dev_cmd()` with `vnic_dev_cmd_proxy_by_index_start/end()`, and returns firmware command status.
- Dependencies: uses `struct enic` from `netdev_priv`, hidden vNIC command APIs, and is exported with `EXPORT_SYMBOL` for external in-kernel consumers.
- Integration role: bridges ENIC’s private locking/proxy model to other modules needing VF-oriented devcmd access.
- Risks/study notes: the busy wait on `enic_api_busy` is a spin loop with `cpu_relax()`; correctness depends on callers tolerating that wait and on `enic_set_api_busy()` in reset paths.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_api.h`
- Purpose: declaration header for the exported ENIC API proxy helper.
- Important symbols: prototype for `enic_api_devcmd_proxy_by_index()`.
- Dependencies: includes netdev and vNIC command headers so callers can pass `struct net_device *` and `enum vnic_devcmd_cmd`.
- Integration role: narrow external interface; no additional abstractions.
- Risks/study notes: the header exposes raw devcmd semantics rather than a higher-level typed API.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_clsf.c`
- Purpose: classifier/RFS acceleration support for ENIC, centered on IPv4 5-tuple filter programming and lifecycle management.
- Important symbols: `enic_addfltr_5t()` translates `flow_keys` into a hardware `struct filter`; `enic_delfltr()` removes filters; `enic_rfs_flw_tbl_init/free()` manage the software hash table; under `CONFIG_RFS_ACCEL`, `enic_rx_flow_steer()` installs/migrates per-flow steering and `enic_flow_may_expire()` periodically ages entries out.
- Dependencies: depends on hidden `vnic_dev_classifier()`/filter definitions, `flow_dissector`, RPS/RFS helpers, and the `enic_rfs_flw_tbl` embedded in `struct enic`.
- Integration role: ties kernel RFS requests to hardware steering, tracking filter IDs, desired RQ, and flow IDs in software.
- Risks/study notes: filter-space accounting via `rfs_h.free` is subtle and adjusted optimistically; update paths can briefly delete/readd hardware filters and may reorder traffic; `htbl_fltr_search()` is O(table size) across all buckets.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_clsf.h`
- Purpose: declarations and timer helpers for ENIC classifier/RFS support.
- Important symbols: `ENIC_CLSF_EXPIRE_COUNT`, filter/table function prototypes, and inline timer start/stop wrappers gated by `CONFIG_RFS_ACCEL`.
- Dependencies: depends on `enic.h` and `vnic_dev.h`.
- Integration role: lightweight interface used by main open/stop paths and ethtool RX classifier queries.
- Risks/study notes: when `CONFIG_RFS_ACCEL` is off, timer helpers become no-ops and RX flow steering entry points disappear.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_dev.c`
- Purpose: wrappers around firmware/vNIC devcmd operations with ENIC-specific locking, minor policy, and status translation.
- Important symbols: helpers for firmware info/stats dump, MAC/VLAN/filter programming, notify/hang hooks, ingress VLAN rewrite setup, enable/disable reference counting, and `enic_dev_status_to_errno()` mapping firmware status codes to Linux errno values.
- Dependencies: every helper serializes on `devcmd_lock` and delegates to hidden `vnic_dev_*` / `enic_add_vlan` / `enic_del_vlan` calls.
- Integration role: isolates `enic_main.c`, ethtool, and port-profile code from raw devcmd locking patterns.
- Risks/study notes: `enic_dev_enable()`/`enic_dev_disable()` maintain a software `enable_count`; imbalance across callers would desynchronize hardware state from expectations.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_dev.h`
- Purpose: declarations plus a macro wrapper for optionally proxying devcmd calls to a VF.
- Important symbols: `ENIC_DEVCMD_PROXY_BY_INDEX()` acquires `devcmd_lock`, checks `enic_is_valid_vf()`, and conditionally wraps a devcmd with `vnic_dev_cmd_proxy_by_index_start/end()`.
- Dependencies: relies on `enic_is_valid_vf()` from `enic_main.c` and raw vNIC APIs.
- Integration role: heavily used by port-profile code to address self vs VF uniformly.
- Risks/study notes: macro-based control flow obscures locking and error handling; callers must pass an lvalue `err` and understand that returned values may still need `enic_dev_status_to_errno()` translation.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_ethtool.c`
- Purpose: ethtool support for ENIC covering driver info, stats, queue/ring sizing, coalescing, RX classification queries, RSS key/hash settings, link settings, timestamp capability, and channel counts.
- Important symbols/config: stat descriptor tables (`enic_tx_stats`, `enic_rx_stats`, `enic_gen_stats`, per-RQ/WQ tables), subsystem-device-based media capability mapping in `enic_get_supp_adv_media_type()`, coalescing validation/state via `enic_rx_coal`, and RX classifier dump helpers (`enic_grxclsrlall`, `enic_grxclsrule`).
- Dependencies: uses `enic_dev_fw_info()`/`enic_dev_stats_dump()`, hidden vNIC intr/RSS capability helpers, classifier table state from `enic_clsf.c`, and queue/resource alloc/free helpers from files not shown.
- Integration role: the user-visible management surface for the ENIC driver; many settings feed back into runtime state in `struct enic`, especially coalescing timers, RSS key, and descriptor counts.
- Risks/study notes: `set_ringparam` tears down and reallocates vNIC resources, temporarily closing/reopening the device; supported link modes are derived from PCI subsystem IDs rather than runtime transceiver probing; `get_ts_info` only advertises software TX timestamping.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_main.c`
- Purpose: primary PCI/netdev implementation for Cisco VIC ENIC, including PCI probe/remove, interrupt mode selection, queue/NAPI orchestration, TX descriptor construction, RX/TX polling, link/MTU/notification handling, RSS/VXLAN setup, SR-IOV/dynamic-vNIC handling, and reset recovery.
- Important symbols/config: device IDs for PF/VF/dynamic variants; adaptive interrupt moderation tables (`mod_table`, `mod_range`); dual `net_device_ops` tables for normal vs dynamic/SR-IOV VF behavior; large `enic_probe()` and `enic_dev_init()` pipelines that wire PCI resources, vNIC registration, interrupt mode, queues, NAPI, work items, features, and registration.
- Data path/integration: `enic_hard_start_xmit()` selects WQ by queue mapping, linearizes overly fragmented non-TSO packets, then delegates to `enic_queue_wq_skb*()` helpers for checksum/TSO/encap/VLAN descriptor construction; polling paths call hidden `enic_wq_cq_service()`, `enic_rq_cq_service()`, and `vnic_rq_fill()`; interrupts are split across INTx/MSI/MSI-X models with dedicated notify/error handlers.
- Feature surface: supports RSS, per-queue NAPI, page-pool RX, checksum offload, TSO, VXLAN tunnel offload with port programming, VLAN filtering/rewrite, RFS acceleration, SR-IOV VF port-profile operations, and dynamic-vNIC MTU/MAC semantics.
- Control/recovery: periodic `notify_timer` and notify interrupts call `enic_notify_check()` to refresh message level, MTU, and carrier state; reset work (`enic_reset`, `enic_tx_hang_reset`) quiesces external API users via `enic_api_busy`, rebuilds vNIC resources, reapplies RSS/VLAN/CQ settings, and reopens the device.
- Risks/study notes: this file is the concurrency center, with multiple lock domains (`devcmd_lock`, per-WQ locks, RFS lock, RTNL, NAPI context); resource/error unwinding in probe/open/stop is deep; many essential operations delegate to hidden `vnic_*`, `enic_rq_*`, and `enic_wq_*` helpers, so this file is best studied alongside those implementations.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_pp.c`
- Purpose: ENIC port-profile management for dynamic vNICs and SR-IOV VFs, translating netlink VF/port operations into firmware provisioning commands.
- Important symbols: `enic_is_valid_pp_vf()` validates `PORT_SELF_VF` vs SR-IOV VFs; `enic_set_port_profile()` builds a `vic_provinfo` TLV payload containing profile name, MAC, UUIDs, and OS type; handler table `enic_pp_handlers[]` dispatches `PREASSOCIATE`, `PREASSOCIATE_RR`, `ASSOCIATE`, and `DISASSOCIATE`.
- Dependencies: uses `ENIC_PP_BY_INDEX`, VF-proxy devcmd macro, hidden `vic_provinfo_*` builders, `vnic_dev_init_prov2`, `vnic_dev_enable2`, `vnic_dev_deinit`, and MAC add/del commands.
- Integration role: backs `ndo_set_vf_port`, `ndo_get_vf_port`, and some MAC-setting flows in `enic_main.c`; software state lives in `struct enic_port_profile` entries in `enic->pp`.
- Risks/study notes: request processing is stateful and rollback-sensitive; `restore_pp` indicates whether previous profile state should be restored after failure; correctness depends on matching firmware async completion states with software profile bookkeeping.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_pp.h`
- Purpose: declarations and indexing macro for ENIC port-profile helpers.
- Important symbols: `ENIC_PP_BY_INDEX` resolves self vs VF profile storage after calling `enic_is_valid_pp_vf()`, plus prototypes for set/get request processing.
- Dependencies: coupled to `struct enic` and `struct enic_port_profile`.
- Integration role: shared header for `enic_main.c` and `enic_pp.c`.
- Risks/study notes: the macro hides control flow and assigns `pp = NULL` on failure, so callers must check the separate `err` path rather than relying on pointer state alone.
