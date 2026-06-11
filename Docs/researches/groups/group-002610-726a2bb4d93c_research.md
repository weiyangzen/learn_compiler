## `sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac.c`
Purpose: main PA Semi MAC netdev driver implementing PCI probe/remove, MAC/DMA register programming, RX/TX rings, NAPI, PHY hookup, ethtool integration, MTU changes, and interrupt/timer handling.

Important symbols/configuration: `translation_enabled()` gates DMA translation bits; `mac_to_intf()` resolves MAC PCI `devfn` to DMA interface index; `pasemi_mac_open()/close()` own runtime bring-up/teardown; `pasemi_mac_start_tx()` maps skb fragments and emits TX descriptors; `pasemi_mac_clean_rx()/clean_tx()` reclaim DMA completions; checksum offload splits between inline flags for small packets and auxiliary checksum rings via `pasemi_mac_queue_csdesc()` for larger packets; `PE_MIN_MTU/PE_MAX_MTU`, `LOCAL_SKB_ALIGN`, and ring sizes from the header shape buffer behavior.

Dependencies: Linux netdev/NAPI/PHY/PCI/DMA APIs, OpenFirmware device tree properties (`local-mac-address`, `phy-handle`), and PA Semi-specific helpers/register macros from `asm/pasemi_dma.h` and `pasemi_mac.h`. It also relies on `pasemi_mac_ethtool_ops` defined elsewhere.

Integration role: this is the concrete NIC implementation bound to PCI IDs `0xa005`/`0xa006`, exposing `net_device_ops` and coordinating three hardware blocks: MAC, DMA controller, and I/O bridge. Open/setup allocates channels/rings and binds interrupts; remove/unregister unwinds device ownership.

Risks: teardown looks fragile because `pasemi_mac_remove()` unconditionally frees `mac->tx->chan` and `mac->rx->chan` after `unregister_netdev()`, while `ndo_stop` already frees TX/RX resources; that suggests a potential double-free/use-after-free path if close ran. TX error cleanup on map failure uses `dma_unmap_single()` in a loop for all mapped entries even though fragment mappings were created with `skb_frag_dma_map()`/page semantics. `pasemi_mac_replenish_rx_ring()` does not null-check `netdev_alloc_skb()` before `skb_reserve()`. Multicast, large MTU, and multiqueue are explicitly incomplete in the TODO.

Study notes: descriptor accounting is unusual: RX completions consume 4 qwords per packet (`8BRES` layout), TX bookkeeping stores `nr_frags` in `ring_info[fill].dma`, and ring “pending” counts in ethtool are divided by 2 or 4 because software indices track 8-byte entries, not packets. The MTU path partially hot-swaps RX buffers without full close/open.

## `sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac.h`
Purpose: private soft-state and register definition header for the PA Semi MAC driver.

Important symbols/configuration: defines `RX_RING_SIZE`, `TX_RING_SIZE`, `CS_RING_SIZE`, `MAX_CS`, and core structs `pasemi_mac`, `pasemi_mac_{tx,rx,cs}ring`, `pasemi_mac_buffer`. Macros like `TX_DESC`, `RX_DESC`, `CS_DESC`, `RING_USED`, and `RING_AVAIL` encode ring indexing and wraparound assumptions. Register offsets and bitfields under `PAS_MAC_CFG_*` and `PAS_MAC_IPC_CHNL_*` are the ABI between driver and hardware.

Dependencies: requires `struct pasemi_dmachan` from PA Semi DMA headers plus Linux netdev, PHY, timer, and spinlock types.

Integration role: shared contract for `pasemi_mac.c` and `pasemi_mac_ethtool.c`; it centralizes ring layout and MMIO bit definitions that are critical to descriptor programming correctness.

Risks: `RING_AVAIL(ring)` expects a pointer-like argument (`ring->size`) while `RING_USED` expects a pointer too; callers must match that style exactly. `tx_irq_name[10]`/`rx_irq_name[10]` are tight buffers for `"eth%d tx"`-style names.

Study notes: ring sizes are powers of two by design, enabling mask-based wraparound. `pasemi_mac_buffer` doubles as RX skb metadata and TX DMA pointer storage, including overloading `dma` with fragment count in TX cleanup paths.

## `sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac_ethtool.c`
Purpose: ethtool hooks for PA Semi MAC statistics, ring reporting, and message-level control.

Important symbols/configuration: `ethtool_stats_keys[]` defines 33 exported stat names; `pasemi_mac_get_ethtool_stats()` reads RX drop count from DMA status and 32 MAC RMON counters; `pasemi_mac_ethtool_get_ringparam()` converts internal descriptor-entry counts into packet-oriented pending counts.

Dependencies: Linux ethtool core plus PA Semi DMA/MMIO accessors and `pasemi_mac.h`.

Integration role: plugs into `dev->ethtool_ops` from probe, exposing driver observability and PHY-managed link ksettings via generic PHY helpers.

Risks: `get_ringparam` dereferences `mac->tx` and `mac->rx` directly, so ethtool behavior depends on rings existing when queried. Stats coverage is fixed to visible RMON layout; no explicit synchronization is done around live register reads.

Study notes: RMON index order in `ethtool_stats_keys[]` matches the `for (i = 0; i < 32; i++)` register walk, so any hardware register reshuffle would silently corrupt stat labeling.

## `sources/bpf-next/drivers/net/ethernet/pensando/Kconfig`
Purpose: build-time configuration entry point for Pensando Ethernet drivers.

Important symbols/configuration: `NET_VENDOR_PENSANDO` gates the vendor subtree; `IONIC` is a tristate depending on `64BIT && PCI` and `PTP_1588_CLOCK_OPTIONAL`, and selects `NET_DEVLINK`, `DIMLIB`, `PAGE_POOL`, and `AUXILIARY_BUS`.

Dependencies: Kconfig symbols for PCI, PTP, devlink, DIM, page_pool, and auxiliary bus support.

Integration role: controls whether the `pensando/ionic` driver is built and ensures required subsystems are pulled in.

Risks: the `64BIT` hard dependency excludes 32-bit builds entirely; optional PTP support changes object composition in the sub-Makefile.

Study notes: the help text points to `Documentation/networking/device_drivers/ethernet/pensando/ionic.rst`, but that file is not part of this prompt, so behavior must be inferred only from code here.

## `sources/bpf-next/drivers/net/ethernet/pensando/Makefile`
Purpose: vendor-level build hook.

Important symbols/configuration: `obj-$(CONFIG_IONIC) += ionic/` delegates compilation to the `ionic` subdirectory when the Kconfig symbol is enabled.

Dependencies: standard kernel kbuild.

Integration role: minimal bridge between vendor Kconfig and the actual driver objects.

Risks: none visible beyond normal kbuild coupling.

Study notes: this file confirms `IONIC` is the only driver in this vendor subtree within the provided subset.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/Makefile`
Purpose: object list for the `ionic` kernel module.

Important symbols/configuration: `ionic-y` includes main/bus/devlink/dev/debugfs/lif/filter/ethtool/txrx/stats/fw/aux objects; `ionic-$(CONFIG_PTP_1588_CLOCK)` conditionally adds `ionic_phc.o`.

Dependencies: `CONFIG_IONIC` and optional `CONFIG_PTP_1588_CLOCK`.

Integration role: defines module composition and shows which subsystems are part of the baseline driver versus PTP-specific extension.

Risks: visible source subset is incomplete relative to the object list (`ionic_main.c`, `ionic_lif.c`, etc. are referenced but not shown), so many declarations in headers are consumed elsewhere.

Study notes: `ionic_aux.o` and `ionic_fw.o` are now part of the base module, indicating RDMA auxiliary-device support and devlink flash support are not optional features.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic.h`
Purpose: top-level shared driver header for the ionic device instance and cross-module APIs.

Important symbols/configuration: `struct ionic` owns PCI/device handles, devlink port, embedded `ionic_dev`, workqueue, LIF pointer, queue-count limits, interrupt bitmap/affinity masks, SR-IOV VF state, and watchdog timer. `struct ionic_vf` stores per-VF admin state plus DMA-mapped stats. Macros define driver names, PCI IDs, command timeout, and PHC constants.

Dependencies: includes `ionic_if.h`, `ionic_dev.h`, and `ionic_devlink.h`; relies on types from PCI, devlink, DMA, timers, and workqueues.

Integration role: central state carrier passed across PCI bus, devlink, LIF, devcmd, FW, and auxbus code.

Risks: locking is distributed (`dev_cmd_lock`, `vf_op_lock`), so correctness depends on external callers respecting ownership. Only one `lif` pointer is stored here, so multi-LIF device support is not visible in this subset despite `ident.dev.nlifs` existing.

Study notes: `ionic_adminq_*`, `ionic_dev_cmd_*`, and setup/reset helpers form the driver’s internal control-plane API surface; these prototypes are the map for tracing initialization flow across files.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_api.h`
Purpose: exported internal API header for other kernel consumers or sibling modules, especially around auxiliary/RDMA integration.

Important symbols/configuration: `struct ionic_aux_dev`, `struct ionic_admin_ctx`, `struct ionic_intr_info`, and APIs like `ionic_adminq_post_wait()`, `ionic_error_to_errno()`, interrupt reservation, CMB allocation, and `ionic_request_rdma_reset()`.

Dependencies: auxiliary bus, `ionic_if.h`, `ionic_regs.h`, and forward knowledge of `struct ionic_lif`.

Integration role: exposes a narrower, more stable interface than the full private driver headers, including functions exported in `NET_IONIC` namespace from `ionic_aux.c` and `ionic_dev.c`.

Risks: comments promise asynchronous/reset semantics that must stay aligned with implementation elsewhere. Interrupt affinity storage is pointer-based (`cpumask_var_t *affinity_mask`), so lifetime must be managed carefully by unseen code.

Study notes: this header is the best clue that the Ethernet driver is intended to cooperate with an RDMA auxiliary driver via shared LIF resources and CMB/interrupt allocation.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_aux.c`
Purpose: auxiliary bus registration for exposing RDMA-capable LIFs as auxiliary devices, plus an exported RDMA reset request.

Important symbols/configuration: `aux_ida` allocates unique auxiliary IDs; `ionic_auxbus_register()` only instantiates a `"rdma"` auxiliary device when `IONIC_LIF_CAP_RDMA` is set in `lif.capabilities`; `ionic_request_rdma_reset()` sends `IONIC_CMD_RDMA_RESET_LIF` under `dev_cmd_lock`.

Dependencies: Linux auxiliary bus and IDA APIs, plus `ionic_lif.h`, `ionic_aux.h`, and devcmd helpers.

Integration role: bridges the Ethernet LIF into another driver stack without embedding RDMA logic in the main netdev path. `lif->ionic_adev` becomes the handoff point.

Risks: unregister uses `lif->adev_lock`; registration does not hold that lock while assigning `lif->ionic_adev`, so concurrent teardown expectations depend on unseen callers. Reset request is fire-and-wait but only logs via `pr_warn()` on error, with no propagation to callers.

Study notes: release callback frees both the ID and container allocation, so `auxiliary_device_uninit()` is essential for lifecycle completion.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_aux.h`
Purpose: minimal declaration header for auxiliary bus registration helpers.

Important symbols/configuration: `ionic_auxbus_register()` and `ionic_auxbus_unregister()`.

Dependencies: `struct ionic_lif` from other headers.

Integration role: keeps auxbus hooks optional and separable from core netdev code.

Risks: none visible; it is intentionally thin.

Study notes: presence of only register/unregister declarations reinforces that reset and resource-sharing APIs are published through `ionic_api.h`, not this local header.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_bus.h`
Purpose: bus-abstraction header for device/IRQ operations.

Important symbols/configuration: IRQ vector allocation/free, driver registration, bus-info string, and doorbell page mapping APIs.

Dependencies: `struct ionic`.

Integration role: lets the rest of the driver call bus-neutral helpers, though the only provided implementation is PCI in `ionic_bus_pci.c`.

Risks: abstraction is thin; most users still know they are on PCI through fields in `struct ionic`.

Study notes: `ionic_bus_map_dbpage()`/`unmap_dbpage()` are notable because doorbell pages are mapped on demand rather than permanently.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_bus_pci.c`
Purpose: PCI transport implementation for ionic, including probe/remove, BAR mapping, SR-IOV VF bookkeeping, error recovery, and bus-specific IRQ/dbpage helpers.

Important symbols/configuration: `ionic_id_table` matches PF/VF PCI IDs; `ionic_setup_one()` sequences PCI enable, BAR mapping, `ionic_setup()`, identify/init, CMB discovery, and port init; `ionic_probe()` allocates devlink-backed `struct ionic`, sets DMA mask, allocates/initializes a LIF, registers devlink/netdev, auxbus, watchdog, and doorbell checks; `ionic_sriov_configure()` and `ionic_vf_{alloc,dealloc}` manage VF stats DMA and SR-IOV state; reset/error hooks use `reset_prepare/reset_done` and `pci_error_detected`.

Dependencies: PCI core, devlink, auxbus, debugfs, LIF helpers, and many core driver helpers declared in unseen files.

Integration role: this is the platform entry point registered by `ionic_bus_register_driver()` and the owner of full device lifecycle under PCI.

Risks: `ionic_map_bars()` only permanently maps BAR0; later code assumes doorbells can be accessed through mapped pages or dynamic mappings, so any mismatch in unseen setup is critical. VF stats configuration ignores failures from older firmware by design, which can silently degrade observability. Recovery paths are complex and stateful (`FW_RESET`, `FW_STOPPING`, queue lock, auxbus unregister), making ordering bugs plausible.

Study notes: `ionic_clear_pci()` centralizes BAR/dev pointer teardown; follow that with `ionic_dev_teardown()` and debugfs deletion when studying failure unwinds. `CONFIG_PPC64` special-cases MSI addressability.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_debugfs.c`
Purpose: debugfs instrumentation for device identity, queue/CQ internals, interrupt registers, notify status, and RX filter tables.

Important symbols/configuration: `ionic_debugfs_create()/destroy()` own the top-level `ionic/` directory; `ionic_debugfs_add_dev()/add_ident()/add_sizes()/add_lif()/add_qcq()` populate per-device and per-LIF trees; `lif_filters_show()` dumps installed RX filters by type and state.

Dependencies: `CONFIG_DEBUG_FS`, debugfs/seq_file helpers, and internal queue/LIF/filter structs from other ionic headers.

Integration role: optional operator/developer observability for live queue descriptors, MMIO interrupt registers, and filter state, used during bring-up and debug but not required for function.

Risks: descriptor blobs expose raw live DMA rings via debugfs, which is powerful for debugging but sensitive. Some allocations use `devm_kzalloc()` for blob wrappers tied to device lifetime, while debugfs entries can be removed earlier; that is fine but worth noting. No explicit locking protects most live numeric fields displayed.

Study notes: `intr_ctrl_regset->base = &idev->intr_ctrl[intr->index]` shows interrupt control registers are laid out per-vector in BAR0. Notifyblock files reflect DMA-updated status memory rather than active admin commands.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_debugfs.h`
Purpose: declaration and stub header for ionic debugfs support.

Important symbols/configuration: full function declarations under `CONFIG_DEBUG_FS`, and no-op inline stubs otherwise.

Dependencies: debugfs core and forward declarations for `struct ionic`, `ionic_lif`, `ionic_qcq`.

Integration role: lets the rest of the driver call debugfs hooks unconditionally without preprocessor clutter.

Risks: none visible; standard kernel pattern.

Study notes: the stubbed interface is important for reading call sites, because debugfs operations disappear entirely in non-debug builds.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_dev.c`
Purpose: low-level device control plane: watchdog/heartbeat logic, workqueue-based doorbell workaround, BAR/register setup, CMB discovery/allocation, devcmd helpers, and generic queue/CQ primitives.

Important symbols/configuration: `ionic_watchdog_cb()` periodically checks firmware heartbeat and queues deferred RX-mode/LIF-reset work; `ionic_doorbell_wa()` enables a polling workaround for certain ASIC types; `ionic_map_disc_cmb()` and `ionic_map_classic_cmb()` discover controller memory buffer layout; `ionic_dev_setup()/teardown()` map register blocks and initialize device-side state; `ionic_dev_cmd_*` helpers build 64-byte firmware commands; `ionic_get_cmb()/put_cmb()` manage shared CMB page regions; `ionic_cq_service()` and `ionic_q_post()` are core queue mechanics.

Dependencies: MMIO accessors, bitmap APIs, workqueues, timers, and many hardware-format types/macros from `ionic_if.h`/`ionic_regs.h`. It also relies on deferred-work and link-status helpers declared in unseen LIF code.

Integration role: this file is the hardware-facing substrate beneath probe, ethtool, devlink flash, and queue datapaths. Most other modules call into it for devcmd submission or queue bookkeeping.

Risks: firmware liveness tracking is stateful and concurrent, using atomic compare/exchange plus deferred work; mistakes in flag transitions could wedge reset handling. CMB discovery trusts firmware-provided layout after bounds checks but only meaningfully processes regions matching entry 0’s length. `ionic_get_cmb()` clears memory via repeated `ioremap_wc()` per page, which is expensive and failure-prone mid-allocation. `ionic_q_post()` only advances `head_idx`; producer-side space checks must happen elsewhere.

Study notes: the `static_assert`s in `ionic_dev.h` are enforced against the command/completion structs used here, so this file is a key ABI boundary. The watchdog is both health monitor and deferred-control trigger, not just a liveness log.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_dev.h`
Purpose: private device/queue ABI header defining queue, CQ, buffer, and device-side state plus many limits and static layout assertions.

Important symbols/configuration: descriptor/ring limits (`IONIC_MAX_TX_DESC`, `IONIC_DEF_TXRX_DESC`, deadlines, expdb stride constants), `struct ionic_dev_bar`, `struct ionic_dev`, `struct ionic_queue`, `struct ionic_cq`, TX/RX/admin descriptor info structs, and inline helpers `ionic_intr_init()`, `ionic_q_space_avail()`, `ionic_q_has_space()`.

Dependencies: Linux atomic/mutex/workqueue/skbuff/BPF types plus protocol/layout types from `ionic_if.h`, `ionic_regs.h`, and `ionic_api.h`.

Integration role: core private header shared across essentially all ionic modules. It captures software representations of MMIO state, DMA rings, queue/CQ metadata, CMB addresses, and exported low-level APIs.

Risks: many fields are performance-sensitive and `____cacheline_aligned_in_smp`; careless edits could affect datapath layout. Queue unions overlay several descriptor-pointer types, so type misuse is easy. The compile-time `static_assert`s are critical ABI guards; breaking them would invalidate firmware/hardware expectations.

Study notes: `IONIC_XDP_MAX_LINEAR_MTU` and XDP-related fields show the driver is designed for XDP integration even though the actual XDP logic is outside this prompt. `cmb_*` fields mirror the discovery logic in `ionic_dev.c`.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_devlink.c`
Purpose: devlink integration for firmware flashing and device identity reporting.

Important symbols/configuration: `ionic_dl_flash_update()` forwards devlink flash requests to `ionic_firmware_update()`. `ionic_dl_info_get()` publishes running FW version plus ASIC ID/rev and serial number from `idev.dev_info`. `ionic_devlink_alloc()/free()/register()/unregister()` wrap devlink object lifecycle and create a physical port.

Dependencies: devlink core, `ionic_devlink.h`, `ionic_lif.h`, and firmware-update helper from `ionic_fw.c`.

Integration role: exposes management-plane capabilities beyond netdev/ioctl space and binds the netdevice to a devlink port via `SET_NETDEV_DEVLINK_PORT()`.

Risks: `ionic_devlink_register()` calls `devlink_port_register()` before `devlink_register()`; that is a normal pattern but means partial registration unwind matters. Info strings depend on `ionic_init_devinfo()` having populated `dev_info` earlier.

Study notes: all devlink state lives inside the devlink-private `struct ionic`, so probe begins with `ionic_devlink_alloc()` rather than a plain `kzalloc`.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_devlink.h`
Purpose: declaration header for devlink helpers and firmware update entry point.

Important symbols/configuration: prototypes for `ionic_firmware_update()` and devlink allocation/registration helpers.

Dependencies: `struct ionic_lif`, `struct firmware`, `struct netlink_ext_ack`, and `struct ionic`.

Integration role: shared boundary between `ionic_bus_pci.c`, `ionic_devlink.c`, and `ionic_fw.c`.

Risks: none visible.

Study notes: `ionic_firmware_update()` is intentionally exposed at the header level because devlink flash ops are separate from the firmware implementation file.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_ethtool.c`
Purpose: large ethtool implementation covering stats, regs dump, link/media reporting, pause/FEC/autoneg configuration, interrupt coalescing, ring/channel reconfiguration, RSS, tunables, module EEPROM reads, timestamp capabilities, and nway reset.

Important symbols/configuration: stats are sourced via `ionic_stats_groups`; `ionic_get_link_ksettings()` decodes transceiver PIDs/PHY types from DMA-updated `port_info`; `ionic_set_coalesce()` translates microseconds to hardware interrupt-coalesce units and toggles DIM flags; `ionic_validate_cmb_config()` and `ionic_cmb_rings_toggle()` control TX/RX push rings in controller memory; `ionic_set_ringparam()` and `ionic_set_channels()` may live-reconfigure queues via `ionic_reconfigure_queues()`; `ionic_get/set_rxfh()` expose RSS table/key; `ionic_get_ts_info()` reflects hardware timestamp capability bits; `ionic_nway_reset()` flaps admin port state.

Dependencies: ethtool core, SFP definitions, port identity/status structs from unseen headers, queue/LIF management from unseen code, stats groups from `ionic_stats.h`, and devcmd helpers.

Integration role: primary user-facing management API for runtime tuning and introspection of an ionic netdevice.

Risks: many setters refuse operation during `FW_RESET`, but otherwise perform live queue or port reconfiguration, so error unwinds matter. `ionic_get_module_eeprom_by_page()` only supports bank 0 and selected pages, and page 1/2/17 paths index with `offset - 128`, so callers must provide offsets consistent with ethtool page semantics. CMB validation compares required pages against BAR length, not against currently available bitmap state.

Study notes: the file is a good map of device capabilities surfaced to userspace. Media support is entirely table-driven from transceiver PIDs visible in `port_info`, not by querying hardware live per request.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_ethtool.h`
Purpose: one-function declaration header for binding ethtool ops.

Important symbols/configuration: `ionic_ethtool_set_ops(struct net_device *netdev)`.

Dependencies: netdevice and the implementation file.

Integration role: allows the LIF/netdev setup code in unseen files to install the ethtool operations without including the full implementation.

Risks: none visible.

Study notes: the thin interface suggests all ethtool functionality is encapsulated behind one setup call.

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_fw.c`
Purpose: devlink-driven firmware download/install/activate flow over device commands.

Important symbols/configuration: long timeouts (`IONIC_FW_INSTALL_TIMEOUT` = 25 minutes, `IONIC_FW_SELECT_TIMEOUT` = 30s) reflect worst-case CPLD update behavior. `ionic_dev_cmd_firmware_download()/install()/activate()` build firmware control commands. `ionic_firmware_update()` chunks the image through `idev->dev_cmd_regs->data`, reports progress via `devlink_flash_update_*_notify()`, waits for install/activate status with `ionic_fw_status_long_wait()`, and uses the completion’s returned `fw_slot` for activation.

Dependencies: firmware loader, devlink, netdev logging, MMIO memcpy helpers, and generic devcmd wait/comp helpers.

Integration role: backend for `devlink flash update`, turning a firmware blob into a staged download plus asynchronous install/select sequence.

Risks: the staging buffer is limited to `sizeof(dev_cmd_regs->data)`, so correctness depends on chunking and firmware offset handling. Long waits poll with repeated devcmds and `msleep(20)`, which is simple but blocks the management path for a long time. Errors propagate to extack strings, but partial install state after failure is device/firmware dependent and not addressed here.

Study notes: this path assumes `dev_cmd_regs` is MMIO-accessible throughout the update. The progress notifier interval is `fw->size / 32`, so very small images may generate sparse status updates.
