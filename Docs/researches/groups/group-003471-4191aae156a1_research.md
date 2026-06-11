## `sources/bpf-next/drivers/vfio/pci/vfio_pci_config.c`
- Purpose: virtualizes PCI config space for VFIO PCI devices by splitting access into per-capability permission models, mixing hardware passthrough with emulated `vconfig` state.
- Important symbols: `struct perm_bits` is the core policy object (`virt`, `write`, `readfn`, `writefn`); shared tables `cap_perms[]`, `ecap_perms[]`, `unassigned_perms`, `virt_perms`; init/teardown via `vfio_pci_init_perm_bits()` and `vfio_pci_uninit_perm_bits()`.
- Core flow: `vfio_config_init()` allocates `pci_config_map` and `vconfig`, snapshots the standard header, discovers standard/ext capabilities with `vfio_cap_init()` / `vfio_ecap_init()`, then `vfio_pci_config_rw[_single]()` dispatches each aligned access chunk to the right permission handler.
- Virtualization hotspots: BARs are always virtualized and lazily fixed up by `vfio_bar_fixup()`; `PCI_COMMAND` handling in `vfio_basic_config_write()` coordinates `memory_lock`, BAR restore after backdoor reset, dma-buf revoke/restore, and INTx disable emulation; PM, VPD, MSI, PCIe FLR, AF FLR each have capability-specific write handlers.
- Dependencies/integration: tightly coupled to `vfio_pci_core_device` fields (`vconfig`, `pci_config_map`, `rbar`, `msi_perm`, `memory_lock`, `bardirty`, `virq_disabled`, `irq_type`) plus helpers from core/intrs/dmabuf (`vfio_pci_zap_and_down_write_memory_lock()`, `vfio_pci_dma_buf_move()`, `vfio_pci_intx_mask()`).
- Risks/study notes: many behaviors depend on exact PCI capability layout and partial-read/write alignment; hidden/unknown capabilities are intentionally exposed as raw or synthetic regions; reset/power transitions can silently invalidate hardware state, so BAR restore and PM save/restore paths are critical to correctness.

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_core.c`
- Purpose: main VFIO PCI core device implementation covering enable/disable lifecycle, VFIO ioctls, runtime PM, mmap, hot reset orchestration, SR-IOV token enforcement, and device registration.
- Important symbols: module parameters as globals `nointxmask`, `disable_vga`, `disable_idle_d3`; lifecycle entry points `vfio_pci_core_enable()`, `vfio_pci_core_disable()`, `vfio_pci_core_register_device()`, `vfio_pci_core_unregister_device()`; ioctl/read/write/mmap entry points exported for derived drivers.
- IOCTL surface: `vfio_pci_core_ioctl()` handles device info, region/IRQ info, IRQ setup, reset, hot reset, ioeventfd; `vfio_pci_core_ioctl_feature()` adds low-power entry/exit, VF token update, and dma-buf feature plumbing.
- Power/reset integration: `vfio_pci_set_power_state()` wraps PCI PM with save/restore for NoSoftRst devices; runtime PM feature paths toggle `pm_runtime_engaged` and wake eventfds; reset paths consistently force D0, zap BAR mappings, coordinate dma-buf revocation, and may escalate from FLR to slot/bus reset via `vfio_pci_dev_set_*`.
- Device grouping/security: dev_set assignment chooses PF/root/slot/bus granularity for reset domains; hot reset eligibility requires all affected PCI devices be inside the same VFIO-owned set/group/iommufd context; SR-IOV VF access is gated by shared UUID token matching in `vfio_pci_core_match_token_uuid()`.
- Risks/study notes: locking is non-trivial (`dev_set->lock`, `memory_lock`, `igate`, runtime PM refs, PCI device locks); several paths assume reset/power side effects can happen outside VFIO, so saved-state restoration and `needs_reset` bookkeeping are easy places for regressions.

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_dmabuf.c`
- Purpose: exports VFIO PCI BAR-backed peer-to-peer dma-bufs and manages revocation when BAR memory becomes inaccessible.
- Important symbols: private object `struct vfio_pci_dma_buf`; dma-buf ops `vfio_pci_dmabuf_ops`; feature entry `vfio_pci_core_feature_dma_buf()`; helper exports `vfio_pci_dma_buf_iommufd_map()`, `vfio_pci_core_fill_phys_vec()`, `vfio_pci_core_get_dmabuf_phys()`.
- Core flow: userspace requests `VFIO_DEVICE_FEATURE_DMA_BUF`, passes BAR-relative page-aligned ranges, driver resolves physical vectors through `pci_ops->get_dmabuf_phys`, exports a dma-buf, and tracks it on `vdev->dmabufs` under `memory_lock`.
- Dependencies/integration: relies on P2PDMA provider discovery, dma-resv locking, `vfio_device_try_get_registration()` lifetime pinning, and `__vfio_pci_memory_enabled()` to decide initial `revoked` state; core power/config code calls `vfio_pci_dma_buf_move()` and `vfio_pci_dma_buf_cleanup()`.
- Revocation model: `revoked` blocks new attach/map; `vfio_pci_dma_buf_move()` invalidates mappings and waits for outstanding map refs via `kref`/`completion`; `cleanup()` detaches dma-bufs from the device before device teardown.
- Risks/study notes: multi-range iommufd fast path is explicitly unsupported; revoke/unrevoke sequencing is delicate because it mixes file liveness, dma-resv invalidation, and completion waits under `memory_lock`.

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_igd.c`
- Purpose: Intel IGD-specific VFIO extension exposing OpRegion and selected host/LPC config space as extra read-only VFIO regions while virtualizing the OpRegion base config register.
- Important symbols: `vfio_pci_igd_opregion_init()`, `vfio_pci_igd_cfg_init()`, region ops `vfio_pci_igd_regops` and `vfio_pci_igd_cfg_regops`, helper `vfio_pci_is_intel_display()`.
- OpRegion behavior: maps physical OpRegion from config offset `0xfc`, validates signature, optionally maps extended VBT, and rewrites exposed version/RVDA fields in `vfio_pci_igd_rw()` so guest sees a contiguous region even when host VBT is split.
- Config-region behavior: registers read-only host bridge and LPC bridge config regions for Intel platform firmware access, using direct `pci_user_read_config_*()` reads with alignment-aware copying.
- Dependencies/integration: hooks into `vfio_pci_core_register_dev_region()` and marks `vdev->pci_config_map[0xfc..]` as `PCI_CAP_ID_INVALID_VIRT` so generic config access returns the virtualized OpRegion pointer.
- Risks/study notes: code assumes fixed domain/bus/slot topology for host/LPC bridges (`0000:00:00.0`, `0000:00:1f.0`); OpRegion version patching is subtle and specifically compensates for the 2.0 vs 2.1 RVDA semantic mismatch.

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_intrs.c`
- Purpose: interrupt backend for VFIO PCI, covering INTx, MSI, MSI-X, ERR, and REQ eventfd registration and signaling.
- Important symbols: `struct vfio_pci_irq_ctx`; top-level dispatcher `vfio_pci_set_irqs_ioctl()`; INTx helpers `vfio_pci_intx_mask()`, `vfio_pci_intx_unmask()`; MSI helpers `vfio_msi_enable()`, `vfio_msi_set_vector_signal()`, `vfio_msi_disable()`.
- INTx model: supports physical masking through PCI 2.3 `DisINTx` or IRQ chip disable fallback; virtual INTx disable in config space feeds the same state; eventfd signaling is split from masking to avoid deadlock with eventfd wait queues.
- MSI/MSI-X model: vector allocation uses `pci_alloc_irq_vectors()` and dynamic MSI-X re-allocation when supported; each vector can bind/unbind its own eventfd and optionally reprogram cached MSI-X message state before `request_irq()`.
- Dependencies/integration: depends on `vdev->irq_type`, `virq_disabled`, `pci_2_3`, `nointx`, `ctx` xarray, and `memory_lock` helpers for safe MSI-X writes and BAR accessibility; core ioctl layer serializes most setup under `igate`.
- Risks/study notes: state transitions are easy to break because irq delivery mode is global per-device while eventfds are per-vector; MSI mask/unmask actions are not implemented, and INTx correctness relies on careful coordination between interrupt handler, config-space emulation, and virqfd threads.

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_priv.h`
- Purpose: private header tying the VFIO PCI core split files together and providing config-dependent stubs.
- Important symbols: special config-map tags `PCI_CAP_ID_INVALID` and `PCI_CAP_ID_INVALID_VIRT`; ioeventfd cap `VFIO_PCI_IOEVENTFD_MAX`; `struct vfio_pci_ioeventfd`; declarations for config, rdwr, IRQ, PM, IGD, zdev, and dma-buf helpers.
- Configuration role: `#ifdef CONFIG_VFIO_PCI_VGA`, `CONFIG_VFIO_PCI_IGD`, `CONFIG_VFIO_PCI_ZDEV_KVM`, and `CONFIG_VFIO_PCI_DMABUF` decide whether subsystems are compiled in or replaced with inline `-EINVAL`/`-ENODEV`/`-ENOTTY` fallbacks.
- Integration: central contract between `vfio_pci_core.c` and helper translation units; also exposes `vfio_pci_core_feature_dma_buf()` and `vfio_pci_zdev_*()` hooks used only when optional backends are enabled.
- Risks/study notes: the inline stubs make feature availability entirely Kconfig-driven, so call sites often treat `-ENODEV`/`-ENOTTY` as “feature absent” rather than “runtime failure.”

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_rdwr.c`
- Purpose: generic MMIO/I/O-port/VGA access engine plus ioeventfd registration for BAR writes.
- Important symbols: endian-selecting `vfio_ioread*`/`vfio_iowrite*` macros; exported helpers `vfio_pci_core_ioread*`, `vfio_pci_core_iowrite*`, `vfio_pci_core_do_io_rw()`, `vfio_pci_core_setup_barmap()`, `vfio_pci_bar_rw()`, `vfio_pci_vga_rw()`, `vfio_pci_ioeventfd()`.
- Access model: all reads/writes are chunked to the widest aligned width allowed; excluded subranges are synthesized as read `0xFF` / dropped writes, used for MSI-X tables and ROM padding.
- BAR integration: `vfio_pci_bar_rw()` handles normal BARs and ROM specially, respects memory-enable gating for MMIO, avoids qword ROM access, and masks off MSI-X table space from direct userspace access.
- VGA/ioeventfd integration: VGA path maps legacy apertures via `ioremap`/`ioport_map` and arbitrates with VGA core; ioeventfds attach eventfd-triggered posted writes to BAR offsets, bounded by `VFIO_PCI_IOEVENTFD_MAX`.
- Risks/study notes: memory-enabled checks are lock-protected and must stay consistent with config-space emulation; ioeventfd explicitly forbids writes into MSI-X tables and 8-byte events, so any consumer assuming full BAR coverage will be surprised.

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_zdev.c`
- Purpose: s390 zPCI-specific VFIO augmentation, mainly exposing extra device-info capabilities and KVM registration hooks.
- Important symbols: capability builders `zpci_base_cap()`, `zpci_group_cap()`, `zpci_util_cap()`, `zpci_pfip_cap()`; exported integration hooks `vfio_pci_info_zdev_add_caps()`, `vfio_pci_zdev_open_device()`, `vfio_pci_zdev_close_device()`.
- Integration role: `vfio_pci_core_ioctl_get_info()` asks this file to append zPCI capabilities when `to_zpci(pdev)` succeeds; core enable/disable call open/close hooks to register/unregister with `zpci_kvm_hook` if a KVM is attached.
- Dependencies: s390-only headers and types (`struct zpci_dev`, CLP constants, `vfio_zdev.h`, `kvm_host.h`); gated by `CONFIG_VFIO_PCI_ZDEV_KVM` in the private header.
- Risks/study notes: minimal logic, but all data is architecture-specific ABI; capability versions are explicit and likely user-visible, so changes here are migration/uAPI sensitive.

## `sources/bpf-next/drivers/vfio/pci/virtio/Kconfig`
- Purpose: defines Kconfig switches for the virtio-specific VFIO PCI driver variant.
- Important configuration: `VIRTIO_VFIO_PCI` depends on `VIRTIO_PCI` and selects `VFIO_PCI_CORE`; `VIRTIO_VFIO_PCI_ADMIN_LEGACY` depends on both `VIRTIO_VFIO_PCI` and `VIRTIO_PCI_ADMIN_LEGACY`, default `y`.
- Integration role: base option enables a migration-capable VFIO driver for virtio VF devices; legacy option layers transitional/legacy I/O emulation on top for supported virtio-net VFs.
- Risks/study notes: help text explicitly warns that migration depends on PF-side virtio extensions and iommufd dirty tracking, so enabling the module does not imply functionality on arbitrary virtio VFs.

## `sources/bpf-next/drivers/vfio/pci/virtio/Makefile`
- Purpose: build rules for the virtio VFIO PCI module.
- Important configuration: always builds `main.o` and `migrate.o` under `CONFIG_VIRTIO_VFIO_PCI`; conditionally adds `legacy_io.o` when `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY` is enabled.
- Integration role: reflects the source split between generic probe/registration, migration backend, and optional legacy I/O emulation.
- Study notes: no hidden build indirection; migration support is unconditional inside the module, legacy I/O is the only optional object.

## `sources/bpf-next/drivers/vfio/pci/virtio/common.h`
- Purpose: shared internal definitions for the virtio-specific VFIO PCI driver.
- Important symbols: migration file/buffer state machines via `enum virtiovf_migf_state`, `enum virtiovf_load_state`; stream record header `struct virtiovf_migration_header`; device wrapper `struct virtiovf_pci_core_device` embedding `struct vfio_pci_core_device`.
- Legacy I/O state: under `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY`, stores virtual BAR0 buffer, mutex, notify BAR info, and cached virtual PCI config fields (`pci_base_addr_0`, `pci_cmd`).
- Migration state: flags `migrate_cap`, `deferred_reset`; locks `state_mutex`, `reset_lock`; active save/restore files `resuming_migf` and `saving_migf`.
- Integration role: defines the interfaces exported between `main.c`, `legacy_io.c`, and `migrate.c`.
- Risks/study notes: the migration path relies on several layered states at once: VFIO migration state, per-file load/save state, and deferred reset handling.

## `sources/bpf-next/drivers/vfio/pci/virtio/legacy_io.c`
- Purpose: emulates a legacy/transitional BAR0 and selected PCI config semantics for supported virtio-net VFs that expose admin-based legacy I/O instead of a real BAR0.
- Important symbols: `virtiovf_pci_bar0_rw()` dispatches BAR0 accesses; `virtiovf_pci_read_config()` and `virtiovf_pci_write_config()` patch config-space reads/writes; setup helpers `virtiovf_read_notify_info()`, `virtiovf_init_legacy_io()`, `virtiovf_open_legacy_io()`.
- Emulation details: BAR0 reads/writes are split between queue notify MMIO (`notify_addr`) and admin commands for common/device config regions; config reads force transitional IDs/revision/vendor/subsystem values and synthesize BAR0 as I/O space.
- Dependencies/integration: wraps generic VFIO PCI read/write/ioctl region-info entry points and uses `vfio_pci_core_ioread16/iowrite16()` plus `vfio_pci_core_range_intersect_range()` to patch only overlapping bytes.
- Feature gating: `virtiovf_support_legacy_io()` currently restricts support to virtio-net device ID `0x1041`, admin legacy I/O capability present, and no real BAR0.
- Risks/study notes: the emulated config shadow (`pci_cmd`, `pci_base_addr_0`) is partially maintained from guest writes, so reset handling (`virtiovf_legacy_io_reset_done()`) must clear it or guest-visible state drifts from device reality.

## `sources/bpf-next/drivers/vfio/pci/virtio/main.c`
- Purpose: module entry point for the virtio-specific VFIO PCI driver, selecting the right `vfio_device_ops` variant per device capabilities.
- Important symbols: three ops tables `virtiovf_vfio_pci_ops`, `virtiovf_vfio_pci_lm_ops`, `virtiovf_vfio_pci_tran_lm_ops`; probe/remove pair `virtiovf_pci_probe()` / `virtiovf_pci_remove()`; AER reset callback `virtiovf_pci_aer_reset_done()`.
- Probe logic: only VFs are eligible for specialized modes; legacy-I/O support picks transitional LM ops, migration-only support picks LM ops, otherwise generic VFIO PCI ops are used; `virtiovf_set_migratable()` is called when device parts admin support exists.
- Lifecycle integration: open path always enters generic core enable, may open legacy I/O state, opens migration state, then finishes generic enable; close path either adds migration cleanup or uses generic close directly depending on selected ops table.
- Dependencies: VFIO PCI core, virtio PCI admin helpers, legacy I/O module, migration module.
- Risks/study notes: behavioral differences come from ops-table selection rather than scattered conditionals, so understanding which ops table probe selects is essential before tracing any runtime path.

## `sources/bpf-next/drivers/vfio/pci/virtio/migrate.c`
- Purpose: implements VFIO migration uAPI for virtio VFs using virtio admin “device parts” objects, including stop-copy, pre-copy, resume, and P2P sub-states.
- Important symbols: buffer/page helpers around `struct virtiovf_data_buffer`; migration file implementations `virtiovf_save_fops` and `virtiovf_resume_fops`; state machine drivers `virtiovf_pci_set_device_state()`, `virtiovf_pci_step_device_state_locked()`, `virtiovf_pci_get_device_state()`, `virtiovf_pci_get_data_size()`.
- Save path: creates GET-type admin object IDs, fetches device-parts size/data into SG-backed buffers, prepends `struct virtiovf_migration_header`, and exposes a stream file; pre-copy uses rate-limited metadata polling and returns `-ENOMSG` as temporary EOF.
- Resume path: creates SET-type admin objects, parses stream headers, accumulates chunk data into SG buffers prefixed with a resource-object command header, then pushes chunks with `virtio_pci_admin_dev_parts_set()`.
- Reset/locking integration: `deferred_reset` plus `state_mutex`/`reset_lock` avoid ABBA deadlocks with higher VFIO reset flows; reset completion disables active migration FDs and returns migration state to running.
- Risks/study notes: this is the densest logic in the subset; correctness depends on synchronized transitions among VFIO migration states, per-file stream states, SG bookkeeping, and admin object lifetime. The file format is explicitly kernel-defined and tagged for forward compatibility, so header/tag handling is ABI-relevant.

## `sources/bpf-next/drivers/vfio/pci/xe/Kconfig`
- Purpose: Kconfig entry for an Intel Xe-specific VFIO PCI driver.
- Important configuration: `XE_VFIO_PCI` depends on `DRM_XE && PCI_IOV` and selects `VFIO_PCI_CORE`.
- Integration role: declares that the Xe-specific driver extends generic VFIO PCI with migration uAPI for Intel Graphics SR-IOV VFs supported by Xe.
- Study notes: this file only exposes build-time availability; no implementation details are present in the provided subset.

## `sources/bpf-next/drivers/vfio/pci/xe/Makefile`
- Purpose: build rule for the Xe VFIO PCI module.
- Important configuration: `xe-vfio-pci.o` is built from `main.o` when `CONFIG_XE_VFIO_PCI` is enabled.
- Integration role: indicates a single-source implementation for the Xe-specific VFIO driver in this tree slice.
- Study notes: no conditional subfeatures are visible here beyond the top-level Kconfig switch.
