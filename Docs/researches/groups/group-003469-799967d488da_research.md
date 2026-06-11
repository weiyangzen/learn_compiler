## `sources/bpf-next/drivers/vdpa/vdpa_user/vduse_dev.c`
- Purpose: core VDUSE implementation that exposes `/dev/vduse/control` and per-device `/dev/vduse/$DEVICE`, brokers requests/responses between kernel vDPA and a userspace device backend, manages virtqueues, IOTLB/bounce mappings, and registers a vDPA management device.
- Important symbols/config: `struct vduse_dev`, `struct vduse_virtqueue`, `struct vduse_as`, `struct vduse_vq_group`; API/version guards around `VDUSE_API_VERSION_1`; limits like `VDUSE_DEV_MAX_*`, `VDUSE_BOUNCE_SIZE`, `VDUSE_IOVA_SIZE`, default `msg_timeout`; `vduse_vdpa_config_ops` and `vduse_map_ops` are the main kernel-facing integration tables.
- Dependencies/integration: depends heavily on vDPA core (`vdpa_alloc_device`, `_vdpa_register_device`), virtio/vhost UAPI structs, eventfd, workqueues, IDR/minor management, and the local IOVA-domain helpers (`vduse_domain_*`). Userspace talks through read/write/ioctl on the device fd; kernel vDPA users talk through `vdpa_config_ops`.
- Risks: many concurrency domains (`msg_lock`, `irq_lock`, `rwsem`, per-group `as_lock`, per-AS `mem_lock`) and async work injection paths; timeouts in `vduse_dev_msg_sync()` permanently mark the device broken; user memory pin/unpin and bounce-map lifecycle are easy places for leaks or stale mappings; ioctl handling is version-sensitive and rejects nonzero reserved fields.
- Study notes: the file is organized around three planes: control-device creation/destruction, per-device userspace RPC/message pump, and vDPA datapath/DMA mapping callbacks. Follow `VDUSE_CREATE_DEV` -> `vdpa_dev_add()` -> `vduse_dev_init_vdpa()` for bring-up, and `vduse_dev_ioctl()` for runtime userspace operations.

## `sources/bpf-next/drivers/vdpa/virtio_pci/Makefile`
- Purpose: builds the virtio-pci based vDPA bridge as `vp_vdpa.o` when `CONFIG_VP_VDPA` is enabled.
- Important symbols/config: single object selection `obj-$(CONFIG_VP_VDPA) += vp_vdpa.o`.
- Dependencies/integration: ties the directory to Kbuild and makes `vp_vdpa.c` the only implementation unit here.
- Risks: none in code logic; feature presence is entirely config-gated.
- Study notes: useful as the build entry point for tracing when the virtio-pci bridge is compiled into the kernel or module set.

## `sources/bpf-next/drivers/vdpa/virtio_pci/vp_vdpa.c`
- Purpose: wraps a modern virtio-pci device as a vDPA device and management device, translating vDPA ops into virtio PCI common/notify/config capability accesses.
- Important symbols/config: `struct vp_vdpa`, `struct vp_vring`, `struct vp_vdpa_mgmtdev`; `vp_vdpa_ops` implements vDPA callbacks; `vp_vdpa_request_irq()` allocates MSI-X vectors lazily when `DRIVER_OK` is set; queue max is hardcoded as `VP_VDPA_QUEUE_MAX`.
- Dependencies/integration: depends on `virtio_pci_modern` helpers (`vp_modern_*`, `vp_ioread*`, `vp_iowrite*`), PCI IRQ vector management, and vDPA mgmt registration. `probe()` registers only a management device; actual vDPA device creation happens in `.dev_add`.
- Risks: live migration/state save is intentionally unsupported except trivial initial-state acceptance; IRQ allocation is deferred and tied to callback presence; queue notification address mapping failure aborts device creation.
- Study notes: key flow is `vp_vdpa_probe()` -> `vdpa_mgmtdev_register()` -> `vp_vdpa_dev_add()` -> `_vdpa_register_device()`. Compare `set_status/reset` with IRQ setup/teardown to understand lifecycle coupling.

## `sources/bpf-next/drivers/vfio/Kconfig`
- Purpose: top-level VFIO configuration menu controlling legacy group/container mode, device cdev mode, noiommu, virqfd, debugfs, and bus-specific subdrivers.
- Important symbols/config: `VFIO`, `VFIO_DEVICE_CDEV`, `VFIO_GROUP`, `VFIO_CONTAINER`, `VFIO_NOIOMMU`, `VFIO_VIRQFD`, `VFIO_DEBUGFS`; notable dependency shaping around `IOMMUFD`, `SPAPR_TCE_IOMMU`, and automatic selection of `VFIO_IOMMU_TYPE1`.
- Dependencies/integration: pulls in sub-Kconfigs for PCI, platform, mdev, fsl-mc, and cdx; determines whether the core builds legacy `/dev/vfio/vfio`, group nodes, or the newer `/dev/vfio/devices/vfioX`.
- Risks: config combinations materially change user ABI paths and available security models; `VFIO_NOIOMMU` explicitly enables insecure operation and taints the kernel.
- Study notes: read this before the code; it explains why `container.c`, `group.c`, and `device_cdev.c` may or may not be present in a given build.

## `sources/bpf-next/drivers/vfio/Makefile`
- Purpose: Kbuild manifest for the VFIO core and optional subcomponents.
- Important symbols/config: `vfio-y += vfio_main.o`; optional pieces keyed by `CONFIG_VFIO_DEVICE_CDEV`, `CONFIG_VFIO_GROUP`, `CONFIG_IOMMUFD`, `CONFIG_VFIO_CONTAINER`, `CONFIG_VFIO_VIRQFD`, `CONFIG_VFIO_DEBUGFS`; separate objects for IOMMU backends and subdirectories.
- Dependencies/integration: shows the split between always-built core, legacy container/group path, cdev path, and bus drivers.
- Risks: build-time feature gating can easily hide code paths when debugging runtime behavior.
- Study notes: useful map for understanding which `.c` files participate in a given kernel config.

## `sources/bpf-next/drivers/vfio/cdx/Kconfig`
- Purpose: enables VFIO support for CDX bus devices.
- Important symbols/config: `CONFIG_VFIO_CDX`, depends on `CDX_BUS`, selects `EVENTFD`.
- Dependencies/integration: this is the config gate for the CDX VFIO driver in `drivers/vfio/cdx/`.
- Risks: none in logic; operational behavior depends on CDX bus presence.
- Study notes: the help text confirms this is the VFIO path for CDX device passthrough.

## `sources/bpf-next/drivers/vfio/cdx/Makefile`
- Purpose: builds the CDX VFIO driver and conditionally its MSI interrupt support.
- Important symbols/config: `vfio-cdx-objs := main.o`; `intr.o` only when `CONFIG_GENERIC_MSI_IRQ`.
- Dependencies/integration: separates generic VFIO/CDX device plumbing from optional interrupt implementation.
- Risks: IRQ ioctls degrade to stubs when generic MSI IRQ support is absent.
- Study notes: pair with `private.h` to see how the no-`CONFIG_GENERIC_MSI_IRQ` fallback works.

## `sources/bpf-next/drivers/vfio/cdx/intr.c`
- Purpose: implements VFIO IRQ programming for CDX devices using MSI and eventfd triggers.
- Important symbols/config: `vfio_cdx_msi_enable/disable`, `vfio_cdx_msi_set_vector_signal`, `vfio_cdx_set_msi_trigger`; handler `vfio_cdx_msihandler()` simply signals the bound eventfd.
- Dependencies/integration: relies on CDX MSI helpers (`cdx_enable_msi`, `msi_domain_alloc_irqs`, `msi_get_virq`) and the `vfio_irq_set` action/flag model. Called from `main.c` via `vfio_cdx_set_irqs_ioctl()`.
- Risks: partial block programming rollback is manual; per-vector teardown must free IRQ, name, and eventfd ref in the right order; trigger-only semantics are supported, other actions are rejected.
- Study notes: the code assumes a single IRQ index representing all MSI vectors, with range programming inside that index.

## `sources/bpf-next/drivers/vfio/cdx/main.c`
- Purpose: VFIO group device driver for CDX bus devices, exposing resource regions, optional MSI IRQs, bus-master feature control, reset, and mmap.
- Important symbols/config: `vfio_cdx_open_device()` snapshots resource descriptors into `vdev->regions`; ioctls include `VFIO_DEVICE_GET_INFO`, `GET_IRQ_INFO`, `SET_IRQS`, `RESET`; `vfio_cdx_mmap()` uses a 40-bit offset scheme via `VFIO_CDX_OFFSET_SHIFT`.
- Dependencies/integration: depends on CDX core APIs (`cdx_dev_reset`, `cdx_clear_master`, `cdx_set_master`, resource arrays) and VFIO physical iommufd attach helpers.
- Risks: region mmaps are only allowed for page-aligned resources; bus-master feature ioctl is only present if `cdx_clear_master()` succeeded at open; IRQ count is exposed as a single VFIO index even though multiple MSI vectors may exist.
- Study notes: open/reset/close are significant here because `open_device()` both builds the VFIO region table and probes whether bus-master enable/disable control is supported.

## `sources/bpf-next/drivers/vfio/cdx/private.h`
- Purpose: shared private definitions for the CDX VFIO driver.
- Important symbols/config: `VFIO_CDX_OFFSET_SHIFT`, `vfio_cdx_index_to_offset()`, `struct vfio_cdx_irq`, `struct vfio_cdx_region`, `struct vfio_cdx_device`, `BME_SUPPORT`.
- Dependencies/integration: bridges `main.c` and `intr.c`; compile-time stubs disable IRQ support cleanly when `CONFIG_GENERIC_MSI_IRQ` is absent.
- Risks: the offset encoding is ABI-relevant for mmap and region addressing; the conditional stubs change runtime ioctl behavior to `-EINVAL`.
- Study notes: read this first to understand the per-device state layout and region/IRQ indexing scheme.

## `sources/bpf-next/drivers/vfio/container.c`
- Purpose: implements the legacy VFIO container `/dev/vfio/vfio`, IOMMU driver registration, container/group attachment, and container-scoped DMA helper dispatch.
- Important symbols/config: `struct vfio_container`; driver registry via `vfio_register_iommu_driver()`; built-in `vfio_noiommu_ops`; main ioctls `VFIO_GET_API_VERSION`, `CHECK_EXTENSION`, `SET_IOMMU`.
- Dependencies/integration: groups attach through `vfio_container_attach_group()` from `group.c`; backend IOMMU drivers plug in via `struct vfio_iommu_driver_ops`; device helpers (`pin_pages`, `dma_rw`) forward into the selected IOMMU driver.
- Risks: container privilege is intentionally coupled to having groups attached; noiommu and real-IOMMU groups must not mix; attach/unwind logic across multiple groups must stay symmetric.
- Study notes: this file is the legacy mediation layer; the newer cdev+iommufd path bypasses most of it. Follow `SET_IOMMU` and `vfio_group_detach_container()` for lifecycle edges.

## `sources/bpf-next/drivers/vfio/debugfs.c`
- Purpose: exposes VFIO migration state/features in debugfs when enabled.
- Important symbols/config: root `debug/vfio`; per-device `migration/state` and `migration/features`; helpers `vfio_device_debugfs_init/exit()`.
- Dependencies/integration: only meaningful for devices with `vdev->mig_ops`; reads migration state via `migration_get_state()` and flags via `migration_flags`/`log_ops`.
- Risks: debugfs is diagnostic-only, but assumes migration ops are valid; unsupported states are printed as `Invalid`.
- Study notes: small but useful for confirming migration capability wiring without userspace ioctls.

## `sources/bpf-next/drivers/vfio/device_cdev.c`
- Purpose: implements the newer VFIO per-device character device open path and iommufd bind/attach/detach ioctls.
- Important symbols/config: `vfio_init_device_cdev()`, `vfio_device_fops_cdev_open()`, `vfio_df_ioctl_bind_iommufd()`, `vfio_df_ioctl_attach_pt()`, `vfio_df_ioctl_detach_pt()`; allocates `device_devt` in `vfio_cdev_init()`.
- Dependencies/integration: tightly coupled to VFIO core device-file helpers (`vfio_allocate_device_file`, `vfio_df_open/close`) and iommufd (`iommufd_ctx_from_fd`, device attach ops). Token UUID validation is delegated to the device driver via `match_token_uuid`.
- Risks: bind is only valid for cdev-backed files, not group-backed ones; access is intentionally blocked until `BIND_IOMMUFD` finishes; cleanup order around KVM ref, iommufd ref, and group blocking matters.
- Study notes: this is the main entry point for the non-legacy VFIO API. The access-grant memory ordering comments are ABI-significant for read/write/ioctl/mmap gating.

## `sources/bpf-next/drivers/vfio/fsl-mc/Kconfig`
- Purpose: config gate for VFIO support on NXP/Freescale Management Complex (fsl-mc) devices.
- Important symbols/config: `CONFIG_VFIO_FSL_MC`, depends on `FSL_MC_BUS`, selects `EVENTFD`.
- Dependencies/integration: enables the fsl-mc VFIO bus driver and interrupt support.
- Risks: none in-file.
- Study notes: the help text frames it as passthrough support for DPAA2/fsl-mc objects.

## `sources/bpf-next/drivers/vfio/fsl-mc/Makefile`
- Purpose: builds the fsl-mc VFIO driver from core and interrupt units.
- Important symbols/config: `vfio-fsl-mc-y := vfio_fsl_mc.o vfio_fsl_mc_intr.o`.
- Dependencies/integration: both files always build together when `CONFIG_VFIO_FSL_MC` is on.
- Risks: none in logic.
- Study notes: useful to know interrupt handling is not optional here.

## `sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc.c`
- Purpose: VFIO group driver for fsl-mc devices, including region exposure, command-portal read/write access, IRQ ioctl plumbing, reset, mmap, and DPRC container-specific handling.
- Important symbols/config: `vfio_fsl_mc_open_device()`, `vfio_fsl_mc_reset_device()`, `vfio_fsl_mc_read/write()` enforce 64-byte portal accesses, `vfio_fsl_mc_bus_notifier()` manages driver override for devices inside a DPRC, `vfio_fsl_mc_ops` advertises physical iommufd attach helpers.
- Dependencies/integration: depends on fsl-mc APIs (`dprc_*`, `fsl_mc_obj_*`, `fsl_mc_allocate_irqs`, container scan/remove helpers) and local interrupt helpers from `vfio_fsl_mc_intr.c`.
- Risks: read/write ABI is intentionally narrow (`count == 64`, `off == 0`); DPRC devices have container-scoped side effects and notifier-driven override behavior; region `ioaddr` mappings are lazily created and cleaned per-open.
- Study notes: distinguish DPRC container devices from non-DPRC objects; much of the special logic, including reset and bus notifier usage, only applies to DPRCs.

## `sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc_intr.c`
- Purpose: interrupt allocation, eventfd trigger hookup, and cleanup for fsl-mc VFIO devices.
- Important symbols/config: `vfio_fsl_mc_irqs_allocate()`, `vfio_set_trigger()`, `vfio_fsl_mc_set_irq_trigger()`, `vfio_fsl_mc_irqs_cleanup()`.
- Dependencies/integration: uses fsl-mc IRQ pool allocation/free APIs and is invoked from the main ioctl path under `vdev->igate`.
- Risks: IRQ pool population is serialized through `vdev->vdev.dev_set->lock`; only one interrupt per IRQ index is exposed; freeing/retaining `trigger` and `name` must stay balanced.
- Study notes: unlike CDX MSI blocks, this model is one eventfd per IRQ index, count fixed to 1 in exposed VFIO IRQ info.

## `sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc_private.h`
- Purpose: private state definitions and region offset macros for the fsl-mc VFIO driver.
- Important symbols/config: `VFIO_FSL_MC_OFFSET_SHIFT/MASK`, `VFIO_FSL_MC_OFFSET_TO_INDEX`, `struct vfio_fsl_mc_irq`, `struct vfio_fsl_mc_region`, `struct vfio_fsl_mc_device`.
- Dependencies/integration: shared between the main and interrupt source files.
- Risks: offset encoding is part of userspace-visible region access semantics.
- Study notes: the region structure includes cached `ioaddr`, explaining why the main file can lazily `ioremap()` regions for portal access.

## `sources/bpf-next/drivers/vfio/group.c`
- Purpose: implements VFIO group devices `/dev/vfio/$GROUP`, group/container/iommufd binding, per-group device-fd creation, and group lifetime management.
- Important symbols/config: `struct vfio_group` lifecycle via `vfio_group_alloc/create/remove`; group ioctls `GET_DEVICE_FD`, `GET_STATUS`, `SET_CONTAINER`, `UNSET_CONTAINER`; `vfio_df_group_open/close()` bridge group fds to per-device files.
- Dependencies/integration: interfaces with `container.c` for legacy container mode, with iommufd compatibility helpers, and with VFIO core device registration lists. The class `vfio_class` creates group devnodes.
- Risks: multiple mutually exclusive ownership modes exist (`container`, `iommufd`, cdev device opens); noiommu groups are privileged and can taint the kernel; teardown must handle unplug races while sysfs/cdev naming stays unique.
- Study notes: this is the center of the legacy VFIO API. Follow `vfio_group_ioctl_set_container()` and `vfio_device_open_file()` for the user-facing control flow.

## `sources/bpf-next/drivers/vfio/iommufd.c`
- Purpose: common VFIO helpers for binding physical or emulated VFIO devices to iommufd and attaching IO address spaces/PASIDs.
- Important symbols/config: physical path `vfio_iommufd_physical_bind/unbind/attach_ioas/detach_ioas`; PASID variants; emulated path `vfio_iommufd_emulated_*`; `vfio_iommufd_get_dev_id()` and compat IOAS query helpers.
- Dependencies/integration: wraps exported iommufd APIs and is called from both group/cdev core paths and individual VFIO bus drivers that advertise these standard ops.
- Risks: attach state is tracked in `vdev->iommufd_attached`; PASID bookkeeping uses `ida` and must mirror actual iommufd attachments; noiommu devices intentionally bypass some bind/attach work.
- Study notes: this file is a policy-neutral bridge layer. Bus drivers often just point their `vfio_device_ops` at these helpers.

## `sources/bpf-next/drivers/vfio/mdev/Kconfig`
- Purpose: config symbol for mediated device core support.
- Important symbols/config: `CONFIG_VFIO_MDEV` is tristate with no extra prompt here.
- Dependencies/integration: gates the `drivers/vfio/mdev/` core objects.
- Risks: none in-file.
- Study notes: actual user-facing mediated-device behavior lives in the mdev core/sysfs code, not this Kconfig.

## `sources/bpf-next/drivers/vfio/mdev/Makefile`
- Purpose: Kbuild manifest for the mediated device core.
- Important symbols/config: `mdev-y := mdev_core.o mdev_sysfs.o mdev_driver.o`.
- Dependencies/integration: all three units are always included when `CONFIG_VFIO_MDEV` is enabled.
- Risks: none in logic.
- Study notes: good quick map of where registration, bus binding, and sysfs live.

## `sources/bpf-next/drivers/vfio/mdev/mdev_core.c`
- Purpose: core lifecycle for mediated device parents and mdev instances, including parent registration, device create/remove, and global mdev list tracking.
- Important symbols/config: `mdev_register_parent()/mdev_unregister_parent()`, `mdev_device_create()/mdev_device_remove()`, `mdev_device_release()`, parent `unreg_sem`, global `mdev_list`.
- Dependencies/integration: works with sysfs helpers from `mdev_sysfs.c` and bus driver plumbing from `mdev_driver.c`; mdev instances are ordinary devices on `mdev_bus_type`.
- Risks: create/remove races with parent unregister are controlled by `unreg_sem`; available instance accounting depends on whether the driver provides `get_available`; duplicate UUID detection is global across all parents.
- Study notes: `mdev_device_create()` is the key path behind the sysfs `create` attribute and shows the order: allocate device, set name, block against unregister, `device_add`, explicit driver attach, then sysfs links.

## `sources/bpf-next/drivers/vfio/mdev/mdev_driver.c`
- Purpose: defines the `mdev` bus behavior and register/unregister helpers for mediated device drivers.
- Important symbols/config: `mdev_bus_type`, `mdev_register_driver()`, `mdev_unregister_driver()`, trivial `mdev_match()` that always returns 0.
- Dependencies/integration: drivers do not auto-match; they are bound explicitly by `device_driver_attach()` from the core.
- Risks: no autoprobe means parent/type code must explicitly trigger driver binding or devices remain inert.
- Study notes: this explains why the core can safely create mdev devices without broad bus matching side effects.

## `sources/bpf-next/drivers/vfio/mdev/mdev_private.h`
- Purpose: shared internal declarations for the mediated device core.
- Important symbols/config: `mdev_bus_type`, `mdev_device_groups`, `to_mdev_type_attr`, `to_mdev_type`, and prototypes for parent/device sysfs helpers and create/remove functions.
- Dependencies/integration: included across all mdev source files.
- Risks: none directly; macro helpers are foundational for the custom kobject/sysfs plumbing.
- Study notes: concise header; mainly useful for understanding the split between type-level kobjects and device-level `struct device`.

## `sources/bpf-next/drivers/vfio/mdev/mdev_sysfs.c`
- Purpose: implements sysfs for mediated device types and instances, including `create`, `remove`, type attributes, and type/device symlink wiring.
- Important symbols/config: custom `struct mdev_type_attribute`; type attrs `create`, `device_api`, `name`, `available_instances`, optional `description`; per-device `remove`; `mdev_type_add/remove()` and `parent_create/remove_sysfs_files()`.
- Dependencies/integration: `create_store()` calls `mdev_device_create()`, `remove_store()` calls `mdev_device_remove()`. Type kobjects live under a parent’s `mdev_supported_types` kset.
- Risks: UUID parsing is strict; `remove_store()` uses `device_remove_file_self()` before deleting the device; type descriptions are conditional on `show_description`.
- Study notes: this file defines most of the user-facing mediated-device admin ABI, especially the sysfs topology and create/remove semantics.

## `sources/bpf-next/drivers/vfio/pci/Kconfig`
- Purpose: configuration menu for VFIO PCI core and PCI-specific variant drivers.
- Important symbols/config: `VFIO_PCI_CORE`, generic `VFIO_PCI`, optional `VFIO_PCI_VGA`, `VFIO_PCI_IGD`, `VFIO_PCI_ZDEV_KVM`, auto `VFIO_PCI_DMABUF`; submenus for mlx5, ISM, HiSilicon, pds, virtio, nvgrace-gpu, qat, xe.
- Dependencies/integration: `VFIO_PCI_CORE` selects `VFIO_VIRQFD` and `IRQ_BYPASS_MANAGER`; variant drivers generally select the core.
- Risks: feature availability differs substantially across arches (`S390`, `X86`) and device families.
- Study notes: read this before variant driver code to know whether a feature is generic PCI VFIO or device-family-specific.

## `sources/bpf-next/drivers/vfio/pci/Makefile`
- Purpose: Kbuild manifest for VFIO PCI core and PCI variant subdrivers.
- Important symbols/config: `vfio-pci-core-y`, optional zdev/dmabuf objects, generic `vfio-pci`, and subdirectory object inclusion for mlx5/ism/hisilicon/etc.
- Dependencies/integration: separates reusable PCI core from vendor/arch-specific wrappers.
- Risks: build configuration strongly determines which specialized driver overrides the generic VFIO PCI path.
- Study notes: useful for understanding that the variant drivers here layer on top of `vfio_pci_core`.

## `sources/bpf-next/drivers/vfio/pci/hisilicon/Kconfig`
- Purpose: config gate for the HiSilicon ACC VFIO PCI variant driver.
- Important symbols/config: `HISI_ACC_VFIO_PCI`, depends on ARM64 or 64-bit COMPILE_TEST, PCI MSI, and several HiSilicon crypto accelerator drivers; selects `VFIO_PCI_CORE`.
- Dependencies/integration: only available when the underlying HiSilicon QM accelerator ecosystem is present.
- Risks: migration support in code depends further on hardware version and PF driver availability, beyond this Kconfig.
- Study notes: the dependency list hints this is not a generic PCI wrapper but a specialized integration with active accelerator drivers.

## `sources/bpf-next/drivers/vfio/pci/hisilicon/Makefile`
- Purpose: builds the HiSilicon ACC VFIO PCI variant driver.
- Important symbols/config: single object `hisi_acc_vfio_pci.o`.
- Dependencies/integration: compile gate is `CONFIG_HISI_ACC_VFIO_PCI`.
- Risks: none in-file.
- Study notes: all logic is concentrated in one large source plus its header.

## `sources/bpf-next/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.c`
- Purpose: specialized VFIO PCI driver for HiSilicon accelerator VFs, adding live migration save/restore, migration debugfs, BAR2 access filtering, and PF/VF QM state coordination on top of `vfio_pci_core`.
- Important symbols/config: large migration state machine around `hisi_acc_vfio_pci_set_device_state()` and `struct hisi_acc_vf_migration_file`; hardware save/restore helpers `vf_qm_state_save()`, `vf_qm_load_data()`, `hisi_acc_check_int_state()`; dual modes `HW_ACC_MIG_VF_CTRL` vs `HW_ACC_MIG_PF_CTRL`; custom read/write/mmap/get-region paths restrict guest BAR2 view.
- Dependencies/integration: depends on HiSilicon QM/PF drivers (`hisi_*_get_pf_driver`, mailbox commands, QM registers), `vfio_pci_core`, VFIO migration ops, debugfs, anon inodes, and PCI AER callbacks. Probe selects migration-capable ops only when PF QM exists and hardware version is new enough.
- Risks: this is stateful and hardware-coupled code with many failure edges: migration data version matching, PF/VF synchronization, reset races, BAR exposure differences by hardware mode, and file-backed migration streams that must be disabled/fput safely. Several paths reuse shared `vf_qm` state under multiple mutexes.
- Study notes: separate the code into four themes: low-level QM register helpers, migration file read/write ABI, VFIO migration state transitions, and VFIO PCI wrapper hooks. The migration flow is unusually rich compared with typical VFIO PCI drivers.

## `sources/bpf-next/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.h`
- Purpose: private definitions for the HiSilicon ACC VFIO PCI migration driver.
- Important symbols/config: QM register offsets and polling constants; migration modes in `enum hw_drv_mode`; migration payload `struct acc_vf_data`; per-file state `struct hisi_acc_vf_migration_file`; per-device state `struct hisi_acc_vf_core_device`.
- Dependencies/integration: shared only by `hisi_acc_vfio_pci.c`, but its structs define the migration stream format and per-device runtime state.
- Risks: `struct acc_vf_data` is effectively a migration ABI blob; fields like `QM_MATCH_SIZE`, magic/version values, and DMA address packing must stay compatible with userspace migration data.
- Study notes: read this before the `.c` file; it clarifies which fields are “match” metadata versus full device-save state.

## `sources/bpf-next/drivers/vfio/pci/ism/Kconfig`
- Purpose: config gate for VFIO support for IBM ISM PCI devices on s390.
- Important symbols/config: `ISM_VFIO_PCI`, depends on `S390`, selects `VFIO_PCI_CORE`.
- Dependencies/integration: enables the ISM-specific VFIO PCI variant.
- Risks: arch-specific by design.
- Study notes: this variant exists because ISM devices need nonstandard zPCI access behavior.

## `sources/bpf-next/drivers/vfio/pci/ism/Makefile`
- Purpose: builds the ISM VFIO PCI variant from `main.o`.
- Important symbols/config: `obj-$(CONFIG_ISM_VFIO_PCI) += ism-vfio-pci.o`.
- Dependencies/integration: single-source driver.
- Risks: none in-file.
- Study notes: the implementation is concentrated in the one `main.c`.

## `sources/bpf-next/drivers/vfio/pci/ism/main.c`
- Purpose: s390-specific VFIO PCI variant for IBM ISM devices, overriding read/write and region layout to avoid MIO instructions and use store-block semantics required by the hardware.
- Important symbols/config: custom 48-bit offset encoding (`ISM_VFIO_PCI_OFFSET_SHIFT`); generated `ism_read{8,16,32,64}` helpers using `__zpci_load`; `ism_vfio_pci_do_io_w()` uses `__zpci_store_block`; custom region info and config/BAR rw dispatch.
- Dependencies/integration: layers on `vfio_pci_core` but overrides key data-path ops; depends on s390 zPCI internals (`struct zpci_dev`, `__zpci_load`, `__zpci_store_block`).
- Risks: write path is page-bound and capped by `zdev->maxstbl`; BAR addressing ABI differs from generic VFIO PCI (`OFFSET_SHIFT` 48 instead of the standard PCI VFIO layout); misuse of MIO would break device access, so the overrides are essential.
- Study notes: this is a good example of a VFIO PCI variant that changes userspace-visible region offsets and access semantics for hardware reasons, not just adds migration or quirks.

## `sources/bpf-next/drivers/vfio/pci/mlx5/Kconfig`
- Purpose: config gate for VFIO support for MLX5 PCI devices with migration support.
- Important symbols/config: `MLX5_VFIO_PCI`, depends on `MLX5_CORE`, selects `VFIO_PCI_CORE` and `IOMMUFD_DRIVER`.
- Dependencies/integration: enables the mlx5-specific VFIO PCI driver in this subtree.
- Risks: code is not shown here, but the Kconfig implies hard dependency on the newer iommufd driver model.
- Study notes: this is distinct from generic `vfio-pci`; the explicit `IOMMUFD_DRIVER` selection is a clue about its expected DMA binding model.

## `sources/bpf-next/drivers/vfio/pci/mlx5/Makefile`
- Purpose: builds the mlx5 VFIO PCI driver from `main.o` and `cmd.o`.
- Important symbols/config: `mlx5-vfio-pci-y := main.o cmd.o`.
- Dependencies/integration: indicates the driver is split between general logic and command handling.
- Risks: none in-file.
- Study notes: only build metadata is visible here; implementation details are outside this work item.
