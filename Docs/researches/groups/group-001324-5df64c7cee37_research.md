## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c`
- Purpose: top-level AMDGPU DRM PCI driver entrypoint. This visible portion defines KMS ABI versioning, module parameters, PCI ID matching, probe/remove/shutdown paths, PM callbacks, file operations, ioctl dispatch table, and module init/exit.
- Important symbols/config: `KMS_DRIVER_{MAJOR,MINOR,PATCHLEVEL}` is the user/kernel ABI marker for the KMS wrapper; `enum AMDGPU_DEBUG_MASK` drives per-device debug toggles via `amdgpu_init_debug_options()`. The file exports a very large module-param surface (`amdgpu_*`) covering VM, power, display, reset, scheduler, RAS, user queue, runtime PM, and legacy SI/CIK enablement.
- Device binding/integration: `pciidlist[]` maps PCI IDs to `CHIP_*`/flag tuples; `amdgpu_unsupported_pciidlist[]` hard-excludes older devices handled by other drivers. `amdgpu_pci_probe()` gates on firmware-only modeset rules, experimental-hardware opt-in, SME incompatibility on Raven, SI/CIK ownership with `radeon`, then allocates a DRM device and calls `amdgpu_driver_load_kms()`, `drm_dev_register()`, XCP registration, KFD client creation, fbdev client setup, and debugfs init.
- Power-management role: `amdgpu_pm_ops` wires system suspend/hibernate/runtime PM into `amdgpu_device_prepare/suspend/resume/complete`. Runtime suspend blocks on connected displays, active CRTCs/DPMS, live user queues, and non-empty rings before entering PX/BOCO/BACO/BAMACO-specific flows.
- Userspace ABI surface: `amdgpu_driver_kms_fops`, `amdgpu_drm_ioctl()`, and `amdgpu_ioctls_kms[]` expose GEM/VM/context/CS/info/userq ioctls. `amdgpu_drm_ioctl()` wraps all ioctls with runtime PM get/put, so ioctl reachability depends on device power state.
- Risks/study notes: the parameter matrix is large and many are `_unsafe`, so boot-time behavior is highly configuration-dependent. Probe/remove and PM paths combine DRM, PCI, ACPI, runtime PM, KFD, XCP, and fbdev sequencing; ordering bugs here can strand fences, prevent BACO entry, or race unplug/suspend. The PCI table and ASIC quirk table are pure data but are critical ABI/hardware enablement points.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.h`
- Purpose: small private header for driver-wide identity and public declarations used by other AMDGPU translation units.
- Important symbols/config: `DRIVER_AUTHOR`, `DRIVER_NAME`, `DRIVER_DESC` centralize module identity strings; `extern const struct drm_driver amdgpu_partition_driver;` exports the reduced-feature DRM driver variant.
- Dependencies: includes `linux/firmware.h`, `linux/platform_device.h`, and AMD shared definitions via `amd_shared.h`.
- Integration role: declares `amdgpu_drm_ioctl()` and `amdgpu_kms_compat_ioctl()`, which are referenced from DRM file-ops wiring in `amdgpu_drv.c`.
- Risks/study notes: minimal logic here; the main thing to watch is that driver identity/version fields used in `struct drm_driver` stay consistent with the main implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.c`
- Purpose: generic I2C EEPROM transfer helper for AMDGPU, with support for large EEPROM address encoding and page-aware writes.
- Important symbols/config: `EEPROM_PAGE_SIZE` is 256 bytes; `MAKE_I2C_ADDR()` folds high EEPROM address bits into the device address per 19-bit EEPROM wire protocol. Public entrypoints are `amdgpu_eeprom_read()` and `amdgpu_eeprom_write()`.
- Core logic: `__amdgpu_eeprom_xfer()` emits a two-message I2C transaction: write the 2-byte offset, then read or write data. Writes are split at EEPROM page boundaries and sleep 10 ms per page for write-cycle completion. `amdgpu_eeprom_xfer()` additionally respects adapter `quirks->{max_read_len,max_write_len}` by chunking transfers.
- Dependencies: Linux I2C core (`struct i2c_adapter`, `struct i2c_msg`, `i2c_transfer`), ratelimited device logging, and a helper `str_read_write(read)` from broader AMDGPU code.
- Integration role: this is the low-level EEPROM transport later reused by FRU parsing code.
- Risks/study notes: write throughput is intentionally conservative because it uses fixed `msleep(10)` rather than ACK polling. The quirk path rejects adapters whose max transfer length is too small to carry the EEPROM offset, and callers only receive byte counts or `-errno`, so partial-transfer handling matters.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.h`
- Purpose: public header for the EEPROM helper API.
- Important symbols/config: declares `amdgpu_eeprom_read()` and `amdgpu_eeprom_write()` over a Linux `i2c_adapter`.
- Dependencies: only `linux/i2c.h`.
- Integration role: consumed by higher-level EEPROM clients such as FRU readers.
- Risks/study notes: header is intentionally thin; semantics such as 19-bit addressing and page-split writes live only in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_encoders.c`
- Purpose: legacy display encoder/connector helper code for linking DRM connectors and encoders and deriving panel/link properties.
- Important symbols/config: `amdgpu_link_encoder_connector()` attaches encoders to matching connectors by device bitmasks and initializes backlight for LCD-capable encoders. `amdgpu_encoder_set_active_device()` updates `active_device` based on the currently attached connector.
- Connector/encoder lookup: `amdgpu_get_connector_for_encoder()` prefers `active_device`; `amdgpu_get_connector_for_encoder_init()` falls back to any compatible connector; `amdgpu_get_external_encoder()` searches for a paired external encoder sharing device bits.
- Mode/link helpers: `amdgpu_encoder_get_dp_bridge_encoder_id()` exposes Travis/Nutmeg bridge IDs. `amdgpu_panel_mode_fixup()` rebuilds adjusted timings from the encoder’s `native_mode`. `amdgpu_dig_monitor_is_duallink()` decides single vs dual link based on connector type, HDMI status, DP sink type, and pixel clock thresholds.
- Dependencies: DRM mode objects and AMD-specific connector/encoder wrappers from `amdgpu_connectors.h`, `amdgpu_display.h`, AtomBIOS helpers.
- Risks/study notes: device-bitmask matching is simple but easy to misread; the code assumes connector iteration stability and legacy connector type semantics. Dual-link logic embeds clock thresholds directly, so any future connector nuance must be added here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.c`
- Purpose: eviction-fence manager for BOs associated with user queues, coordinating queue eviction/suspend/resume through `dma_fence`.
- Important symbols/config: `amdgpu_eviction_fence_ops` exposes a custom fence type whose `enable_signaling` queues `suspend_work`. `amdgpu_evf_mgr_rearm()` allocates a new fence context/sequence point and attaches the new fence to all locked objects in a `drm_exec`.
- Core flow: when an eviction fence becomes signaled-needed, `amdgpu_eviction_fence_suspend_worker()` takes `userq_mutex`, begins fence signaling, gets the current fence, evicts user queues, signals the fence while still holding the mutex, then schedules immediate resume work unless shutting down.
- BO integration: `amdgpu_evf_mgr_attach_fence()` validates BO placement and adds the eviction fence to the BO reservation object as `DMA_RESV_USAGE_BOOKKEEP`; `detach_fence()` replaces same-context bookkeep fences with a stub fence.
- Dependencies: `dma_fence`, `drm_exec`, TTM validate, reservation objects, and AMDGPU user-queue manager operations.
- Risks/study notes: comments document lock-order assumptions: fence pointer updates under VM reservation lock, signaling under `userq_mutex`. Shutdown/flush behavior depends on workqueue draining and fence wait ordering; breaking those invariants risks resuming queues against the wrong fence generation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.h`
- Purpose: type definitions and API for the eviction-fence subsystem.
- Important symbols/config: `struct amdgpu_eviction_fence` wraps `dma_fence` plus a per-task `timeline_name`; `struct amdgpu_eviction_fence_mgr` stores fence context/sequence, current RCU-protected fence pointer, suspend work item, and shutdown flag.
- Concurrency notes: header explicitly documents that `ev_fence` is only updated under the VM reservation lock and only signaled under the userq mutex.
- Integration role: inline `amdgpu_evf_mgr_get_fence()` provides safe RCU lookup for current fence generation; remaining functions cover attach/rearm/detach/init/shutdown/flush/fini.
- Risks/study notes: the RCU accessor is central; callers must still manage lifetime with `dma_fence_put()`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.c`
- Purpose: emits per-file-descriptor GPU memory and engine-usage statistics for `/proc/.../fdinfo`.
- Important symbols/config: `amdgpu_ip_name[]` maps hardware IP enum values to output names such as `gfx`, `compute`, `dma`, `dec`, `enc`, `jpeg`, `vpe`.
- Core logic: `amdgpu_show_fdinfo()` gathers VM memory stats via `amdgpu_vm_get_memory()` and engine busy time via `amdgpu_ctx_mgr_usage()`, then prints standard DRM memory stats, legacy amdgpu aliases, AMD-specific eviction/request counters, and `drm-engine-*` nanosecond usage lines.
- Dependencies: DRM printer helpers, fdinfo support, `amdgpu_vm`, GEM stats, and context manager accounting.
- Integration role: wired into the DRM driver’s `.show_fdinfo` callback in `amdgpu_drv.c`.
- Risks/study notes: output format is effectively userspace ABI; comments explicitly point to `drm-usage-stats.rst`. Name collisions are intentional in the IP array (`UVD` and `VCN_DEC` both map to `dec`, etc.).

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.h`
- Purpose: declarations for fdinfo/statistics helpers.
- Important symbols/config: declares `amdgpu_get_ip_count()` and `amdgpu_show_fdinfo()`.
- Dependencies: pulls in scheduler, DRM file, ring, sync, and ID headers because callers likely need AMDGPU internal types.
- Integration role: included where fdinfo generation or IP-count helpers are needed.
- Risks/study notes: include guard name `__AMDGPU_SMI_H__` does not match filename, which is harmless if unique but easy to confuse during maintenance.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fence.c`
- Purpose: core AMDGPU fence implementation for rings, including emission, signaling, fallback polling, teardown, debugfs, and queue-reset reemit support.
- Important symbols/config: `amdgpu_fence_emit()` creates a `dma_fence`, emits a hardware fence packet, stores it in the ring fence slot array, and pairs it with runtime-PM refs. `amdgpu_fence_process()` reads the hardware fence value, advances `last_seq`, signals completed fences, and drops those PM refs.
- Ring driver lifecycle: `amdgpu_fence_driver_init_ring()` allocates the ring fence array and timer; `start_ring()` binds CPU/GPU fence storage and IRQ metadata; `hw_init()/hw_fini()/sw_fini()` enable IRQs, flush/force-complete on shutdown, and destroy schedulers/fence arrays.
- Timeout/reset handling: fallback timer logs if interrupts failed; `amdgpu_fence_driver_set_error()` and `force_completion()` mark unsignaled fences failed. Queue-reset helpers `amdgpu_ring_backup_unprocessed_commands()` and `amdgpu_ring_set_fence_errors_and_reemit()` preserve non-guilty IB data and rewrite ring contents after reset.
- Debugfs/integration: exposes `amdgpu_fence_info` and `amdgpu_gpu_recover`; the latter schedules `reset_work` that forces a full GPU reset request.
- Risks/study notes: fence slot management is sequence-mask based and relies on single-threaded ring emission assumptions. Runtime PM correctness depends on every emitted fence eventually being signaled or force-completed. Reemit/reset code is intricate and tied to IB backup metadata (`ib_wptr`, `ib_dw_size`, skip offsets).

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.c`
- Purpose: reads FRU EEPROM product information for supported server-class GPUs and exposes selected fields via sysfs.
- Important symbols/config: `is_fru_eeprom_supported()` gates support by SR-IOV/APU status, MP1 IP version, ASIC type, and VBIOS part-number string matching; it also selects one of several FRU EEPROM base addresses.
- Parsing logic: `amdgpu_fru_get_product_info()` allocates `adev->fru_info`, seeds `serial` from `unique_id`, reads the IPMI common header, validates version and checksum, locates the Product Info Area, validates it, then extracts manufacturer, product name, product number, serial, and optional FRU file ID fields.
- Dependencies: generic EEPROM transport via `amdgpu_eeprom_read()`, AMDGPU I2C setup, AtomBIOS context for `vbios_pn`, and sysfs helpers.
- Sysfs role: `amdgpu_fru_sysfs_init()` registers read-only files `product_name`, `product_number`, `serial_number`, `fru_id`, and `manufacturer`; `fini()` removes them.
- Risks/study notes: support detection is heuristic and string-based, not dynamic hardware discovery. Field parsing trusts FRU field ordering and length bytes; bounds checks are present but partial-field FRUs can truncate extraction silently.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.h`
- Purpose: FRU EEPROM public types and function declarations.
- Important symbols/config: `AMDGPU_PRODUCT_NAME_LEN` and `struct amdgpu_fru_info` define the stored sysfs-facing strings.
- Integration role: declares `amdgpu_fru_get_product_info()`, `amdgpu_fru_sysfs_init()`, and `amdgpu_fru_sysfs_fini()`.
- Risks/study notes: fixed-size string buffers constrain copied FRU fields; callers rely on the `.c` file to NUL-terminate safely.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fw_attestation.c`
- Purpose: exposes firmware attestation records from VRAM through a debugfs file.
- Important symbols/config: `FW_ATTESTATION_DB_COOKIE`, `FW_ATTESTATION_RECORD_VALID`, and `FW_ATTESTATION_MAX_SIZE` validate the attestation database layout. Local record/header structs model the VRAM format.
- Core logic: `amdgpu_fw_attestation_debugfs_read()` gets the PSP-provided record address, reads the DB header from VRAM on first read, checks cookie/version bounds, then reads one `FW_ATT_RECORD` per read position and copies it to userspace until it hits an invalid record.
- Support gating: `amdgpu_is_fw_attestation_supported()` excludes APUs and specific MP0 IP versions, and otherwise enables support for `asic_type >= CHIP_SIENNA_CICHLID`.
- Dependencies: PSP hook `psp_get_fw_attestation_records_addr()`, raw VRAM access via `amdgpu_device_vram_access()`, debugfs, and DRM logging.
- Risks/study notes: the ABI exposed here is the raw internal record struct, not a formatted text interface. Bounds are capped to 4 KiB total, but correctness still depends on PSP-provided VRAM addresses and record validity markers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fw_attestation.h`
- Purpose: declaration header for firmware-attestation debugfs init.
- Important symbols/config: single public function `amdgpu_fw_attestation_debugfs_init(struct amdgpu_device *adev)`.
- Dependencies: includes `amdgpu.h`.
- Integration role: lets device bring-up register the debugfs node when supported.
- Risks/study notes: minimal API surface; feature enablement is entirely in the implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.c`
- Purpose: common GART management: dummy page setup, GART table allocation in RAM or VRAM, page binding/unbinding, and TLB invalidation.
- Important symbols/config: `amdgpu_gart_dummy_page_init()` DMA-maps the global TTM dummy read page for invalid mappings. `amdgpu_gart_table_ram_alloc()` builds an SG-backed BO from allocated system pages; `amdgpu_gart_table_vram_alloc()` creates a VRAM-resident kernel BO and initializes PTEs with default flags.
- Mapping logic: `amdgpu_gart_unbind()` replaces GART PTEs with dummy-page mappings; `amdgpu_gart_map()` and `amdgpu_gart_bind()` map system DMA pages; `amdgpu_gart_map_vram_range()` maps VRAM pages into GART; `amdgpu_gart_map_gfx9_mqd()` uses different memory types for the first MQD page vs control stack.
- TLB/flush role: `amdgpu_gart_invalidate_tlb()` barriers, flushes HDP when reset-domain lock is available, and flushes GPU TLBs for all enabled VM hubs.
- Dependencies: DMA mapping APIs, TTM BO creation/pinning, SG tables, per-ASIC PTE writer `amdgpu_gmc_set_pte_pde()`, TLB flush hooks, and DRM unplug guards via `drm_dev_enter()`.
- Risks/study notes: RAM-table allocation manually repurposes page `mapping` fields and creates an SG BO by hand, so cleanup ordering is delicate. Mapping helpers assume `adev->gart.ptr` stays valid and that callers respect CPU-page vs GPU-page granularity.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.h`
- Purpose: GART constants, state struct, and function declarations.
- Important symbols/config: defines GPU page geometry (`AMDGPU_GPU_PAGE_SIZE`, shift/mask/alignment) and `AMDGPU_GPU_PAGES_IN_CPU_PAGE`. `struct amdgpu_gart` stores the backing BO, CPU pointer to the table, page counts, table size, and default PTE flags.
- Integration role: shared contract for GART setup, mapping, and teardown routines.
- Risks/study notes: callers must respect the distinction between CPU pages and GPU pages when passing `pages` counts and offsets.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gds.h`
- Purpose: simple shared definitions for GDS/GWS/OA resource sizing and register offsets.
- Important symbols/config: `struct amdgpu_gds` holds resource sizes and `gds_compute_max_wave_id`; `struct amdgpu_gds_reg_offset` defines register offsets for memory base/size, GWS, and OA.
- Integration role: type-only header for other GDS-related units.
- Risks/study notes: no logic here; semantics come from users of these size/offset fields.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.c`
- Purpose: AMDGPU GEM object lifecycle, mmap faulting, BO open/close VM attachment, major GEM ioctls, and GEM-related debugfs.
- Important symbols/config: `amdgpu_gem_object_funcs` wires free/open/close/export/mmap/vmap hooks. `amdgpu_gem_object_create()` forces `AMDGPU_GEM_CREATE_VRAM_WIPE_ON_RELEASE` and creates user BOs with the requested domains/flags.
- VM integration: `amdgpu_gem_object_open()` attaches the BO to the file’s VM, increments `bo_va` refcounts, and attaches eviction fences; `close()` detaches fences, drops VM mappings, and may clear freed page tables with a returned fence. `amdgpu_gem_va_update_vm()` sequences `amdgpu_vm_clear_freed()`, mapping updates, PDE updates, and fence merging for userspace-visible synchronization.
- IOCTL surface: visible handlers include create, userptr, mmap, wait-idle, metadata, VA map/unmap/clear/replace, GEM op queries/mutations, list-handles, and dumb-buffer create/mmap. VA ioctls validate reserved VA holes, support optional timeline syncobj output, and can delay VM updates. Metadata ioctl explicitly rejects `AMDGPU_PL_MMIO_REMAP` BOs.
- Synchronization/dependencies: uses `drm_exec` for reservation + VM PD locking, TTM VM fault helpers, HMM for userptr registration, DMA fences/syncobjs, reservation wait timeouts, and AMDGPU VM/BO helpers.
- Debugfs/study notes: `amdgpu_debugfs_gem_init()` exports `amdgpu_gem_info`, iterating all files and BO handles. Risks cluster around locking and object lifetime: open/close paths combine GEM handle semantics, VM mappings, eviction fences, import/export constraints, and compute-VM special cases.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.h`
- Purpose: GEM public-private interface for AMDGPU internals.
- Important symbols/config: `gem_to_amdgpu_bo()` is the key cast helper; `AMDGPU_GEM_CREATE_SETTABLE_MASK` enumerates userspace-settable create flags, including encryption, explicit sync, discardable, and cache-coherency modes.
- Integration role: declares GEM object creation, dumb-buffer helpers, timeout conversion, and the ioctl handlers implemented in `amdgpu_gem.c`.
- Risks/study notes: the settable-flag mask is part of ioctl validation logic; keeping it aligned with UAPI expectations is important.
