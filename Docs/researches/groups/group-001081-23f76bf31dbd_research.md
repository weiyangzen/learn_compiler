## `sources/bpf-next/drivers/cdrom/gdrom.c`
- Purpose: SEGA Dreamcast GD-ROM block/CD-ROM driver. It exposes one platform-backed optical device through both the block layer (`gendisk`, `blk-mq`) and the generic CD-ROM layer (`cdrom_device_info`).
- Important symbols: hardware register macros at `0xA05F7000+`, command opcodes (`GDROM_COM_*`), global singleton `gd`, TOC container `struct gdromtoc`, identify payload `struct gdrom_id`, IRQ handlers `gdrom_command_interrupt()` / `gdrom_dma_interrupt()`, DMA read path `gdrom_readdisk_dma()`, probe/remove `probe_gdrom()` / `remove_gdrom()`.
- Dependencies: SH/Dreamcast-specific headers (`mach/dma.h`, `mach/sysasic.h`, raw MMIO), Linux block/CD-ROM APIs, platform bus, request IRQs `HW_EVENT_GDROM_CMD` and `HW_EVENT_GDROM_DMA`.
- Integration role: low-level command helpers issue ATA-like packet commands over MMIO; probe registers a block major, CD-ROM ops, blk-mq queue, DMA mode, and a synthetic platform device/driver pair via `init_gdrom()`.
- Risks: nearly all device state is global/singleton; request path assumes one-segment contiguous DMA (`max_segments = 1`, direct `bio_page(req->bio)`); many waits are busy-spins with minimal recovery; error handling mixes `gd.pending` / `gd.transfer` flags and shared waitqueues; some cleanup ordering is fragile (`put_disk` without obvious `blk_cleanup_disk`, limited lifetime management).
- Study notes: follow control flow from `probe_gdrom()` to `gdrom_init_dma_mode()` to `gdrom_queue_rq()`; packet-command flow is `gdrom_packetcommand()` -> `gdrom_spicommand()` -> interrupt completion -> waitqueue wakeup.

## `sources/bpf-next/drivers/cdx/Kconfig`
- Purpose: top-level Kconfig entry for the CDX bus subsystem.
- Important configuration: `CONFIG_CDX_BUS` is `bool`, depends on `(OF && ARM64) || COMPILE_TEST`, and includes subordinate controller options via `source "drivers/cdx/controller/Kconfig"`.
- Dependencies: device tree and ARM64 are the real target environment; `COMPILE_TEST` allows non-target build coverage.
- Integration role: enables the generic CDX bus code and optionally controller/MSI pieces built by the adjacent Makefiles.
- Risks: `bool` means no modular bus core option here; controller availability is split into a nested menu, so enabling only the bus core is possible.
- Study notes: read together with `drivers/cdx/Makefile` and controller Kconfig to see what code is built for `CONFIG_CDX_BUS` vs `CONFIG_CDX_CONTROLLER`.

## `sources/bpf-next/drivers/cdx/Makefile`
- Purpose: build rules for the CDX subsystem.
- Important configuration: sets `DEFAULT_SYMBOL_NAMESPACE` to `"CDX_BUS"`, builds `cdx.o` and `controller/` when `CONFIG_CDX_BUS=y`, and conditionally adds `cdx_msi.o` under `CONFIG_GENERIC_MSI_IRQ`.
- Dependencies: symbol namespace ties exported symbols to CDX consumers; MSI support is optional at build time.
- Integration role: makes the bus core always part of the CDX build and layers controller/MSI pieces on top.
- Risks: controller directory is built off `CONFIG_CDX_BUS`, but its own objects are still gated inside `controller/Makefile`; namespace mismatches would break imports if consumers omit `MODULE_IMPORT_NS`.
- Study notes: this file explains why controller exports use `EXPORT_SYMBOL_NS_GPL(..., "CDX_BUS_CONTROLLER")` while core uses the default `CDX_BUS` namespace.

## `sources/bpf-next/drivers/cdx/cdx.c`
- Purpose: generic CDX bus implementation: device matching, registration, sysfs/debugfs exposure, DMA/IOMMU setup, controller registration, and bus-wide rescan/reset behavior.
- Important symbols: exported bus type `cdx_bus_type`; device lifecycle helpers `cdx_device_add()`, `cdx_bus_add()`, `cdx_register_controller()`, `cdx_unregister_controller()`, `cdx_dev_reset()`; matching helpers `cdx_match_one_device()` / `cdx_match_id()`; sysfs attrs `remove`, `reset`, `driver_override`, `enable`, `modalias`; resource mmap path `cdx_mmap_resource()`.
- Dependencies: Linux driver core, OF/DMA/IOMMU APIs, `linux/cdx/cdx_bus.h`, debugfs, sysfs bin attributes, controller callbacks through `struct cdx_ops`.
- Integration role: the controller side enumerates buses/devices and calls into `cdx_bus_add()` / `cdx_device_add()`, while downstream CDX drivers bind via `cdx_bus_type` and ID tables.
- Risks: `compat_node_name`-based rescan walks DT compatible nodes globally; `cdx_unregister_devices()` resets/removes everything on the bus type, not per-controller; `driver_override_show()` emits `%s` without guarding NULL visibly; resource mmap relies on firmware-provided MMIO resources and only checks exclusivity/size.
- Study notes: the main architecture split is controller-specific discovery/configuration callbacks vs bus-generic Linux device management; trace `cdx_register_controller()` -> `ops->scan()` -> `cdx_bus_add()` / `cdx_device_add()`.

## `sources/bpf-next/drivers/cdx/cdx.h`
- Purpose: internal CDX core header shared with controller code.
- Important symbols: `struct cdx_dev_params` carries firmware-enumerated identity, resource, requester-ID, MSI, and parent linkage data; declarations for `cdx_register_controller()`, `cdx_unregister_controller()`, `cdx_device_add()`, `cdx_bus_add()`, and `cdx_msi_domain_init()`.
- Dependencies: public CDX bus header `linux/cdx/cdx_bus.h`.
- Integration role: forms the contract between controller-side enumeration logic and the generic CDX bus core.
- Risks: `res` is fixed at `MAX_CDX_DEV_RESOURCES`; callers must fully populate fields before `cdx_device_add()`.
- Study notes: compare this private creation struct with runtime `struct cdx_device` in the public header to see which fields are controller-supplied vs bus-managed.

## `sources/bpf-next/drivers/cdx/cdx_msi.c`
- Purpose: generic MSI-domain support for CDX devices.
- Important symbols: irq-chip callbacks `cdx_msi_write_msg()`, `cdx_msi_write_irq_lock()`, `cdx_msi_write_irq_unlock()`; exported device control helpers `cdx_enable_msi()` / `cdx_disable_msi()`; domain setup `cdx_msi_domain_init()`.
- Dependencies: OF `msi-map`, generic MSI domain APIs, `struct cdx_controller::ops->dev_configure`, controller-provided `msi_domain`.
- Integration role: bridges Linux MSI allocation/programming to firmware-mediated device configuration. MSI writes are deferred until `irq_bus_sync_unlock()` so controller callbacks can sleep.
- Risks: `cdx_msi_write_irq_unlock()` ignores controller callback errors; hwirq encoding hardcodes `msi_dev_id << 10 | msi_index`; domain init fails if DT `msi-map` or parent ITS domain is missing.
- Study notes: pay attention to the split between Linux-visible DeviceID (`of_map_id` result passed to parent ITS) and firmware-facing `cdx_dev->msi_dev_id` used in CDX device configuration.

## `sources/bpf-next/drivers/cdx/controller/Kconfig`
- Purpose: Kconfig entry for the AMD/Xilinx CDX controller implementation.
- Important configuration: `CONFIG_CDX_CONTROLLER` is `tristate`, depends on `HAS_DMA`, selects `REMOTEPROC` and `RPMSG`.
- Dependencies: this controller assumes firmware communication over remoteproc/rpmsg.
- Integration role: enables the concrete controller/transport implementation that populates the generic CDX bus.
- Risks: `select` forces rpmsg/remoteproc support when enabled; controller can be modular unlike the parent `CDX_BUS` bool.
- Study notes: this file confirms that firmware transport is not optional for this controller stack.

## `sources/bpf-next/drivers/cdx/controller/Makefile`
- Purpose: build rules for the CDX controller module.
- Important configuration: emits `cdx-controller.o` from `cdx_controller.o`, `cdx_rpmsg.o`, `mcdi.o`, and `mcdi_functions.o`.
- Dependencies: all controller logic is linked into one composite module/object.
- Integration role: packages controller probe logic, rpmsg transport, MCDI framework, and firmware command wrappers together.
- Risks: missing `mc_cdx_pcol.h`/`mcdid.h` in the object list is intentional because they are headers, but protocol and helper coupling is tight.
- Study notes: useful map of the controller stack layering: platform/controller, rpmsg transport, generic MCDI engine, then command-specific wrappers.

## `sources/bpf-next/drivers/cdx/controller/cdx_controller.c`
- Purpose: platform controller driver for `"xlnx,versal-net-cdx"` that ties firmware MCDI, rpmsg transport, MSI domain creation, and CDX bus scanning together.
- Important symbols: controller ops `cdx_ops`, scan routine `cdx_scan_devices()`, firmware-backed config dispatcher `cdx_configure_device()`, rpmsg lifecycle hooks `cdx_rpmsg_post_probe()` / `cdx_rpmsg_pre_remove()`, probe/remove `xlnx_cdx_probe()` / `xlnx_cdx_remove()`.
- Dependencies: platform bus, OF matching, controller-private MCDI APIs (`cdx_mcdi_*`), generic CDX core (`cdx_register_controller()`, `cdx_bus_add()`, `cdx_device_add()`), MSI domain helper.
- Integration role: after rpmsg becomes available, it registers a `struct cdx_controller`; enumeration loops over firmware-reported buses and devices and materializes them on the Linux CDX bus.
- Risks: probe treats missing MSI domain as fatal even when `CONFIG_GENERIC_MSI_IRQ` is enabled but hardware/DT support may be absent; scan continues on per-bus/per-device errors, so partial enumeration is expected; cleanup relies on rpmsg pre-remove to unregister the controller.
- Study notes: the core controller-to-bus handshake is `xlnx_cdx_probe()` -> `cdx_setup_rpmsg()` -> async rpmsg probe work -> `cdx_register_controller()` -> `ops->scan()`.

## `sources/bpf-next/drivers/cdx/controller/cdx_controller.h`
- Purpose: private declarations shared across controller source files.
- Important symbols: rpmsg lifecycle hooks, `cdx_rpmsg_send()`, `cdx_rpmsg_read_resp()` declaration, `cdx_setup_rpmsg()`, `cdx_destroy_rpmsg()`.
- Dependencies: public CDX bus header plus `mcdi_functions.h`.
- Integration role: defines the interface between the platform-controller file and the rpmsg transport file.
- Risks: `cdx_rpmsg_read_resp()` is declared here but not visible in the provided implementation subset; consumers must rely on external definition elsewhere or dead declaration.
- Study notes: header is intentionally narrow; most substantive state lives in `struct cdx_mcdi` from external headers.

## `sources/bpf-next/drivers/cdx/controller/cdx_rpmsg.c`
- Purpose: rpmsg transport glue between the CDX controller and firmware-hosted MCDI endpoint `"mcdi_ipc"`.
- Important symbols: rpmsg ID table `cdx_rpmsg_id_table`, transport send helper `cdx_rpmsg_send()`, remoteproc attach/detach helpers, rpmsg callback `cdx_rpmsg_cb()`, deferred controller registration work `cdx_rpmsg_post_probe_work()`, setup/teardown `cdx_setup_rpmsg()` / `cdx_destroy_rpmsg()`.
- Dependencies: rpmsg, remoteproc, OF phandle `"xlnx,rproc"`, MCDI engine `cdx_mcdi_process_cmd()`.
- Integration role: boots/attaches the R5 remote processor, registers the rpmsg driver, creates the rpmsg endpoint, then schedules post-probe registration of the CDX controller with the bus core.
- Risks: `cdx_rpmsg_id_table[0].driver_data` is used as mutable global storage for a controller pointer, which is awkward if multiple controllers ever exist; callback rejects oversize payloads only by length; remoteproc detach uses `rproc_detach()` after a prior `rproc_boot()`, so lifecycle semantics depend on remoteproc API expectations.
- Study notes: the workqueue defers `cdx_register_controller()` out of rpmsg probe context; that separation matters because enumeration can sleep and do significant work.

## `sources/bpf-next/drivers/cdx/controller/mc_cdx_pcol.h`
- Purpose: protocol constant header for CDX-related MCDI commands and generic MCDI framing/error codes.
- Important symbols: MCDI header bitfield definitions, error code constants (`MC_CMD_ERR_*`), payload size limit `MCDI_CTL_SDU_LEN_MAX_V2`, and the full command set for CDX bus enumeration, device config, bus up/down, reset, control flags, and MSI programming.
- Dependencies: consumed by MCDI helpers/macros and command wrapper code.
- Integration role: this is the ABI contract between Linux and firmware; offsets/lengths drive `MCDI_*` accessor macros in wrapper functions.
- Risks: protocol comments mention dynamic enumeration generation counts and `EAGAIN` semantics, but caller code shown here does not implement retry/restart loops around all such cases; any offset mismatch is ABI-breaking.
- Study notes: when studying firmware exchanges, start with this file, then see `mcdi_functions.c` for how each command is marshalled.

## `sources/bpf-next/drivers/cdx/controller/mcdi.c`
- Purpose: generic asynchronous/synchronous MCDI command engine used by the CDX controller stack.
- Important symbols: lifecycle `cdx_mcdi_init()` / `cdx_mcdi_finish()`, synchronous RPC `cdx_mcdi_rpc()`, async RPC `cdx_mcdi_rpc_async()`, response handler `cdx_mcdi_process_cmd()`, request sender `cdx_mcdi_send_request()`, state/cleanup helpers around `struct cdx_mcdi_iface` command lists and sequence allocation.
- Dependencies: workqueues, waitqueues, krefs, list management, `linux/cdx/mcdi.h`, protocol macros from `mcdid.h` / `mc_cdx_pcol.h`, transport callbacks from `cdx->mcdi_ops`.
- Integration role: serializes and tracks firmware commands, builds v2-extended MCDI headers, handles timeouts/cancellation, and maps firmware error numbers to Linux errno.
- Risks: single-doorbell/single-sequence scheduling model is delicate; command mode transitions to `MCDI_MODE_FAIL` cancel all outstanding work after timeout; `handle` output in async internal path is unused in the visible code; recovery from reboot/queue-full relies on exact protocol behavior.
- Study notes: the key path is `cdx_mcdi_rpc_sync()` -> async enqueue -> ordered workqueue -> `cdx_mcdi_send_request()` -> rpmsg response -> `cdx_mcdi_process_cmd()` -> `cdx_mcdi_complete_cmd()`.

## `sources/bpf-next/drivers/cdx/controller/mcdi_functions.c`
- Purpose: typed wrappers around CDX-specific MCDI commands.
- Important symbols: enumeration helpers `cdx_mcdi_get_num_buses()`, `cdx_mcdi_get_num_devs()`, device config fetch `cdx_mcdi_get_dev_config()`, bus control `cdx_mcdi_bus_enable()` / `cdx_mcdi_bus_disable()`, device control `cdx_mcdi_reset_device()`, `cdx_mcdi_bus_master_enable()`, `cdx_mcdi_msi_enable()`, and MSI write `cdx_mcdi_write_msi()`.
- Dependencies: generic `cdx_mcdi_rpc()`, protocol offsets/macros from `mc_cdx_pcol.h`, `struct cdx_dev_params`.
- Integration role: converts raw firmware replies into Linux-side `cdx_dev_params`, especially MMIO resources, requester IDs, and MSI counts used by the bus core.
- Risks: `cdx_mcdi_get_dev_config()` requires exact `OUT_V2_LEN`; older firmware speaking the shorter V1 layout would fail here; resource extraction assumes fixed four MMIO regions and increments `res_count` without visible bound checks beyond array size.
- Study notes: this file is the easiest place to understand the firmware-visible controller ABI in concrete terms.

## `sources/bpf-next/drivers/cdx/controller/mcdi_functions.h`
- Purpose: declarations and API comments for the CDX-specific MCDI wrapper layer.
- Important symbols: prototypes for enumeration, reset, bus enable/disable, bus-master, MSI enable, and MSI message programming helpers.
- Dependencies: `linux/cdx/mcdi.h`, `mcdid.h`, internal `../cdx.h`.
- Integration role: consumed by controller logic and private headers.
- Risks: comments are helpful but not always precise; for example some return descriptions are generic and do not mention protocol-version assumptions.
- Study notes: use as the index into `mcdi_functions.c` rather than as a standalone spec.

## `sources/bpf-next/drivers/cdx/controller/mcdid.h`
- Purpose: internal MCDI helper header: light wrappers, debug macros, buffer sizing, and field accessor macros.
- Important symbols: `MCDI_BUF_LEN`, `cdx_mcdi_if()`, async/quiescence declarations, `MCDI_BYTE/WORD/QWORD`, `MCDI_SET_QWORD`, and debug warning macros controlled by `DEBUG`.
- Dependencies: mutex/kref/rpmsg plus protocol definitions in `mc_cdx_pcol.h`.
- Integration role: bridges generic bitfield helpers from `linux/cdx/bitfield.h` to CDX MCDI request/response structures.
- Risks: macro-heavy accessors depend on exact field metadata names; misuse can silently produce bad marshaling.
- Study notes: this file plus `linux/cdx/mcdi.h` likely defines most of the opaque MCDI struct layout referenced by `mcdi.c`.

## `sources/bpf-next/drivers/char/Kconfig`
- Purpose: top-level character-device configuration menu for a large set of unrelated drivers.
- Important configuration: includes submenus (`drivers/tty`, `drivers/char/ipmi`, `hw_random`, `tpm`, `xillybus`, etc.) and defines many char-device configs such as `TTY_PRINTK`, `PRINTER`, `PPDEV`, `DEVMEM`, `NVRAM`, `HPET`, `ADI`.
- Dependencies: highly architecture- and subsystem-specific; many entries gate on ISA/PCI/SPARC/X86/ACPI/etc.
- Integration role: this file is the menu root controlling whether `drivers/char/Makefile` objects can be built.
- Risks: option dependencies are heterogeneous and some defaults are architecture-specific; it is configuration plumbing, not runtime logic.
- Study notes: for this work item the main locally relevant entry is `CONFIG_ADI`, which gates `drivers/char/adi.c`; AGP-specific config continues in `drivers/char/agp/Kconfig`.

## `sources/bpf-next/drivers/char/Makefile`
- Purpose: build rules for the generic character-device directory.
- Important configuration: always builds `mem.o`, `random.o`, `misc.o`, and conditionally pulls many driver objects/subdirs including `adi.o` and `agp/`.
- Dependencies: individual objects are gated by `CONFIG_*` options set in `drivers/char/Kconfig` or subordinate Kconfigs.
- Integration role: this file maps Kconfig selections to objects and subdirectories.
- Risks: none beyond understanding build inclusion; `obj-y += agp/` means AGP subdir is always descended into, with its own object gating inside.
- Study notes: use this together with Kconfig to see that `adi.o` is built only with `CONFIG_ADI`, while the AGP backend is controlled in the AGP submenu.

## `sources/bpf-next/drivers/char/adi.c`
- Purpose: SPARC64 privileged ADI/MCD tag character driver exposing version/tag bytes via a misc device.
- Important symbols: inline assembly helpers `read_mcd_tag()` / `set_mcd_tag()` using `ASI_MCD_REAL`, file ops `adi_read()`, `adi_write()`, `adi_llseek()`, miscdevice `adi_miscdev`, module init/exit.
- Dependencies: SPARC-specific ADI helpers (`adi_capable()`, `adi_blksize()`), miscdevice core, user-copy APIs, exception-table assembly fixups.
- Integration role: registers a simple misc char device named after `KBUILD_MODNAME` when ADI is supported, allowing privileged userland to read/write tag bytes at block-granular offsets.
- Risks: direct privileged memory-tag access is inherently sensitive; `adi_read()` loops until `count` using temporary buffering and multiplies file offset by `adi_blksize()`, so callers must understand address semantics; write path issues a global sync barrier only at the end.
- Study notes: the exception-table assembly is central: failed ASI loads/stores convert machine faults into `-EFAULT` instead of crashing.

## `sources/bpf-next/drivers/char/agp/Kconfig`
- Purpose: AGP/AGPGART configuration menu and chipset-specific option matrix.
- Important configuration: `CONFIG_AGP` top-level tristate with architecture/PCI dependencies; per-chipset options (`AGP_ALI`, `AGP_ATI`, `AGP_AMD`, `AGP_AMD64`, `AGP_INTEL`, etc.); `INTEL_GTT` is a hidden helper tristate selected by `AGP_INTEL`.
- Dependencies: AGP support is architecture-limited and often chipset-specific.
- Integration role: enables the AGP backend and chosen bridge drivers compiled by `drivers/char/agp/Makefile`.
- Risks: multiple bridge modules can coexist in config, but runtime probe is chipset-detected; `AGP_AMD64` has special dependency on `AMD_NB`.
- Study notes: this menu explains why the AGP subtree is split into a common backend plus many chipset modules.

## `sources/bpf-next/drivers/char/agp/Makefile`
- Purpose: build rules for AGP backend and chipset drivers.
- Important configuration: composite `agpgart.o` is built from `backend.o generic.o isoch.o`; chipset objects are each gated by their `CONFIG_AGP_*` options.
- Dependencies: `CONFIG_AGP` enables the backend; chipset selections add concrete probe/configure drivers.
- Integration role: assembles the shared AGP infrastructure and optional host-bridge implementations.
- Risks: backend functionality depends on pairing with at least one probing chipset driver or architecture-specific init.
- Study notes: `agpgart.o` is the shared core; files like `ali-agp.c` and `amd64-agp.c` are plug-in bridge drivers using interfaces from `agp.h`.

## `sources/bpf-next/drivers/char/agp/agp.h`
- Purpose: private AGP backend header shared across the AGP subtree.
- Important symbols: `struct agp_bridge_driver`, `struct agp_bridge_data`, aperture size descriptor structs, `struct gatt_mask`, bridge registration APIs, generic helper prototypes, many AGP register/mode constants, and `PGE_EMPTY()`.
- Dependencies: public AGP backend headers plus arch AGP support (`asm/agp.h`).
- Integration role: defines the abstraction layer each chipset driver implements and the shared state the backend manages.
- Risks: global `agp_bridge` encourages singleton assumptions; many helper macros cast raw pointers and require correct `size_type`; backend/chipset code relies heavily on this contract.
- Study notes: understanding `agp_bridge_driver` callbacks is the key to reading any chipset file in this subtree.

## `sources/bpf-next/drivers/char/agp/ali-agp.c`
- Purpose: ALi host-bridge AGP driver covering M1541/M16xx/M168x chipsets.
- Important symbols: ALi config-register offsets, aperture fetch/configure/cleanup helpers, TLB flush, M1541-specific cache-flush/page-allocation hooks, two `agp_bridge_driver` variants (`ali_generic_bridge`, `ali_m1541_bridge`), PCI probe/remove.
- Dependencies: PCI config-space programming, shared AGP backend helpers and global `agp_bridge`.
- Integration role: selects the proper bridge driver for supported ALi chipsets, configures aperture/GATT registers, and hands the bridge to the common AGP backend.
- Risks: heavy use of global singleton `agp_bridge`; device detection mutates human-readable chipset names based on hidden revision byte `0xFB`; chipset-specific cache flush behavior is performance- and correctness-critical.
- Study notes: compare `ali_generic_bridge` vs `ali_m1541_bridge` to see exactly what M1541 overrides.

## `sources/bpf-next/drivers/char/agp/alpha-agp.c`
- Purpose: Alpha architecture AGP backend integration using Alpha machine-vector AGP ops rather than PCI chipset-specific logic.
- Important symbols: page-fault handler `alpha_core_agp_vm_fault()`, `alpha_core_agp_driver`, setup `alpha_core_agp_setup()`, fake `pci_dev` creation, global `alpha_bridge`.
- Dependencies: Alpha-specific `alpha_agp_info`, machine vector callbacks, AGP backend core, VM fault ops.
- Integration role: wraps platform AGP hooks into the generic AGP bridge model so the shared backend can manage memory/aperture state.
- Risks: builds a fake `pci_dev`; translation faults return `SIGBUS`; assumes Alpha platform AGP ops are present and correctly initialized.
- Study notes: unlike PCI-chipset drivers, this file is mostly an adapter from architecture hooks to `struct agp_bridge_driver`.

## `sources/bpf-next/drivers/char/agp/amd-k7-agp.c`
- Purpose: AMD K7/Irongate/761/760MP AGP host-bridge driver.
- Important symbols: two-level GATT page structures (`struct amd_page_map`, `amd_irongate_private`), GATT allocation/free helpers, Irongate configure/cleanup/TLB flush, custom insert/remove routines, errata handling in `agp_amdk7_probe()`.
- Dependencies: PCI MMIO/config access, memory attribute changes (`set_memory_uc/wb`), AGP backend helpers.
- Integration role: implements chipset-specific aperture and GATT management, then registers with the common AGP backend.
- Risks: uses a manually managed two-level page directory/table scheme; probe contains chipset errata workarounds that modify bridge flags based on VGA vendor/revision; register MMIO mapping must succeed lazily in configure.
- Study notes: the notable behavior is explicit chipset errata mitigation, especially forced 1x / disabled SBA / fast writes on buggy revisions.

## `sources/bpf-next/drivers/char/agp/amd64-agp.c`
- Purpose: AGP GART driver for AMD64 on-CPU northbridges plus compatible external AGP bridges (AMD 8151, NVIDIA nForce3, ULi, VIA, SiS).
- Important symbols: aperture-size tables, northbridge configure/cleanup helpers, aperture validation/fixup (`agp_aperture_valid()`, `fix_northbridge()`, `cache_nbs()`), vendor-specific init (`amd8151_init()`, `uli_agp_init()`, `nforce3_agp_init()`), probe/remove/resume, global `aperture_resource` and `agp_bridges_found`.
- Dependencies: x86 AMD NB/GART APIs, e820/aperture helpers, PCI bridge probing, shared AGP backend.
- Integration role: configures the CPU northbridge GART and then optionally mirrors aperture settings into external AGP bridges; it is the main AGP backend on AMD64 systems.
- Risks: aperture fixup logic is BIOS-workaround-heavy and partially architecture-conditional; only one AGP bridge is allowed (`Highlander principle`); unsupported bridges may be dynamically accepted when `agp_try_unsupported` is enabled.
- Study notes: this file mixes chipset driver logic with platform repair logic; `fix_northbridge()` is the key routine for understanding BIOS/aperture recovery.

## `sources/bpf-next/drivers/char/agp/ati-agp.c`
- Purpose: ATI integrated-graphics AGP/GART driver for RS100/RS200/RS250/RS300/RS350 families.
- Important symbols: ATI register offsets, two-level GATT page allocation (`struct ati_page_map`, `ati_generic_private`), `is_r200()` family split, fetch/configure/cleanup/TLB flush, custom insert/remove and GATT create/free, PCI probe/remove.
- Dependencies: PCI MMIO/config programming, memory attribute changes, `map_page_into_agp()` / `unmap_page_from_agp()`, AGP backend helpers.
- Integration role: provides chipset-specific GART programming while reusing the shared AGP memory-management contract.
- Risks: split register layouts between RS100-style and RS300-style chips; page mapping into AGP space must succeed for each allocated GATT page; cleanup and posting reads are hardware-ordering sensitive.
- Study notes: structure is similar to `amd-k7-agp.c`, but ATI uses explicit page mapping helpers and family-specific aperture registers.

## `sources/bpf-next/drivers/char/agp/backend.c`
- Purpose: common AGPGART backend: bridge registration, initialization/cleanup, scratch page and GATT setup, key-list allocation, module ownership, and global bridge tracking.
- Important symbols: exported globals `agp_bridge`, `agp_bridges`, `agp_find_bridge`; public APIs `agp_backend_acquire()`, `agp_backend_release()`, `agp_alloc_bridge()`, `agp_put_bridge()`, `agp_add_bridge()`, `agp_remove_bridge()`; initialization helpers `agp_backend_initialize()` / `agp_backend_cleanup()`.
- Dependencies: core kernel memory/device APIs, AGP backend/chipset contracts from `agp.h`.
- Integration role: every chipset driver allocates a bridge, fills driver/dev fields, and hands it here; this file does the generic initialization sequence and maintains the global list.
- Risks: singleton/global assumptions remain (`agp_bridge` set to first bridge); error paths juggle scratch page, GATT, and key-list ownership manually; `agp_put_bridge()` nulls `agp_bridge` only when bridge list is empty.
- Study notes: this is the central AGP lifecycle file; read it before any chipset driver to understand what callbacks must provide.

## `sources/bpf-next/drivers/char/agp/efficeon-agp.c`
- Purpose: AGP driver for Transmeta Efficeon TM8000-series integrated northbridge.
- Important symbols: Efficeon-specific `ATTPAGE` programming, `efficeon_private.l1_table`, aperture-size table, fetch/configure/cleanup/TLB flush, custom GATT create/free and insert/remove routines, PCI probe/remove/resume.
- Dependencies: PCI config access, CPU `clflush` granularity from CPUID, Intel-like AGP control registers from `intel-agp.h`, AGP backend helpers.
- Integration role: implements an Efficeon-specific two-level GATT layout where first-level entries are programmed through a special config register rather than a normal contiguous table.
- Risks: comments explicitly note unload/S3 testing gaps; code uses extensive debug `printk`s; GATT updates require explicit `clflush`, making correctness dependent on cache management.
- Study notes: this is a good example of a chipset driver that reuses AGP control-plane helpers but completely customizes GATT-table population.
