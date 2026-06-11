## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sched.c`
Purpose: wraps `drm_gpu_scheduler` for nouveau jobs, including syncobj dependency import/export, ordered submission, timeout handling, and lifecycle tracking. Important symbols: `nouveau_job_init/submit/done/fini`, `nouveau_sched_init/create/destroy`, `nouveau_sched_ops`, `NOUVEAU_SCHED_JOB_TIMEOUT_MS`, and state transitions via `enum nouveau_job_state`. Dependencies/integration: ties `nouveau_job_ops` callbacks to DRM scheduler entities, `drm_syncobj`, `dma_fence`, and nouveau UVMM execution (`drm_gpuvm_exec`). Risks/study notes: submission holds `sched->mutex` to preserve queue order and avoid post-submit failure windows; cleanup paths are intricate and worth tracing for leak/double-free safety, especially around `out_sync` objects/chains and synchronous `job->sync` waits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sched.h`
Purpose: declares scheduler/job abstractions used by higher-level nouveau async work such as VM bind jobs. Important symbols: `struct nouveau_job`, `struct nouveau_job_args`, `struct nouveau_sched`, `struct nouveau_job_ops`, `to_nouveau_job()`, and exported helpers like `nouveau_job_submit()` / `nouveau_sched_create()`. Dependencies/integration: exposes DRM scheduler types, GPUVM exec, syncobj arrays, and reservation usage to callers. Risks/study notes: `ops->free` owns final object destruction, so callers must match allocation/lifecycle conventions exactly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sgdma.c`
Purpose: implements TTM scatter-gather TT backend creation/bind/unbind for host-backed BOs. Important symbols: `struct nouveau_sgdma_be`, `nouveau_sgdma_create_ttm`, `nouveau_sgdma_bind/unbind/destroy`. Dependencies/integration: bridges TTM TT objects to nouveau memory objects via `nouveau_mem_host()` and legacy pre-Tesla VMM mapping via `nouveau_mem_map()`. Risks/study notes: the struct layout comment is ABI-relevant inside the driver; `mem` ownership flips on bind/unbind and older families require extra map teardown through `nouveau_mem_fini()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_svm.c`
Purpose: implements nouveau shared virtual memory support, including per-client SVM VMM setup, MMU notifier invalidation, replayable GPU fault buffering, HMM/device-exclusive fault resolution, and fault replay/cancel. Important symbols: `nouveau_svmm_init/bind/fini/join/part`, `nouveau_svm_init/fini/suspend/resume`, `nouveau_svm_fault()`, `nouveau_range_fault()`, `nouveau_atomic_range_fault()`, `nouveau_hmm_convert_pfn()`, and fault buffer ctor/dtor helpers. Dependencies/integration: depends on `mmu_notifier`, `mmu_interval_notifier`, HMM, `nvif_vmm` PFN map ioctls, DMEM migration, and a global `drm->svm` instance mapping channel instance IDs to `nouveau_svmm`. Risks/study notes: concurrency is subtle around notifier sequencing and `svmm->mutex`; `atomic` and `replay` state variables in the fault loop appear reused across iterations, so their scope/effect is worth auditing carefully.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_svm.h`
Purpose: exposes SVM/SVMM interfaces and config-gated stubs. Important symbols: `struct nouveau_svmm`, public init/bind/join/part/invalidate/PFN map APIs, and `CONFIG_DRM_NOUVEAU_SVM` inline fallbacks. Dependencies/integration: header is the feature boundary between SVM-enabled and SVM-disabled builds. Risks/study notes: callers must tolerate `-ENOSYS` and no-op helpers when SVM is compiled out.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ttm.c`
Purpose: initializes and tears down nouveau’s TTM memory managers for host, VRAM, and GART/TT placements across multiple GPU generations. Important symbols: manager callbacks (`nouveau_vram_manager`, `nouveau_gart_manager`, `nv04_gart_manager`), `nouveau_ttm_init_*`, and top-level `nouveau_ttm_init/fini`. Dependencies/integration: uses NVIF MMU type discovery, TTM device/resource manager APIs, BAR1 WC mappings, AGP detection, and nouveau memory allocators. Risks/study notes: behavior forks heavily by GPU family and AGP presence; teardown ordering matters because WC mappings and TTM managers are installed independently.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ttm.h`
Purpose: declares nouveau TTM entry points and resource manager externs. Important symbols: `nouveau_bdev()`, `nouveau_sgdma_create_ttm`, `nouveau_ttm_init/fini`, and SGDMA bind/unbind hooks. Dependencies/integration: lightweight bridge header between BO/TTM code and SGDMA implementation. Risks/study notes: no build-time guards here; callers assume the corresponding TTM plumbing exists.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_uvmm.c`
Purpose: implements nouveau user-visible GPU virtual memory management, including sparse regions, map/unmap/remap state machines, asynchronous bind jobs, BO-wide remap on migration, and VM init/bind ioctls. Important symbols: `nouveau_uvma_region_*`, `nouveau_uvmm_sm_*`, `select_page_shift()`, `nouveau_uvmm_bind_job_*`, `nouveau_uvmm_ioctl_vm_init`, `nouveau_uvmm_ioctl_vm_bind`, `nouveau_uvmm_bo_map_all/unmap_all`, `nouveau_uvmm_fini`. Dependencies/integration: deeply tied to `drm_gpuvm`, `drm_exec`, GEM `dma_resv`, nouveau scheduler jobs, `nvif_vmm_raw_*`, and BO validation. Risks/study notes: this file is the core correctness hotspot; unwind logic, dirty sparse-region coordination, and “cannot fail anymore” transitions after GPUVA link/unlink should be studied carefully for race and rollback guarantees.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_uvmm.h`
Purpose: declares UVMM data structures and public ioctl/helpers. Important symbols: `struct nouveau_uvmm`, `nouveau_uvma_region`, `nouveau_uvma`, `nouveau_uvmm_bind_job[_args]`, conversion macros, lock helpers, and `nouveau_uvmm_fini/ioctl_*`. Dependencies/integration: exposes the internal objects consumed by scheduler, BO migration, and ioctl paths. Risks/study notes: `nouveau_uvma` embeds `drm_gpuva`, so lifetime rules must stay aligned with DRM GPUVA ownership.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vga.c`
Purpose: integrates nouveau with Linux VGA arbitration and `vga_switcheroo` power switching. Important symbols: `nouveau_vga_set_decode`, switcheroo callbacks, `nouveau_vga_init/fini`. Dependencies/integration: uses PCI-only device detection, runtime PM hooks, DSM/Optimus helpers, and hotplug reprobe via DRM client events. Risks/study notes: `open_count` check is explicitly racy; code intentionally avoids stricter locking to prevent inversions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vga.h`
Purpose: declares VGA setup/teardown hooks. Important symbols: `nouveau_vga_init/fini`. Dependencies/integration: narrow header consumed by driver bring-up/shutdown paths. Risks/study notes: none visible beyond pairing init/fini.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vmm.c`
Purpose: manages classic nouveau VMM/VMA objects for BO mappings outside the newer UVMM path. Important symbols: `nouveau_vma_new/del/find/map/unmap`, `nouveau_vmm_init/fini`. Dependencies/integration: wraps `nvif_vmm_get/put/unmap`, `nouveau_mem_map`, BO `vma_list`, and optional `svmm`. Risks/study notes: allocation policy differs for pre-mapped non-system resources vs PTES-only reservations; `refs` and list membership make VMA reuse important to understand.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vmm.h`
Purpose: declares classic VMA/VMM structures. Important symbols: `struct nouveau_vma` with `addr/mem/fence`, and `struct nouveau_vmm` with `nvif_vmm` plus optional `svmm`. Dependencies/integration: shared by fence and BO mapping code. Risks/study notes: no explicit locking is defined here; callers provide synchronization.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv04_fence.c`
Purpose: fence backend for very old NV04-style channels using NVSW reference writes/reads. Important symbols: `nv04_fence_emit`, `nv04_fence_read`, `nv04_fence_context_new/del`, `nv04_fence_create`. Dependencies/integration: plugs into generic `nouveau_fence_priv` / `nouveau_fence_chan`. Risks/study notes: sync between channels is unsupported (`-ENODEV`), so only basic per-channel sequencing exists.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv10_fence.c`
Purpose: fence backend for NV10-era channels using class `NV06E` reference registers. Important symbols: `nv10_fence_emit/read`, `nv10_fence_context_new/del`, `nv10_fence_create/destroy`, `struct nv10_fence_priv`. Dependencies/integration: generic fence layer plus optional later reuse by newer chips. Risks/study notes: cross-channel sync remains unsupported here; later generations override only selected pieces.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv10_fence.h`
Purpose: defines shared NV10-family fence private/context structures reused by NV17/NV50 paths. Important symbols: `struct nv10_fence_chan` with semaphore object, `struct nv10_fence_priv` with BO/lock/sequence. Dependencies/integration: header is effectively a common ABI for several fence backends. Risks/study notes: `sequence` locking discipline matters because later code increments it under `priv->lock`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv17_fence.c`
Purpose: extends NV10 fencing with semaphore-based cross-channel synchronization in VRAM. Important symbols: `nv17_fence_sync`, `nv17_fence_context_new`, `nv17_fence_resume`, `nv17_fence_create`. Dependencies/integration: allocates a VRAM BO for semaphores and creates per-channel DMA objects referencing it. Risks/study notes: sync path relies on `mutex_trylock(&cli->mutex)` and may return `-EBUSY`; callers must tolerate retry behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv50_display.h`
Purpose: small declaration header for NV50 display creation. Important symbols: `nv50_display_create()`. Dependencies/integration: includes display/register headers for downstream display code. Risks/study notes: no implementation visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv50_fence.c`
Purpose: NV50 variant of fence context setup, mostly reusing NV17 logic but with `NV_DMA_IN_MEMORY`. Important symbols: `nv50_fence_context_new`, `nv50_fence_create`. Dependencies/integration: depends on shared `nv10_fence_*`/`nv17_fence_*` helpers and VRAM-backed semaphore BO. Risks/study notes: behavior differences from NV17 are narrow but hardware-class specific, so constructor parameters matter.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv84_fence.c`
Purpose: newer fence backend using per-channel 16-byte semaphore slots in a shared BO, with suspend/resume save-restore and VMA mapping into channel VMMs. Important symbols: `nv84_fence_emit32/sync32`, `nv84_fence_emit/sync/read`, `nv84_fence_context_new/del`, `nv84_fence_suspend/resume/create`. Dependencies/integration: combines fence core, shared BO allocation, `nouveau_vma_new`, runlist/channel ID mapping, and uevent-enabled fence priv. Risks/study notes: fence slot indexing via `nv84_fence_chid()` is central; suspend buffer size depends on `drm->chan_total`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvc0_fence.c`
Purpose: adapts NV84 fence flow to NVC0/NV906F semaphore methods. Important symbols: `nvc0_fence_emit32/sync32`, `nvc0_fence_context_new`, `nvc0_fence_create`. Dependencies/integration: reuses NV84 infrastructure and only swaps low-level command encoding. Risks/study notes: minimal wrapper, so bugs here are likely command-packet semantic mismatches rather than lifecycle issues.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/Kbuild`
Purpose: build manifest for the NVIF userspace-to-kernel interface support library inside nouveau. Important symbols/config: ordered `nvif-y` object list, including channel, usermode, VMM/MMU, display, and object transport pieces. Dependencies/integration: establishes which source files form the NVIF layer. Risks/study notes: channel/usermode files are generation-specific but compiled into one module.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/chan.c`
Purpose: shared pushbuffer/GPFIFO submission mechanics for NVIF channels, including wait logic, post packets, and kick behavior. Important symbols: `nvif_chan_gpfifo_ctor`, `nvif_chan_gpfifo_wait/post/push`, `nvif_chan_dma_wait`, and the push `wait/kick` callbacks. Dependencies/integration: abstracted through `struct nvif_chan_func` methods for generation-specific GET/kick/post operations. Risks/study notes: ring-space arithmetic and timeout loops are low-level correctness points; post packets reserve extra push space when enabled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/chan506f.c`
Purpose: generation-specific GPFIFO operations for class 506F-style channels. Important symbols: `nvif_chan506f_gpfifo_push/kick`, `nvif_chan506f_read_get`, `nvif_chan506f_ctor`. Dependencies/integration: plugs into generic `nvif_chan_gpfifo_ctor()` with BAR register offsets in `userd`. Risks/study notes: push entry encoding packs address, size, prefetch, and main/non-main flags into hardware-specific fields.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/chan906f.c`
Purpose: extends 506F channel handling with semaphore-posted GET tracking for 906F-class channels. Important symbols: `nvif_chan906f_sem_release`, `nvif_chan906f_gpfifo_post/read_get`, `nvif_chan906f_ctor[_]`. Dependencies/integration: reuses 506F push/kick helpers but reads push/GPFIFO progress from a mapped semaphore. Risks/study notes: pointer packing splits a 32-bit semaphore payload into push-buffer and GPFIFO subfields; size limits are encoded in macros.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/chanc36f.c`
Purpose: Hopper/modern-style channel variant using doorbells and NVC36F semaphore methods. Important symbols: `nvif_chanc36f_gpfifo_kick`, `nvif_chanc36f_sem_release`, `nvif_chanc36f_ctor`. Dependencies/integration: layers on 906F semantics but adds `nvif_user` doorbell dispatch after BAR flushes. Risks/study notes: memory-ordering comments are important; kick path intentionally flushes BAR1 writes before doorbell.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/client.c`
Purpose: constructs/destroys top-level NVIF clients and forwards suspend/resume to the backend driver. Important symbols: `nvif_client_ctor/dtor`, `nvif_client_suspend/resume`. Dependencies/integration: wraps `nvif_object_ctor` with `NVIF_CLASS_CLIENT`; used after `nvif_driver_init`. Risks/study notes: self-parenting case in ctor (`parent == client`) is explicitly handled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/conn.c`
Purpose: NVIF connector object wrapper plus HPD event construction. Important symbols: `nvif_conn_ctor/dtor`, `nvif_conn_event_ctor`. Dependencies/integration: created from `nvif_disp`, translates kernel ABI enum values into `conn->info.type`. Risks/study notes: only visible connector type translation is provided; unsupported types fall through silently.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/device.c`
Purpose: wraps device object creation, mapping, destruction, and time reads. Important symbols: `nvif_device_ctor/dtor/map/time`. Dependencies/integration: device time can come either from a usermode object fast path or a method call fallback. Risks/study notes: `runlist` cache ownership is local to this struct and freed in dtor.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/disp.c`
Purpose: constructs NVIF display objects by probing supported display classes and exposing connector/output/head masks. Important symbols: `nvif_disp_ctor/dtor`, static `disps[]` class table. Dependencies/integration: chooses hardware class with `nvif_sclass()` and stores masks returned from the ABI. Risks/study notes: support matrix is compile-time encoded here; failures before ctor leave `disp->object.client = NULL`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/driver.c`
Purpose: initializes the NVIF driver backend and then creates the root client. Important symbols: `nvif_driver_init`, hardcoded `nvif_driver_nvkm`. Dependencies/integration: entry point that binds the front-end NVIF object model to the NVKM backend implementation. Risks/study notes: no dynamic backend selection is visible.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/event.c`
Purpose: constructs, allows, blocks, and destroys NVIF event objects. Important symbols: `nvif_event_ctor_`, `nvif_event_allow/block`, `nvif_event_dtor`. Dependencies/integration: thin transport over `NVIF_CLASS_EVENT` and event methods `ALLOW`/`BLOCK`. Risks/study notes: `warn` flag controls logging behavior in ctor, useful when optional events are probed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/fifo.c`
Purpose: lazily queries runlist topology/engine masks from the device and maps engines to runlist bitmasks. Important symbols: `nvif_fifo_runlists`, `nvif_fifo_runlist`. Dependencies/integration: uses version-1 `NV_DEVICE_V0_INFO` trailing data queries. Risks/study notes: allocates a fixed query buffer for up to 64 runlists; callers depend on caching in `device->runlist`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/head.c`
Purpose: wraps display head objects and vblank event creation. Important symbols: `nvif_head_ctor/dtor`, `nvif_head_vblank_event_ctor`. Dependencies/integration: children of `nvif_disp` and event source for scanout timing notifications. Risks/study notes: no head capability parsing is shown beyond object creation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/mem.c`
Purpose: allocates and maps NVIF memory objects using MMU type tables. Important symbols: `nvif_mem_ctor`, `nvif_mem_ctor_type`, `nvif_mem_ctor_map`, `nvif_mem_dtor`. Dependencies/integration: relies on `nvif_mmu.type[]` metadata and `nvif_object_ctor/map`. Risks/study notes: constructor iterates candidate types until one works; type matching is permissive and backend-dependent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/mmu.c`
Purpose: discovers MMU heaps, memory types, and kind tables from the backend. Important symbols: `nvif_mmu_ctor/dtor`, `nvif_mmu_type` consumers implied by populated arrays. Dependencies/integration: foundational for higher memory/VMM code, choosing memory classes and capabilities such as coherent/mappable/host/vram. Risks/study notes: partial-construction cleanup is centralized in `nvif_mmu_dtor`; note the C assignment-in-condition style in allocation checks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/object.c`
Purpose: core NVIF transport for object creation, ioctl dispatch, method calls, map/unmap, and class enumeration. Important symbols: `nvif_object_ctor/dtor/ioctl/mthd/map/unmap`, `nvif_object_sclass_get`, `nvif_object_map_handle`. Dependencies/integration: every higher NVIF wrapper funnels through this file to talk to the backend driver. Risks/study notes: object handle injection into ioctl headers is central ABI behavior; map path supports both direct IO mappings and driver-managed VA mappings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/outp.c`
Purpose: large wrapper for display output control methods: DP AUX/training/MST, HDMI/LVDS/HDA, backlight, detect, EDID, acquire/release, and inheritance. Important symbols: many `nvif_outp_*` helpers and `nvif_outp_ctor/dtor`. Dependencies/integration: translates output ABI structs into typed helper calls used by display stack code. Risks/study notes: this is mostly marshalling logic, but protocol/type decoding in ctor is strict and tears down unsupported outputs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/timer.c`
Purpose: simple polling-based timer wait helper using device time reads. Important symbols: `nvif_timer_wait_init`, `nvif_timer_wait_test`. Dependencies/integration: consumed by busy-wait paths that need bounded hardware progress checks. Risks/study notes: detects stuck timers by repeated identical reads and by elapsed-limit overflow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/user.c`
Purpose: constructs optional usermode fast-path objects for supported modern GPUs. Important symbols: `nvif_user_ctor/dtor`, static `users[]` class table. Dependencies/integration: enables `device->user.func` callbacks such as time reads and doorbells. Risks/study notes: only newer architectures listed here get usermode acceleration.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/userc361.c`
Purpose: implements `nvif_user_func` for C361-style usermode objects. Important symbols: `nvif_userc361_time`, `nvif_userc361_doorbell`, exported `nvif_userc361`. Dependencies/integration: used by `nvif_user_ctor` when matching supported usermode classes. Risks/study notes: timer read uses hi/lo consistency loop; doorbell is a raw MMIO write.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/vmm.c`
Purpose: wraps VMM object creation and all high-level/raw VMM operations (`get/put/map/unmap/sparse`). Important symbols: `nvif_vmm_ctor/dtor`, `nvif_vmm_get/put/map/unmap`, and `nvif_vmm_raw_*`. Dependencies/integration: base layer for both legacy VMM, UVMM, and SVM PFN mapping paths. Risks/study notes: raw APIs expose exact address/size/page-shift semantics, so higher layers must validate alignment rigorously.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/Kbuild`
Purpose: top-level NVKM build aggregator. Important symbols/config: `include` lines for `core`, `nvfw`, `falcon`, `subdev`, and `engine` subtrees. Dependencies/integration: defines NVKM as a composition of large subsystem Kbuild fragments. Risks/study notes: ordering may matter for object lists but no per-file logic exists here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/Kbuild`
Purpose: lists NVKM core object files to compile into `nvkm-y`. Important symbols/config: client/object/ioctl/event/intr/memory/gpuobj/etc. source membership. Dependencies/integration: defines the backend core object model and transport implementation used by NVIF. Risks/study notes: no conditionals shown, so all listed core pieces are expected in this build subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/client.c`
Purpose: implements backend-side client object creation and child class exposure. Important symbols: `nvkm_client_new`, `nvkm_uclient_new`, `nvkm_client_child_get`, static `nvkm_client` object funcs. Dependencies/integration: root of the NVKM object tree servicing NVIF `NEW` requests for client/device children. Risks/study notes: object ownership is layered manually by copying handle/object/client fields after `nvkm_client_new`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/engine.c`
Purpose: common NVKM engine lifecycle wrapper around subdev init/fini/intr/info/reset hooks. Important symbols: `nvkm_engine_ctor/new_`, `nvkm_engine_reset`, `nvkm_engine_ref/unref`, static subdev callbacks. Dependencies/integration: generic engine scaffolding reused by concrete engines. Risks/study notes: tile programming happens during init for every FB tile region; disabled engines return `-ENODEV` from ctor based on config options.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/enum.c`
Purpose: tiny helpers for enum lookup and bitfield string formatting. Important symbols: `nvkm_enum_find`, `nvkm_snprintbf`. Dependencies/integration: utility code used across debug/reporting paths. Risks/study notes: `nvkm_snprintbf` always terminates output but overwrites with empty string at end after loop.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/event.c`
Purpose: backend event subscription framework with refcounted enable/disable, notifier list management, and dispatch. Important symbols: `nvkm_event_get/put`, `nvkm_event_ntfy_add/del/allow/block`, `nvkm_event_ntfy`, `__nvkm_event_init`. Dependencies/integration: underpins NVKM event objects and subdev interrupt/event fanout. Risks/study notes: allowed/running state and wait-vs-nonwait insertion semantics are subtle; lock ordering across `refs_lock` and `list_lock` is key.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/firmware.c`
Purpose: loads firmware blobs, wraps them as NVKM memory, and supports RAM/DMA/SGT-backed firmware images. Important symbols: `nvkm_firmware_get/put`, `nvkm_firmware_load_name/blob`, `nvkm_firmware_ctor/dtor`, and `nvkm_firmware_mem_*` methods. Dependencies/integration: used by subdevices needing official `nvidia/<chip>/...bin` firmware, and can map firmware memory into GPU VMMs. Risks/study notes: memory backing mode changes coherency and mapping behavior; teardown must mirror allocation type exactly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/gpuobj.c`
Purpose: manages GPU object allocations either as standalone instmem-backed objects or suballocations from parent GPU objects, with fast/slow read/write/map paths. Important symbols: `nvkm_gpuobj_new/del/wrap`, `nvkm_gpuobj_ctor`, `nvkm_gpuobj_{acquire,release,rd32,wr32,map}` variants, and memcpy helpers. Dependencies/integration: depends on instmem, memory map helpers, and internal heap suballocation via `nvkm_mm`. Risks/study notes: fast paths rely on `nvkm_kmap()` success; zeroing happens explicitly for suballocations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/intr.c`
Purpose: core interrupt routing layer that maps subdev interrupt types to hardware leaves/masks, installs IRQ handlers, dispatches by priority, and manages per-handler enable state. Important symbols: `nvkm_intr_add/install/rearm/unarm/dtor`, `nvkm_inth_add/allow/block`, `nvkm_intr_xlat/find`, and the main `nvkm_intr()` ISR. Dependencies/integration: sits between device-specific interrupt backends and subdev `intr()` handlers, with run-time top-device mapping support. Risks/study notes: this is a central concurrency/robustness file; unhandled IRQs cause mask blocking to limit storms, and legacy subdev handler registration is deferred until first rearm.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/ioctl.c`
Purpose: backend implementation of NVIF ioctl verbs: class enumeration, object creation/deletion, method calls, map/unmap, and path resolution. Important symbols: `nvkm_ioctl`, `nvkm_ioctl_path`, `nvkm_ioctl_new/del/mthd/map/unmap/sclass`, and `nvkm_ioctl_v0[]`. Dependencies/integration: this is the core RPC dispatcher reached from `nvif_object_ioctl()`. Risks/study notes: new-object path walks supported classes dynamically and treats return value `1` from delete specially; method/version unpacking correctness is ABI-critical.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/memory.c`
Purpose: generic NVKM memory lifetime and comptag management plus instmem-backed allocation helper. Important symbols: `nvkm_memory_ctor/ref/unref/new`, `nvkm_memory_tags_get/put`. Dependencies/integration: shared by firmware, gpuobj, FB compression tags, and instmem allocations. Risks/study notes: comptag allocation failure is intentionally non-fatal and represented by an empty `nvkm_tags`, so callers must distinguish “no compression” from hard failure.
