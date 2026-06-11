## `sources/bpf-next/drivers/cxl/cxl.h`
- Core internal CXL header: defines register layout constants, topology object types, decoder / region / port data structures, and the driver-internal API shared by CXL ACPI, PCI, port, region, PMEM, and DAX code.
- Important symbols: HDM decoder register macros, `cxl_hdm_decoder_count()`, interleave/granularity encode-decode helpers, object structs like `cxl_decoder`, `cxl_port`, `cxl_region`, `cxl_memdev`-adjacent bridge types, and `struct cxl_driver` with custom bus registration helpers.
- Integration role: this is the schema for the CXL object model. Other files consume it to build port hierarchies, map component/device registers, create endpoint/root decoders, manage PMEM/NVDIMM bridges, and expose device types via `CXL_DEVICE_*` ids and modaliases.
- Risks / study notes: many invariants are only documented in comments and flags; state transitions for decoders/regions are spread across fields and callbacks. Pay attention to `__counted_by`, `DEFINE_FREE`, config-gated inline stubs, and address-translation helpers because they affect ABI-visible sysfs/debug behavior and teardown safety.

## `sources/bpf-next/drivers/cxl/cxlmem.h`
- Type-3 memory-device header: defines mailbox opcodes/payload structs, memdev state containers, poison/event/security/firmware state, and helper APIs around mailbox-driven device management.
- Important symbols: `struct cxl_memdev`, `struct cxl_memdev_state`, command return-code table (`CMD_CMD_RC_TABLE`), `enum cxl_opcode`, packed mailbox payload structs for identify / events / poison / FW / security, and helpers like `cxl_pmem_size()` and `to_cxl_memdev_state()`.
- Dependencies / integration: pulls in UAPI `linux/cxl_mem.h`, CXL event and mailbox headers, and the shared `cxl.h` object model. This header is the contract between PCI transport code and higher-level memdev, PMEM, security, EDAC, and firmware-upload code.
- Risks / study notes: packed structs and opcode tables are protocol-facing and must match spec exactly; return-code indexing assumes valid device return codes. Security / poison command bitmaps gate sysfs and debugfs features, so wrong enumeration propagates into user-visible behavior.

## `sources/bpf-next/drivers/cxl/cxlpci.h`
- PCI-specific CXL header: defines register block types, CDAT DOE response layouts, restricted-CXL helpers, RAS hooks, and PCI register setup entry points.
- Important symbols: `enum cxl_regloc_type`, CDAT response structs (`cdat_header`, `cdat_entry_header`, `cdat_doe_rsp`), `cxl_pci_flit_256()`, `is_cxl_restricted()`, and `cxl_pci_setup_regs()`.
- Integration role: bridges generic CXL core code to PCI enumeration and PCIe capabilities; `pci.c` and `port.c` use it for register discovery, RCH detection, CDAT handling, and optional RAS integration.
- Risks / study notes: `is_cxl_restricted()` relies on PCIe type alone; DOE/CDAT parsing is only declared here, not validated. Config-gated RAS stubs mean callers must tolerate no-op behavior.

## `sources/bpf-next/drivers/cxl/mem.c`
- CXL bus driver for memory expander devices on the CXL bus, not the PCI transport. It finalizes topology attachment, creates debugfs and sysfs hooks, and optionally instantiates PMEM/NVDIMM support.
- Important symbols: `cxl_mem_probe()`, debugfs handlers for DPA and poison injection/clear, `trigger_poison_list` sysfs attribute, and `cxl_mem_visible()` for feature-gated attribute exposure.
- Integration role: runs after PCI-side memdev creation. It enumerates ports, finds parent topology, adds endpoint ports, invokes attach callbacks, registers EDAC, and increments the global suspend blocker via `cxl_mem_active_inc()`.
- Risks / study notes: probe intentionally returns `-EBUSY` in several transient-topology cases; endpoint attachment depends on parent port driver already being bound. Debugfs poison operations are exposed only if command capability bits were enumerated correctly.

## `sources/bpf-next/drivers/cxl/pci.c`
- Main PCI transport driver for CXL Type-3 memory devices. It discovers register blocks, initializes mailbox transport, builds memdev state, configures interrupts/events, and registers the memdev on the CXL bus.
- Important symbols: mailbox send path `__cxl_pci_mbox_send_cmd()`, mailbox IRQ/poll handling, event interrupt setup, `cxl_pci_probe()`, PCI error handlers, and CPER event bridging workqueue.
- Dependencies / integration: consumes register definitions from `cxl.h` / `cxlmem.h` / `cxlpci.h`, creates `cxl_memdev_state`, then hands off to CXL-bus-side `devm_cxl_add_memdev()`. Also integrates PMU discovery, FW upload, sanitize notifier, and AER/CPER paths.
- Risks / study notes: mailbox background-command handling is subtle, especially sanitize special-casing and mutex/rcuwait synchronization. Probe accepts missing component registers but requires mailbox registers. Error recovery warns about decoder reset after SBR, which implies region corruption risk if system memory was hosted there.

## `sources/bpf-next/drivers/cxl/pmem.c`
- PMEM/NVDIMM integration layer for CXL. It registers CXL NVDIMM bridge devices, exposes NVDIMM command handling over the CXL mailbox, and creates libnvdimm PMEM regions from CXL regions.
- Important symbols: `devm_cxl_add_nvdimm_bridge()`, `cxl_nvdimm_probe()`, `cxl_pmem_nvdimm_ctl()`, LSA mailbox helpers, `cxl_pmem_region_probe()`, and the three `cxl_driver` instances for bridge, nvdimm, and pmem region.
- Integration role: connects CXL memdevs with libnvdimm by translating mailbox commands into `ND_CMD_*` operations and converting CXL region mappings into `nd_region` descriptors with interleave cookies.
- Risks / study notes: `exclusive_cmds` prevents mailbox conflicts but only for listed commands. PMEM region creation assumes valid per-device serials for cookie generation. Dirty-shutdown tracking is opportunistic and hidden if unsupported. Resource insertion into `iomem_resource` is ABI-visible and failure-prone.

## `sources/bpf-next/drivers/cxl/pmu.h`
- Small interface header for CXL PMU device objects and registration.
- Important symbols: `enum cxl_pmu_type`, `struct cxl_pmu`, `CXL_PMU_REGMAP_SIZE`, and `devm_cxl_pmu_add()`.
- Integration role: lets `pci.c` instantiate PMU child devices after discovering PMU register blocks.
- Risks / study notes: only memdev-associated PMUs are modeled here; the actual register layout and perf integration are outside this subset.

## `sources/bpf-next/drivers/cxl/port.c`
- CXL port driver: manages switch/root/endpoint ports on the CXL bus, sets up decoders and RAS, publishes CDAT, and links memdev endpoints into the port hierarchy.
- Important symbols: `cxl_port_probe()`, `cxl_endpoint_port_probe()`, `cxl_switch_port_probe()`, `cxl_port_add_dport()`, `devm_cxl_add_endpoint()`, CDAT bin attribute, and `discover_region()` auto-assembly hook.
- Dependencies / integration: builds on `cxl.h` topology objects plus PCI-side CDAT/RAS helpers from `cxlpci.h`. Endpoint ports are added by `mem.c`; switch dports are added through the `add_dport` callback on `struct cxl_driver`.
- Risks / study notes: first-dport setup opens a temporary devres group to rollback partial port initialization. RAS behavior differs between VH and RCH topologies. Region discovery is best-effort and silent failures only log `dev_dbg`, so topology may appear partially functional.

## `sources/bpf-next/drivers/cxl/security.c`
- Implements libnvdimm security operations on top of CXL mailbox security commands.
- Important symbols: `cxl_pmem_get_security_flags()`, change/disable/unlock/freeze/erase helpers, and exported `cxl_security_ops`.
- Integration role: `pmem.c` passes `cxl_security_ops` into `__nvdimm_create()`, making standard NVDIMM security sysfs/ioctl flows backed by CXL mailbox transport.
- Risks / study notes: security state is cached from the last `GET_SECURITY_STATE` response but no extra synchronization is visible here. Payload formatting must match NVDIMM passphrase lengths exactly. Return codes are transport-level only; higher semantic policy lives elsewhere.

## `sources/bpf-next/drivers/dax/Kconfig`
- Build-time configuration for DAX core plus device-dax, pmem, hmem, CXL, fsdev, and kmem frontends.
- Important symbols/config: `DAX`, `DEV_DAX`, `DEV_DAX_PMEM`, `DEV_DAX_HMEM`, `DEV_DAX_CXL`, `DEV_DAX_FSDEV`, `DEV_DAX_KMEM`; note unusual always-true dependency patterns like `depends on CXL_ACPI || !CXL_ACPI` used to express optional linkability.
- Integration role: defines which DAX backends can bind to memory ranges exported by libnvdimm, HMEM, or CXL region code.
- Risks / study notes: defaults make several DAX modes auto-enable when dependencies exist, so feature interactions matter. `DEV_DAX_CXL` explicitly coordinates with `CXL_REGION`, while `DEV_DAX_HMEM` remains a fallback path for soft-reserved memory.

## `sources/bpf-next/drivers/dax/Makefile`
- Declares DAX object composition and config-based module inclusion.
- Important symbols/config: `dax-y := super.o bus.o`, per-driver object lists for `device_dax`, `dax_pmem`, `dax_cxl`, and `fsdev_dax`.
- Integration role: build graph shows `super.o` and `bus.o` are the shared DAX core, while backends layer on top.
- Risks / study notes: no special ordering beyond object grouping here, so initcall order from source files controls runtime sequencing.

## `sources/bpf-next/drivers/dax/bus.c`
- Core DAX bus and dynamic region/device management implementation. Handles bus matching, region allocation, dynamic devdax creation/deletion/resizing, mapping child devices, and sysfs control surfaces.
- Important symbols: global `dax_region_rwsem` / `dax_dev_rwsem`, `alloc_dax_region()`, `devm_create_dev_dax()`, `kill_dev_dax()`, `dax_pgoff_to_phys()`, and extensive sysfs attrs like region `create/delete/seed/available_size` and device `size/mapping/align/memmap_on_memory`.
- Dependencies / integration: depends on `dax-private.h` internal structs and exports region/device services used by PMEM, HMEM, CXL, kmem, and device/fsdev drivers.
- Risks / study notes: locking is central; region and device reconfiguration paths combine device locks, rwsems, resource trees, devres actions, and ida lifetimes. Dynamic region semantics differ sharply from static ones. Many user-visible sysfs mutation paths fail if the device is bound or resource layout prevents preserving `pgoff` ordering.

## `sources/bpf-next/drivers/dax/bus.h`
- Public internal header for DAX backends and region creators.
- Important symbols: DAX resource flags `IORESOURCE_DAX_STATIC` / `IORESOURCE_DAX_KMEM`, `struct dev_dax_data`, `struct dax_device_driver`, driver registration helpers, and HMEM platform wrapper type.
- Integration role: shared contract between DAX core and backends such as PMEM, CXL, HMEM, device-dax, fsdev-dax, and kmem.
- Risks / study notes: `dev_dax_data` ownership expectations are subtle; static regions may provide a `pgmap`, dynamic ones should not. Driver `type` controls bus matching and backend exclusivity.

## `sources/bpf-next/drivers/dax/cxl.c`
- DAX backend that exposes CXL RAM regions as devdax devices.
- Important symbols: `cxl_dax_region_probe()`, `cxl_dax_region_driver`, deferred registration work, and `MODULE_ALIAS_CXL(CXL_DEVICE_DAX_REGION)`.
- Integration role: binds to CXL DAX-region devices created by the CXL subsystem, allocates a DAX region over the CXL HPA range, and creates a devdax instance with `memmap_on_memory = true`.
- Risks / study notes: deferred registration exists specifically to avoid racing `dax_hmem`; this file is mostly about ownership arbitration between CXL-native and HMEM fallback DAX paths.

## `sources/bpf-next/drivers/dax/dax-private.h`
- Internal DAX core data-model header.
- Important symbols: `struct dax_region`, `struct dax_mapping`, `struct dev_dax_range`, `struct dev_dax`, `run_dax()`, `dax_pgoff_to_phys()`, and `dax_align_valid()`.
- Integration role: defines the private objects manipulated by `bus.c`, `device.c`, `fsdev.c`, `kmem.c`, and `super.c`.
- Risks / study notes: `dev_dax` combines persistent configuration, runtime device object, page-map ownership, and per-range metadata. Alignment rules are architecture/config dependent and materially affect mmap ABI.

## `sources/bpf-next/drivers/dax/device.c`
- Standard character-device devdax driver that maps differentiated memory directly to userspace with DAX faults.
- Important symbols: VMA validation helpers, fault handlers for PTE/PMD/PUD, `dax_get_unmapped_area()`, `dax_mmap_prepare()`, `dax_fops`, and `dev_dax_probe()`.
- Dependencies / integration: binds on the DAX bus to `DAXDRV_DEVICE_TYPE` devices allocated by `bus.c`; uses DAX core from `super.c` plus `dev_pagemap` memory hotplug/memremap APIs.
- Risks / study notes: mmap ABI is strict: shared mappings only, alignment must match device alignment, and `file_is_dax()` is required. Dynamic devices allocate their own `pgmap`. Static multi-range + prebuilt pgmap is rejected. The driver depends on `kill_dev_dax()` for safe teardown.

## `sources/bpf-next/drivers/dax/fsdev.c`
- Alternate devdax backend aimed at FS-DAX consumers rather than raw mmap. It intentionally leaves folios order-0 and installs `dax_operations` suitable for filesystem/iomap paths.
- Important symbols: `dev_dax_ops`, `fsdev_pagemap_ops`, `fsdev_clear_folio_state()`, `fsdev_dax_probe()`, and `dax_set_ops()` / `dax_holder_notify_failure()` integration.
- Dependencies / integration: binds as `DAXDRV_FSDEV_TYPE`, uses the same DAX bus objects as `device.c`, but exposes filesystem-style direct-access, recovery-write, and memory-failure callbacks.
- Risks / study notes: this file adds behavior not present in classic device-dax, including stale folio-state cleanup to interoperate with rebinding from `device_dax`. `virt_addr` / `cached_size` assumptions depend on the device being non-resizable while bound. The `dev_dax->pgmap[0]` access in offset detection deserves scrutiny.

## `sources/bpf-next/drivers/dax/hmem/Makefile`
- Build rules for HMEM DAX support.
- Important symbols/config: comment notes `device_hmem.o` deliberately precedes `dax_hmem.o` for initcall ordering; `CONFIG_DEV_DAX_HMEM_DEVICES` and `CONFIG_DEV_DAX_HMEM` build separate pieces.
- Integration role: ensures the platform-device producer is available before the HMEM DAX consumer.
- Risks / study notes: ordering is explicitly relied upon, so changing object order could alter early-boot discovery behavior.

## `sources/bpf-next/drivers/dax/hmem/device.c`
- Producer side for HMEM platform devices. Tracks active soft-reserved memory resources and registers a singleton `hmem_platform` device when HMEM ranges exist.
- Important symbols: `walk_hmem_resources()`, `hmem_register_resource()`, `hmem_init()`, global `hmem_active` resource tree, and `nohmem` module param.
- Dependencies / integration: scans soft-reserved resources and later feeds them to `dax_hmem` via the platform device. Exports `walk_hmem_resources()` for the consumer driver.
- Risks / study notes: resource registration is mutex-protected but intentionally minimal; `hmem_work()` is a placeholder. Once `platform_initialized` is set, later resources are only inserted into the tree, not re-triggering device creation logic.

## `sources/bpf-next/drivers/dax/hmem/hmem.c`
- Consumer side for HMEM soft-reserved memory. Converts platform-advertised HMEM resources into DAX regions/devices, while deferring or dropping ranges that should be claimed by CXL.
- Important symbols: `dax_hmem_probe()`, `__hmem_register_device()`, `hmem_register_cxl_device()`, deferred `process_defer_work()`, ordered workqueue `dax_hmem_wq`, and `region_idle` module param.
- Dependencies / integration: cooperates with `device.c`, DAX core, and the CXL subsystem. It requests `cxl_acpi` and `cxl_pci` modules so CXL can claim IORES_DESC_CXL ranges before HMEM falls back.
- Risks / study notes: the fallback/deferral policy is subtle and race-sensitive. `did_probe` prevents repeated CXL deferral scans. If CXL claims a resource, HMEM should stay away; otherwise it creates platform `hmem` devices over the leftover range.

## `sources/bpf-next/drivers/dax/kmem.c`
- Backend that converts devdax ranges into hotplugged System RAM.
- Important symbols: `dev_dax_kmem_probe()`, `dax_kmem_range()`, `struct dax_kmem_data`, memory-tier integration via `mt_find_alloc_memory_type()`, and hotremove path `dev_dax_kmem_remove()`.
- Dependencies / integration: binds to `DAXDRV_KMEM_TYPE` devices, reserves range-aligned subranges, registers memory groups, and calls `add_memory_driver_managed()` to online DAX-backed memory as RAM.
- Risks / study notes: alignment truncation is expected and warned; some bytes may be lost. Hotremove failure is persistent for the boot and leaks reserved memory intentionally. NUMA node validity is mandatory; incorrect target-node metadata breaks kmem admission.

## `sources/bpf-next/drivers/dax/pmem.c`
- DAX frontend for libnvdimm PMEM namespaces configured in device-dax mode.
- Important symbols: `__dax_pmem_probe()`, parsing of `struct nd_pfn_sb`, reservation of namespace metadata area, `alloc_dax_region()` with `IORESOURCE_DAX_STATIC`, and `devm_create_dev_dax()`.
- Dependencies / integration: sits on libnvdimm ND devices, not CXL directly. It converts an nd_pfn namespace into a static DAX region backed by a supplied `dev_pagemap`.
- Risks / study notes: correctness depends on `nd_pfn` metadata parsing and the namespace name format `namespace%d.%d`. Static-region assumptions differ from dynamic DAX paths.

## `sources/bpf-next/drivers/dax/super.c`
- DAX core object/lifetime layer. Implements `struct dax_device`, inode/superblock plumbing, character-device minor allocation, holder semantics, cache-flush helpers, direct-access dispatch, and DAX bus initialization.
- Important symbols: `alloc_dax()`, `put_dax()`, `kill_dax()`, `run_dax()`, `dax_set_ops()`, `dax_direct_access()`, `fs_dax_get()` / `fs_dax_get_by_bdev()`, and the `dax_core_init()` initcall.
- Dependencies / integration: this is the shared runtime substrate used by all DAX backends. `bus.c` allocates devices on top of it; `device.c` and `fsdev.c` bind backend behavior; filesystems and block holders use exported holder APIs.
- Risks / study notes: liveness is SRCU-based and easy to misuse; `kill_dax()` must run before final inode teardown. Holder exclusivity is enforced via `cmpxchg`. `dax_set_ops()` enables late backend specialization, which fsdev relies on.

## `sources/bpf-next/drivers/dca/Kconfig`
- Minimal Kconfig entry for the legacy DCA service module.
- Important symbols/config: single tristate `DCA`.
- Integration role: gates building of `dca-core.o` and `dca-sysfs.o`.
- Risks / study notes: no dependencies are declared here, so eligibility is broad and policy is left to providers/consumers.

## `sources/bpf-next/drivers/dca/Makefile`
- Build rules for DCA.
- Important symbols/config: `obj-$(CONFIG_DCA) += dca.o` and composite `dca-objs := dca-core.o dca-sysfs.o`.
- Integration role: packages core logic and sysfs support into one module/object.
- Risks / study notes: no ordering complexity beyond core before sysfs in the composite list.

## `sources/bpf-next/drivers/dca/dca-core.c`
- Core service layer for Intel Direct Cache Access providers and requesters.
- Important symbols: domain/provider lists protected by `dca_lock`, notifier chain `dca_provider_chain`, requester APIs `dca_add_requester()` / `dca_remove_requester()`, tag APIs `dca3_get_tag()` / `dca_get_tag()`, and provider registration helpers.
- Dependencies / integration: providers expose `struct dca_ops`; consumers look up providers by PCI root complex domain. Sysfs creation/removal is delegated to `dca-sysfs.c`.
- Risks / study notes: domain logic assumes a small number of root complexes and contains IOAT v3.0-specific blocking behavior. Locking uses a raw spinlock across provider lookup and requester modification, so callbacks must be compatible with that context.

## `sources/bpf-next/drivers/dca/dca-sysfs.c`
- Sysfs/class support for DCA providers and requesters.
- Important symbols: `dca_class`, `dca_idr`, `dca_sysfs_add_provider()`, `dca_sysfs_remove_provider()`, `dca_sysfs_add_req()`, and `dca_sysfs_init()/exit()`.
- Integration role: exposes DCA topology under a `dca` class by creating provider devices (`dcaN`) and requester devices (`requesterN`).
- Risks / study notes: requester naming uses a static monotonically increasing `req_count`, not slot or provider-local naming, so names are not stable across remove/readd. Provider ids are IDR-managed and cleaned up on class removal.

## `sources/bpf-next/drivers/devfreq/Kconfig`
- Kconfig menu for generic devfreq plus governors and several platform drivers.
- Important symbols/config: `PM_DEVFREQ`, governors (`SIMPLE_ONDEMAND`, `PERFORMANCE`, `POWERSAVE`, `USERSPACE`, `PASSIVE`), and platform drivers like Exynos, Hisilicon, i.MX, Tegra, etc.
- Integration role: this subset is configuration-only; it defines what generic DVFS framework pieces and SoC backends can be built, including the nested `drivers/devfreq/event/Kconfig`.
- Risks / study notes: platform entries often select governors/event drivers automatically. The help text clarifies the 1-device-to-1-devfreq-instance model and expected OPP notifier integration.

## `sources/bpf-next/drivers/devfreq/Makefile`
- Build rules for devfreq core, governors, event framework, and platform drivers.
- Important symbols/config: `obj-$(CONFIG_PM_DEVFREQ) += devfreq.o`, per-governor objects, per-SoC driver objects, and nested `event/`.
- Integration role: maps the Kconfig selections into final objects; useful for understanding which source files constitute the generic framework versus backend drivers.
- Risks / study notes: this subset contains only build wiring, not behavior, so analysis of runtime policy would require the omitted source files.
