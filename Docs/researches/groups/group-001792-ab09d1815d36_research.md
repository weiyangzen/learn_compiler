## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ring.c`
Core ring-buffer management for Radeon engines: allocation/locking (`radeon_ring_alloc`, `radeon_ring_lock`), submission (`radeon_ring_commit`, `radeon_ring_unlock_commit`), rollback (`radeon_ring_undo`), lockup detection, backup/restore, and buffer lifetime (`radeon_ring_init`/`fini`). It depends on ring accessors/hooks from `rdev->asic`, fences, BO APIs, writeback/MMIO read pointers, and a global `rdev->ring_lock`.

Important behavior is pointer math on power-of-two ring sizes (`ptr_mask`, `align_mask`), optional HDP flush via ring or MMIO, and debugfs dumps guarded by `CONFIG_DEBUG_FS`. Risks/study points: `radeon_ring_restore` frees `data` only on success, `radeon_ring_backup` only works when next-rptr is readable, and sync/correctness hinge on matching `lock` with either `unlock_commit` or `unlock_undo`.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_sa.c`
Implements a small suballocation manager on top of a pinned Radeon BO, exposing manager lifecycle (`radeon_sa_bo_manager_init/start/suspend/fini`) and suballoc allocation/free (`radeon_sa_bo_new`, `radeon_sa_bo_free`). It wraps DRM suballocator helpers (`drm_suballoc_*`) plus Radeon BO reserve/pin/kmap operations.

Integration-wise this provides transient GPU-visible storage used by higher-level code such as semaphores and other ring scratch allocations. Risks/study points: the BO must exist and be started before use, suspend only unmaps/unpins if reserve succeeds, and fence-backed frees defer reuse through `drm_suballoc_free(*sa_bo, &fence->base)`.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_semaphore.c`
Builds GPU semaphores from 8-byte SA allocations: `radeon_semaphore_create` allocates backing storage, `radeon_semaphore_emit_signal`/`emit_wait` push ASIC-specific semaphore packets, and `radeon_semaphore_free` releases storage. It depends on the SA manager (`rdev->ring_tmp_bo`), ring objects, fence-aware deferred freeing, and tracepoints from `radeon_trace.h`.

The file also updates per-ring debug fields (`last_semaphore_signal_addr`, `last_semaphore_wait_addr`) and tracks waiter count for sanity checking. Main risk is protocol imbalance: freeing with `waiters > 0` logs “hardware lockup imminent”, so callers must pair waits and signals correctly across rings.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_sync.c`
Provides a higher-level sync object that aggregates inter-ring dependencies as fences and converts them into semaphores when possible. Key entry points are `radeon_sync_create`, `radeon_sync_fence`, `radeon_sync_resv`, `radeon_sync_rings`, and `radeon_sync_free`.

Integration role: command submission can collect reservation-object fences, then make a destination ring wait on relevant source rings with emitted semaphores or CPU fence waits as fallback. Risks/study points: `RADEON_NUM_SYNCS` limits hardware semaphore slots, `radeon_sync_rings` assumes caller already holds the waiter ring lock and space, and failure paths after semaphore creation/allocation need the later `radeon_sync_free` cleanup.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_test.c`
Contains built-in validation paths for GPU copy engines and cross-ring synchronization. `radeon_do_test_moves` stress-tests GTT<->VRAM copies via DMA or BLIT rings, while `radeon_test_ring_sync`, `radeon_test_ring_sync2`, and `radeon_test_syncing` verify semaphore ordering across 2- and 3-ring combinations.

Dependencies span BO creation/pinning/mapping, copy helpers (`radeon_copy_dma`, `radeon_copy_blit`), fence waits, and UVD/VCE dummy create/destroy messages for non-graphics rings. Study notes: test data uses pointer values as patterns, loops walk the full GTT aperture in 1 MiB chunks, and some sync pairs are explicitly disallowed (`VCE2 -> VCE1`).

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_trace.h`
Defines the Radeon tracepoint ABI for BO creation, CS submission, VM activity, fences, and semaphores using Linux `TRACE_EVENT`/`DECLARE_EVENT_CLASS`. Important events include `radeon_cs`, `radeon_vm_bo_update`, `radeon_vm_set_page`, `radeon_vm_flush`, `radeon_fence_emit/wait_*`, and `radeon_semaphore_signale`/`wait`.

This header is integration glue between runtime code and ftrace/tracefs, so field layout and event names matter as an external debugging interface. Risks/study points: the semaphore event name is spelled `signale` in the macro and callsites, and `TRACE_INCLUDE_PATH` is fixed to the driver-relative path, which is required for trace generation.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_trace_points.c`
Single-purpose translation unit that defines `CREATE_TRACE_POINTS` before including `radeon_trace.h`, causing the tracepoint descriptors/probes to be instantiated once. It only depends on the common Radeon headers and the Linux tracepoint generation pattern.

Its integration role is build/link correctness: without one C file defining trace points, all other `trace_radeon_*` callsites would only see declarations. There is little algorithmic risk here; the main study note is that this file must remain unique for tracepoint definition.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ttm.c`
Main TTM/memory-management backend for Radeon BOs: initializes VRAM/GTT managers, implements eviction/move policy, defines custom `ttm_tt` handling (`struct radeon_ttm_tt`), supports userptr pinning, and exposes debugfs views for VRAM/GTT/page-pool state. Key hooks are collected in `radeon_bo_driver` and registered by `radeon_ttm_init`.

Dependencies are extensive: DRM TTM core, DMA mapping, PRIME SG helpers, Radeon GART bind/unbind, copy rings for accelerated moves, and AGP-specific fallbacks. Risks/study points: `radeon_ttm_backend_bind` ignores the return value of `radeon_ttm_tt_pin_userptr`, userptr pinning requires `current->mm == usermm`, accelerated moves may downgrade to multihop via TT or memcpy, and debugfs GTT reads rely on live `gart.pages`.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ttm.h`
Minimal private header exporting `radeon_ttm_init` and `radeon_ttm_fini` for the rest of the driver. It only forward-declares `struct radeon_device`.

Its main role is boundary definition for the TTM subsystem entry points. There is no logic here; study it as the public surface of `radeon_ttm.c` within the driver.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ucode.c`
Firmware-header inspection and validation utilities for MC/SMC/GFX/RLC/SDMA microcode blobs. `radeon_ucode_print_*_hdr` decode versioned header layouts using `container_of`, and `radeon_ucode_validate` only checks that `fw->size` matches `hdr->size_bytes`.

It depends on the structs/constants from `radeon_ucode.h` and standard firmware loading APIs. Risk: validation is intentionally shallow here, with no CRC or bounds verification beyond the top-level size field, so callers should not treat it as full firmware integrity checking.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ucode.h`
Defines firmware-size constants for many ASIC blocks plus the packed header layouts (`common_firmware_header`, versioned MC/SMC/GFX/RLC/SDMA headers, and `union radeon_firmware_header`). It also declares the print/validate helpers implemented in `radeon_ucode.c`.

This header is ABI-relevant because the struct layouts mirror on-disk firmware headers. Study notes: endianness conversion is expected at use sites, and the fixed `raw[0x100]` union member documents the expected header footprint.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_uvd.c`
Implements UVD firmware loading, backing-BO allocation, handle/session bookkeeping, command-stream validation, power-idle handling, and UPLL clock-divider helpers. Key paths are `radeon_uvd_init`/`fini`/`resume`/`suspend`, CS parsing (`radeon_uvd_cs_parse` and helpers), dummy message generation (`radeon_uvd_get_create_msg`/`get_destroy_msg`), and usage-driven clock management.

Dependencies include firmware APIs, microcode header validation, BO reserve/pin/kmap, UVD-specific packet/register constants, fences/IB scheduling, and PM hooks. Risks/study points: parser enforces 64-byte message alignment and a “message before other commands” rule, buffer relocations must not cross 256 MiB boundaries, and handle ownership is tied to `drm_file` to prevent cross-client collisions.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_vce.c`
Covers VCE firmware discovery/version gating, backing-BO allocation, session-handle management, command-stream validation, ring packet emission, and idle power management. Important entry points are `radeon_vce_init`/`resume`/`fini`, `radeon_vce_cs_parse`, `radeon_vce_get_create_msg`/`get_destroy_msg`, semaphore/IB/fence emit helpers, and ring/IB self-tests.

It depends on firmware loading, BO/IB APIs, ring writes, PM hooks, and VCE register/packet constants from other headers. Risks/study points: firmware support is hard-coded to a few versions, suspend refuses active sessions, CS parsing requires a leading session command and frees newly allocated handles on parse failure, and emitted VCE semaphores/fences are always packetized through the VCE command stream.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_vm.c`
Implements Cayman+ GPUVM management: VMID allocation/flush/fencing, BO-to-VM bookkeeping, page-directory/page-table allocation, PTE/PDE updates via DMA IBs, and cleanup of freed/invalid mappings. Key symbols include `radeon_vm_grab_id`, `radeon_vm_flush`, `radeon_vm_bo_set_addr`, `radeon_vm_update_page_directory`, `radeon_vm_bo_update`, `radeon_vm_clear_freed`, and `radeon_vm_init`/`fini`.

Dependencies span interval trees, reservation/fence sync, TTM resources, BO/GART helpers, ASIC VM hooks, and tracepoints. Major study notes: mappings are tracked in page units inside `bo_va->it`, PT updates may use fragment flags for పెద్ద pages (64 KiB or 256 KiB fragments depending on family), invalid/unmap paths synchronize against `last_id_use`, and many functions require both BO reservation and VM mutex discipline to be correct.

## `sources/bpf-next/drivers/gpu/drm/radeon/rs100d.h`
Tiny register-definition header for `R_00015C_NB_TOM` and its field encode/decode masks (`MC_FB_START`, `MC_FB_TOP`). It is pure macro data with no code.

Its integration role is hardware register programming for older RS100-family memory-controller paths. Study note: macros follow the driver’s standard `S_`/`G_`/`C_` convention for set/get/clear bitfield operations.

## `sources/bpf-next/drivers/gpu/drm/radeon/rs400.c`
ASIC-specific bring-up, suspend/resume, GART, MC programming, and debugfs support for RS400/RS480-class IGPs. Major areas are GART sizing/init/enable/disable (`rs400_gart_*`), MC register access/programming, startup/resume/init/fini sequencing, and a debugfs dump of PCIe GART registers.

Dependencies include legacy r100/r300/radeon core helpers, MC indexed register access, combios initialization, IRQ/fence/WB/IB subsystems, and register definitions from `rs400d.h`. Risks/study points: supported GART sizes are whitelisted, `rs400_gpu_init` intentionally delegates pipe setup to `r300_gpu_init` due to observed mis-detection with r420 logic, and init error handling may leave acceleration disabled but the device otherwise alive.

## `sources/bpf-next/drivers/gpu/drm/radeon/rs400d.h`
Large register-definition header for RS400-family status and frame-buffer location registers, especially `MC_FB_LOCATION`, `CP_STAT`, and `RBBM_STATUS` bitfields. It provides the symbolic constants consumed by reset, MC, and debug code in `rs400.c`.

This is hardware-interface data, not logic. Study it alongside users in `rs400.c` to understand what busy/idle checks and framebuffer location programming are actually touching.

## `sources/bpf-next/drivers/gpu/drm/radeon/rs600.c`
RS600-specific core for an Avivo-era IGP: display/vblank/page-flip helpers, power-management register programming, HPD/IRQ handling, GPU reset, GART control, MC setup, bandwidth tuning, and full init/startup/suspend/resume/fini sequencing. Important symbols include `avivo_wait_for_vblank`, `rs600_page_flip`, `rs600_pm_misc`, `rs600_hpd_*`, `rs600_irq_*`, `rs600_gart_*`, and `rs600_init`/`startup`.

It depends on AtomBIOS, Avivo display/audio blocks, legacy CP/IB/fence subsystems, and RS600 register macros. Risks/study points: IRQ processing multiplexes SW interrupts, vblank, hotplug, and HDMI audio triggers; PM transitions temporarily suppress CRTC read requests; GART uses VRAM-backed page tables with explicit client/context programming; and reset logic manually tears down CP plus several soft-reset domains before restoring PCI state.
