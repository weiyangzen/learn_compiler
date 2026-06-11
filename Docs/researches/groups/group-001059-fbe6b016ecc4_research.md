## `sources/bpf-next/drivers/bcma/driver_pci.c`
Purpose: core PCIe helper/bring-up code for BCMA PCI cores in client or host context, plus MDIO-based SERDES access and low-power tweaks.

Important symbols/configuration: `bcma_pcie_read`/`bcma_pcie_write` do indirect PCIe register access; `bcma_pcie_mdio_{read,write,set_phy,writeread}` drive SERDES MDIO with revision split at `core->id.rev >= 10`; `bcma_core_pci_early_init`, `bcma_core_pci_init`, `bcma_core_pci_power_save`, `bcma_core_pci_{up,down}` are the public lifecycle hooks.

Dependencies/integration: depends on `pcicore_read*/write*`, `bcma_core_pci_is_in_hostmode`, and many `BCMA_CORE_PCI_*` register definitions from headers; `main.c` wires this into bus registration, and `host_pci.c` calls the exported runtime helpers.

Risks: revision-specific magic values and polling loops have no hard failure reporting; MDIO timeouts silently return partial/default values; `setup_done` is checked but never set in this file, so completion state must be handled elsewhere.

Study notes: the file is split into R/W ops, early init, workarounds, init, and runtime power management; host mode exits early from some client-side fixups.

## `sources/bpf-next/drivers/bcma/driver_pci_host.c`
Purpose: BCMA PCI core support when the core is acting as a PCIe root complex/host bridge on SoCs.

Important symbols/configuration: `bcma_core_pci_is_in_hostmode` probes host mode on specific chip families; `bcma_extpci_{read,write}_config` implement config-space access for internal bridge device 0 and external downstream devices; `bcma_core_pci_hostmode_init` sets windows/resources, resets RC, enables CRS, configures payload/read request sizes, and registers a MIPS PCI controller. PCI fixups and exported platform hooks are `bcma_core_pci_fixup_*`, `bcma_core_pci_plat_dev_init`, `bcma_core_pci_pcibios_map_irq`.

Dependencies/integration: uses Linux PCI core, MIPS-specific `get_dbe` bus probing, `ioremap`/`iounmap`, `register_pci_controller`, and BCMA chip IDs/resource constants. `driver_pci.c` dispatches here when `hostmode` is true.

Risks: strongly architecture-specific despite generic-looking interfaces; external config accesses transiently `ioremap` a word-sized MMIO window per transaction; capability walking reads `PCI_STATUS` as `u8`, which is unusual and worth checking carefully; chip-specific window setup branches are easy to regress.

Study notes: device 0 is the local bridge with special direct/indirect paths; devices `>=1` use translated config windows. The CRS path is notable because it actively polls vendor IDs after reset.

## `sources/bpf-next/drivers/bcma/driver_pcie2.c`
Purpose: init/runtime support for newer BCMA PCIe Gen2 cores.

Important symbols/configuration: `bcma_core_pcie2_cfg_write` is the indirect config writer; init is centered in `bcma_core_pcie2_init`; revision/chip workarounds include `bcma_core_pcie2_war_delay_perst_enab`, `bcma_core_pcie2_hw_ltr_war`, `pciedev_crwlpciegen2*`, and `pciedev_reg_pm_clk_period`. Runtime `bcma_core_pcie2_up` sets PCIe MRRS via `pcie_set_readrq`.

Dependencies/integration: depends on `pcie2_read32/write32/set32`, PMU clock query `bcma_pmu_get_alp_clock`, host PCI device `bus->host_pci`, and chip/revision constants. `main.c` initializes this when `BCMA_CORE_PCIE2` unit 0 exists; `host_pci.c` calls `bcma_core_pcie2_up` on resume/up.

Risks: several TODO/disabled workaround blocks mean the implementation is incomplete by design; register programming uses hard-coded offsets/values; behavior is heavily gated by chip IDs and narrow revision ranges.

Study notes: this file is mostly workaround programming, not generic PCIe enumeration. `reqsize` selection is the main persistent runtime state.

## `sources/bpf-next/drivers/bcma/host_pci.c`
Purpose: BCMA bus host adapter for a BCMA device exposed over conventional PCIe.

Important symbols/configuration: window switching is handled by `bcma_host_pci_switch_core` and `bcma_host_pci_provide_access_to_core`; `bcma_host_pci_ops` supplies per-core read/write/block/wrapper accessors; probe/remove are `bcma_host_pci_probe`/`bcma_host_pci_remove`; exported runtime hooks are `bcma_host_pci_{up,down,irq_ctl}`. Device IDs are enumerated in `bcma_pci_bridge_tbl`.

Dependencies/integration: uses PCI enable/request/iomap APIs, `bcma_init_bus`, `bcma_bus_scan`, `bcma_bus_register`, and the PCIe-vs-PCIe2 decision from scan results. `main.c` registers this driver when `CONFIG_BCMA_HOST_PCI` is enabled.

Risks: BAR window switching means register access correctness depends on `mapped_core` discipline; scan-before-register ordering matters because `host_is_pcie2` is inferred from discovered cores; probe has multiple cleanup paths and assumes PCIe only.

Study notes: special fixed windows are used for chipcommon/PCIe cores to avoid unnecessary BAR retargeting; suspend clears `mapped_core` to force a safe remap on resume.

## `sources/bpf-next/drivers/bcma/host_soc.c`
Purpose: BCMA host adapter for SoC-integrated BCMA buses.

Important symbols/configuration: `bcma_host_soc_ops` is a direct MMIO accessor table using `readb/readw/readl` and wrapper-space `aread32/awrite32`; early SoC init is split between `bcma_host_soc_register` and `bcma_host_soc_init`; OF platform support is in `bcma_host_soc_probe/remove` and `bcma_host_soc_of_match`.

Dependencies/integration: depends on direct per-core `io_addr`/`io_wrap` mappings created by scanning, `bcma_bus_early_register`/`bcma_bus_register`, and device tree helpers like `of_iomap`.

Risks: block I/O helpers use raw accessors and manual loops, so alignment/count assumptions matter; wrapper access warns and returns dummy values if wrapper mapping is absent; there are two SoC entry paths (plain `bcma_soc` and OF platform) that must stay behaviorally aligned.

Study notes: unlike PCI host mode, SoC access does not retarget a shared window; each discovered core gets its own mapped base in `scan.c`.

## `sources/bpf-next/drivers/bcma/main.c`
Purpose: bus core for BCMA device discovery, registration, driver matching, lifecycle, and PM orchestration.

Important symbols/configuration: defines `bcma_bus_type`, per-core sysfs attrs, `bcma_find_core_unit`, `bcma_wait_value`, `bcma_prepare_core`, `bcma_init_bus`, `bcma_bus_register`, `bcma_bus_unregister`, `bcma_bus_early_register`, PM hooks, and BCMA driver registration wrappers.

Dependencies/integration: coordinates `scan.c`, `sprom.c`, chipcommon/MIPS/PCIe init helpers, GPIO/watchdog registration, OF IRQ parsing, and host backends from `host_pci.c`/`host_soc.c`.

Risks: registration order is critical: scan, early chipcommon, early PCIe, early flash-capable cores, SPROM, then full core init; `bcma_unregister_cores` mutates the core list in two passes, so misuse elsewhere would be dangerous; resume only explicitly reinitializes chipcommon before child-driver resumes.

Study notes: the file separates “internally handled” cores from child devices exposed on the BCMA bus. PCI and SoC hosts get different IRQ routing behavior in `bcma_core_irq`.

## `sources/bpf-next/drivers/bcma/scan.c`
Purpose: EROM scanner that discovers BCMA cores, decodes their IDs/ports/wrappers, maps SoC MMIO, and builds `bcma_bus->cores`.

Important symbols/configuration: device-name tables for logging; low-level EROM parsers (`bcma_erom_get_*`, `bcma_erom_is_*`, `bcma_erom_skip_component`); `bcma_get_next_core`; `bcma_detect_chip`; `bcma_bus_scan`.

Dependencies/integration: uses `scan.h` bitfield definitions, host-specific window switching via `bcma_scan_switch_core`, and `bcma_prepare_core` from `main.c`. On SoC hosts it `ioremap`s per-core `io_addr`/`io_wrap`.

Risks: parser is format-sensitive and uses many sentinel-style return codes (`-ENODEV`, `-ENXIO`, `-ESPIPE`); only a bounded EROM window is scanned; the SoC cleanup path calls `iounmap(eromptr)` after `eromptr` has advanced, which is worth auditing.

Study notes: duplicate core IDs are assigned increasing `core_unit` values by searching the list in reverse; wrappers are optional only for a small allowlist of cores.

## `sources/bpf-next/drivers/bcma/scan.h`
Purpose: bitfield and base-address definitions for BCMA EROM scanning.

Important symbols/configuration: `BCMA_ADDR_BASE`, `BCMA_WRAP_BASE`, `SCAN_ER_*` entry tags, CIA/CIB field masks/shifts, address descriptor types/ports/sizes, and size descriptor masks.

Dependencies/integration: consumed directly by `scan.c` to parse component and address descriptors.

Risks: parsing correctness depends entirely on these masks/shifts; changing them would affect core discovery and MMIO mapping.

Study notes: `SCAN_ADDR_TYPE_{SLAVE,BRIDGE,SWRAP,MWRAP}` and the AG32/SZD cases explain most of `scan.c`’s control flow.

## `sources/bpf-next/drivers/bcma/sprom.c`
Purpose: retrieve, validate, and decode BCMA SPROM or fallback platform-provided calibration/configuration data.

Important symbols/configuration: fallback registration via `bcma_arch_register_fallback_sprom`; CRC helpers `bcma_crc8`, `bcma_sprom_crc`, `bcma_sprom_check_crc`; availability/offset checks `bcma_sprom_ext_available`, `bcma_sprom_onchip_available`, `bcma_sprom_onchip_offset`; parser `bcma_sprom_extract_r8`; top-level `bcma_sprom_get`.

Dependencies/integration: reads through chipcommon registers, uses `ssb_sprom` layout constants from included headers, and is invoked from `main.c` before full core init.

Risks: only SPROM revisions 8–11 are accepted; parser is macro-heavy and tightly coupled to SSB layout constants; fallback behavior can mask bad hardware reads if platform code supplies data.

Study notes: external SPROM has priority over OTP; BCM4331/43431 temporarily toggle external PA lines around the SPROM read.

## `sources/bpf-next/drivers/block/Kconfig`
Purpose: top-level block-driver configuration menu.

Important symbols/configuration: `menuconfig BLK_DEV` gates the subtree; sources sub-Kconfigs for many drivers (`null_blk`, `rnull`, `mtip32xx`, `zram`, `drbd`, `rnbd`, etc.); relevant options in this subset include `ATA_OVER_ETH`, `AMIGA_FLOPPY`, and legacy block features like loop/RAM/NBD/ublk.

Dependencies/integration: controls which objects in `drivers/block/Makefile` build; some options select shared subsystems (`CDROM`, `IO_URING`, Xen front/backends).

Risks: user-visible defaults matter for build composition; several legacy/experimental drivers are explicitly flagged as deprecated or unstable.

Study notes: this file is purely config metadata; the AoE and Amiga floppy sources here are only built when their symbols are enabled.

## `sources/bpf-next/drivers/block/Makefile`
Purpose: build manifest for block drivers.

Important symbols/configuration: `obj-$(CONFIG_...)` mappings define which objects/subdirs build; `aoe` builds as a composite object from `drivers/block/aoe/`; `amiflop.o` is built under `CONFIG_AMIGA_FLOPPY`; `ccflags-y += -I$(src)` exposes local headers for trace events.

Dependencies/integration: mirrors the options in `drivers/block/Kconfig`; composite targets like `swim_mod-y` and directory targets like `xen-blkback/` or `drbd/` rely on subordinate Makefiles.

Risks: wrong config/object wiring changes module contents silently; composite object ordering can matter for init/exit symbol resolution.

Study notes: for this subset, it shows that AoE is a single linked module/object assembled from six source files.

## `sources/bpf-next/drivers/block/amiflop.c`
Purpose: Amiga floppy block driver, including low-level CIA/custom-chip control, MFM encode/decode, formatting, and blk-mq request handling.

Important symbols/configuration: extensive hardware bit definitions; drive/media descriptors `fd_drive_type`, `fd_data_type`, per-drive state `amiga_floppy_struct`; synchronization via `fdc_busy`, wait queues, timers, and `amiflop_lock`; format paths `amiga_read/write`, `dos_read/write`; block entry points `amiflop_queue_rq`, `floppy_open/release/ioctl/check_events`; init through `amiga_floppy_probe`.

Dependencies/integration: depends on Amiga platform headers/hardware registers, platform driver probing, IRQs (`IRQ_AMIGA_DSKBLK`, `IRQ_AMIGA_CIAA_TB`), chip RAM allocation, and blk-mq disk registration.

Risks: large amount of legacy, timing-sensitive, interrupt/timer-driven hardware code; many globals and mixed locking styles; raw buffer/ioctl paths trust sizes heavily; request handling is serialized with `spin_trylock_irq`, so contention returns `BLK_STS_DEV_RESOURCE`.

Study notes: writes are track-buffered and deferred by timers; both Amiga-native and MS-DOS floppy layouts are encoded/decoded in-driver.

## `sources/bpf-next/drivers/block/aoe/Makefile`
Purpose: build manifest for the AoE driver.

Important symbols/configuration: `obj-$(CONFIG_ATA_OVER_ETH) += aoe.o`; composite `aoe-y := aoeblk.o aoechr.o aoecmd.o aoedev.o aoemain.o aoenet.o`.

Dependencies/integration: ties the AoE subcomponents into one module/object when `ATA_OVER_ETH` is enabled.

Risks: component omission/order would break module init/exit or symbol availability.

Study notes: the split matches clear roles: block frontend, char control plane, command engine, device registry, module entry, and Ethernet transport.

## `sources/bpf-next/drivers/block/aoe/aoe.h`
Purpose: shared ABI and internal structure header for the AoE driver.

Important symbols/configuration: protocol constants (`AOECMD_*`, flags, `AOE_HVER`), on-wire headers `aoe_hdr`, `aoe_atahdr`, `aoe_cfghdr`, device/target/frame/buffer state structs, `DEVFL_*` state bits, queueing/timing constants, and cross-file function declarations.

Dependencies/integration: included by all AoE source files; exposes Linux block/network types and the internal driver object graph (`aoedev` -> `aoetgt` -> `frame`/interfaces).

Risks: shared state is flag-heavy and concurrency-sensitive; structure layout changes affect all submodules and, for wire headers, protocol compatibility.

Study notes: `frame.tag` and the `factive`/`rexmitq` design are central to understanding AoE request lifecycle.

## `sources/bpf-next/drivers/block/aoe/aoeblk.c`
Purpose: block-layer frontend for AoE disks, plus sysfs/debugfs observability.

Important symbols/configuration: module parameter `aoe_maxsectors`; sysfs attrs `state`, `mac`, `netif`, `firmware-version`, `payload`; debugfs show path; block ops `aoeblk_open/release/ioctl/getgeo`; blk-mq queue hook `aoeblk_queue_rq`; deferred disk allocation `aoeblk_gdalloc`.

Dependencies/integration: consumes `aoedev` state, queues requests to `d->rq_list`, kicks `aoecmd_work`, and allocates `gendisk`/tag set/mempool used by the command engine. Exit/init manage debugfs and buffer slab cache.

Risks: request queuing assumes `d->lock` protects both device state and work scheduling; `aoeblk_gdalloc` has multi-stage allocation and retry-on-failure logic driven by flags; sysfs/debugfs assume targets may be absent/partial.

Study notes: disk creation is deferred because `blk_mq_alloc_disk` and `add_disk` may sleep, while discovery/config response handling often cannot.

## `sources/bpf-next/drivers/block/aoe/aoechr.c`
Purpose: AoE control-plane character devices for errors, discovery, interface selection, revalidation, and flush.

Important symbols/configuration: minors `err`, `discover`, `interfaces`, `revalidate`, `flush`; `/dev/etherd/*` naming via `aoe_class`; error ring buffer `emsgs` and `aoechr_error`; file ops `aoechr_{read,write,open,rel}`.

Dependencies/integration: write handlers call into `aoecmd_cfg`, `set_aoe_iflist`, `aoedev_flush`, and a revalidation path that resets device state and sends ATA identify requests. Init registers char major `AOE_MAJOR` and creates device nodes.

Risks: error backlog is fixed-size and silently drops when full; readers block on a single completion and use manual counters; `revalidate` parses a small user buffer and retries identify until sleep is interrupted or an skb is obtained.

Study notes: most user control happens by writing strings to these character devices rather than ioctl-heavy interfaces.

## `sources/bpf-next/drivers/block/aoe/aoecmd.c`
Purpose: AoE command engine handling request segmentation, frame allocation, transmission, retransmission, target congestion control, response dispatch, and async completion threads.

Important symbols/configuration: module params `aoe_deadsecs`, `aoe_maxout`; frame/tag helpers (`newtag`, `newframe`, `fhash`, `resend`); ATA request builders (`ata_rw_frameinit`, `aoecmd_ata_rw`, `aoecmd_ata_id`); config packet generation/response handling; retransmit timer `rexmit_timer`; completion threading (`ktio`, `ktcomplete`, `aoe_ktstart/stop`); exported work entry `aoecmd_work`.

Dependencies/integration: tightly coupled to `aoeblk` request queues/mempool, `aoedev` lifecycle, `aoenet_xmit` transport, and Linux kthreads/workqueues/timers/skbuff APIs.

Risks: this is the concurrency hotspot: shared lists, per-device lock, per-CPU completion queues, refcounting via `aoedev_put`, and deferred retransmit queues must stay consistent; target “taint” and congestion heuristics are heuristic, not protocol-guaranteed; packet cloning/allocation failures can stall throughput.

Study notes: tags encode jiffies in low 16 bits for timeout accounting; the driver multiplexes I/O over multiple targets/interfaces and dynamically avoids bad paths via `taint` and `ifrotate`.

## `sources/bpf-next/drivers/block/aoe/aoedev.c`
Purpose: AoE device registry, minor allocation, teardown/flush logic, and shared utility functions for device lifetime.

Important symbols/configuration: module param `aoe_dyndevs`; minor allocators `minor_get_*`; global `devlist`; reference drop `aoedev_put`; teardown paths `aoedev_downdev`, `aoedev_flush`, `freedev`, `freetgt`; lookup/allocate `aoedev_by_aoeaddr`.

Dependencies/integration: called from command, block, char, and net paths; teardown coordinates with workqueue flushes, blk-mq, timers, target/frame lists, and minor-number bookkeeping.

Risks: lifetime is flag-driven (`DEVFL_TKILL`, `FREEING`, `FREED`, etc.) and easy to get wrong; `flush` does three passes with lock dropping and restart labels; freeing waits on skb refcounts with sleep-based retry, implying leak risk if the network stack keeps refs too long.

Study notes: `aoedev_by_aoeaddr(..., do_alloc=1)` is the discovery-time creation point; devices start with a dummy timer until real RTT/retransmit logic is armed.

## `sources/bpf-next/drivers/block/aoe/aoemain.c`
Purpose: module init/exit glue for the AoE stack and periodic broadcast discovery.

Important symbols/configuration: global workqueue `aoe_wq`; `discover_timer`; init order in `aoe_init`; reverse cleanup order in `aoe_exit`.

Dependencies/integration: initializes `aoedev`, `aoechr`, `aoeblk`, `aoenet`, `aoecmd`, then registers block major `AOE_MAJOR`; periodic discovery sends `aoecmd_cfg(0xffff, 0xff)` once per minute.

Risks: subsystem init order is strict because later layers depend on earlier allocators/threads; failure paths must unwind partially initialized subsystems correctly.

Study notes: discovery is kicked immediately by calling `discover_timer(&timer)` after `timer_setup`, not by waiting for the first timeout.

## `sources/bpf-next/drivers/block/aoe/aoenet.c`
Purpose: Ethernet transport layer for AoE packet send/receive and interface filtering.

Important symbols/configuration: module param string `aoe_iflist`; transmit queue/thread state `skbtxq`, `txwq`, `kts`; `is_aoe_netif`, `set_aoe_iflist`, `aoenet_xmit`; RX handler `aoenet_rcv`; packet type registration `aoe_pt`.

Dependencies/integration: send path uses the generic AoE kthread helper from `aoecmd.c`; receive path demuxes AoE packets to `aoecmd_ata_rsp` and `aoecmd_cfg_rsp`; only processes packets from `init_net`.

Risks: filtering by interface name is string-based and global; TX queue is single-threaded; RX path drops packets that are not responses or have user-space tag-space bit set; namespace restriction means AoE is effectively init-net-only here.

Study notes: `aoenet_xmit` only enqueues and wakes the TX thread; actual transmission and `dev_put` happen in the kthread, not inline.
