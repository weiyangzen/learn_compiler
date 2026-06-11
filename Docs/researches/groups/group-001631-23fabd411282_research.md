## `sources/bpf-next/drivers/gpu/drm/drm_fb_dma_helper.c`
- Purpose: helper layer for DRM framebuffers backed by DMA GEM objects, mainly for plane scanout address calculation, non-coherent cache syncing, and panic-time scanout access.
- Important symbols:
  - `drm_fb_dma_get_gem_obj()` fetches plane GEM storage via `drm_gem_fb_get_obj()` and casts to `drm_gem_dma_object`.
  - `drm_fb_dma_get_gem_addr()` computes bus address from framebuffer offsets, plane subsampling, source crop (`state->src_x/src_y`), and block geometry from `drm_format_info_*`.
  - `drm_fb_dma_sync_non_coherent()` iterates damaged rectangles and calls `dma_sync_single_for_device()` for non-coherent DMA mappings.
  - `drm_fb_dma_get_scanout_buffer()` exposes a panic handler scanout buffer only for linear, CPU-accessible, already-vmapped primary-plane DMA buffers.
- Dependencies: DRM framebuffer/GEM DMA helpers, plane state damage iteration, Linux DMA mapping API, panic scanout ABI.
- Integration role: used by DMA-backed DRM drivers for normal plane update paths and panic rendering paths without duplicating address math or cache-maintenance logic.
- Risks:
  - `drm_fb_dma_sync_non_coherent()` dereferences `dma_obj` without a visible null check after `drm_fb_dma_get_gem_obj()`.
  - Damage sync ignores `clip.x1/x2` and flushes full scanlines, which is safe but potentially expensive.
  - Panic scanout only works if the driver mapped the primary plane before panic; helper intentionally avoids `vmap()` in panic context.
- Study notes: address calculation is format-aware at block granularity, not plain pixel byte offset; subsampled planes use `hsub/vsub` only for planes `> 0`.

## `sources/bpf-next/drivers/gpu/drm/drm_fb_helper.c`
- Purpose: core fbdev-emulation helper for DRM, covering helper lifecycle, hotplug, suspend/resume, damage tracking, fbdev callbacks, color maps, panning, and initial framebuffer sizing/probing.
- Important configuration:
  - `drm_fbdev_emulation` module param gates most functionality.
  - `drm_fbdev_overalloc` scales allocated fbdev surface height.
  - `drm_leak_fbdev_smem` optionally exposes physical `smem_start`, explicitly marked unsafe/legacy.
- Important symbols:
  - Lifecycle: `drm_fb_helper_prepare()`, `drm_fb_helper_init()`, `drm_fb_helper_fini()`, `drm_fb_helper_unprepare()`.
  - Damage path: `drm_fb_helper_damage_*()`, `drm_fb_helper_deferred_io()`, worker `drm_fb_helper_damage_work()`, callback dispatch `drm_fb_helper_fb_dirty()`.
  - State restore and hotplug: `drm_fb_helper_restore_fbdev_mode_unlocked()`, `drm_fb_helper_initial_config()`, `drm_fb_helper_hotplug_event()`.
  - fbdev ops support: blanking, `setcmap`, `check_var`, `set_par`, `pan_display`, `ioctl(FBIO_WAITFORVSYNC)`, suspend wrappers.
  - Sizing: `drm_fb_helper_find_sizes()` derives format, surface dimensions, and visible fb dimensions from active modesets/connectors.
- Dependencies: fbdev core, DRM client/modeset APIs, atomic and legacy modesetting paths, damage helpers, vblank waiting, connector iteration, gamma LUT blob properties.
- Integration role: central bridge between DRM KMS objects and legacy fbdev userspace/fbcon. Driver-specific fbdev implementations plug in via `drm_driver.fbdev_probe()` and `drm_fb_helper_funcs`.
- Risks:
  - Multiple locking domains interact: `fb_helper->lock`, `client.modeset_mutex`, global modeset locks, console lock, internal master acquire/release.
  - Hotplug restore deliberately races in forced paths to preserve legacy behavior.
  - Deferred setup and delayed hotplug flags require careful sequencing around early boot/hotplug.
  - `check_var()` explicitly rejects most format changes; fbdev userspace assumptions beyond geometry/panning are not honored.
- Study notes: this file is the policy-heavy fbdev emulation core; DMA/shmem/TTM backends below mainly provide storage/probe details and reuse this machinery.

## `sources/bpf-next/drivers/gpu/drm/drm_fbdev_dma.c`
- Purpose: fbdev emulation backend for DMA-backed DRM dumb buffers, with either direct DMA memory exposure or a shadow-buffer path when dirty tracking/deferred I/O is needed.
- Important symbols:
  - `drm_fbdev_dma_fb_ops` and `drm_fbdev_dma_shadowed_fb_ops` define fbdev file operations.
  - `drm_fbdev_dma_damage_blit_real()` copies clip rectangles from shadow/system buffer into mapped DMA buffer, including sub-byte format packing cases.
  - `drm_fbdev_dma_helper_fb_dirty()` optionally blits damage first, then calls `fb->funcs->dirty()`.
  - `drm_fbdev_dma_driver_fbdev_probe()` allocates dumb client buffer, vmaps it, wires helper state, and chooses direct vs shadowed tail setup.
- Dependencies: DRM fb helper, DRM client dumb-buffer API, GEM DMA objects, `iosys_map`, fb deferred I/O helpers, module refcounting through driver `fops->owner`.
- Integration role: default fbdev probe implementation for drivers using `drm_gem_dma_helper`; lets them delegate fbdev setup to a shared backend.
- Risks:
  - Direct path exposes mapped DMA memory through `screen_buffer`; code warns out on I/O memory mappings and expects regular CPU-accessible memory.
  - Shadowed path duplicates content and relies on damage flushing correctness for display coherence.
  - Cleanup paths assume `fb_helper->dev` still valid and must balance vmap/vunmap and buffer lifecycle precisely.
- Study notes: direct tail is favored when framebuffer has no `dirty` callback; if `dirty` exists, the backend uses a shadow buffer because deferred I/O needs page-backed system memory.

## `sources/bpf-next/drivers/gpu/drm/drm_fbdev_shmem.c`
- Purpose: fbdev emulation backend for shmem-backed GEM buffers, using deferred I/O against a vmapped shmem buffer.
- Important symbols:
  - `drm_fbdev_shmem_fb_mmap()` routes mmap through `fb_deferred_io_mmap()` and applies write-combine page protection when `shmem->map_wc` is set.
  - `drm_fbdev_shmem_get_page()` returns backing pages from `shmem->pages[]` for deferred I/O.
  - `drm_fbdev_shmem_helper_fb_dirty()` forwards clip damage to framebuffer `dirty()` callback.
  - `drm_fbdev_shmem_driver_fbdev_probe()` allocates dumb buffer, vmaps it, fills `fb_info`, and enables deferred I/O.
- Dependencies: GEM shmem helper types, fb deferred I/O, DRM client dumb-buffer API, DRM fb helper core.
- Integration role: shared fbdev probe path for shmem GEM drivers; unlike DMA shadowing, it can use the mapped shmem buffer directly while still satisfying deferred-I/O page requirements.
- Risks:
  - `drm_fbdev_shmem_get_page()` depends on `shmem->pages[]` being populated and protected by an active vmap; stale assumptions here would break deferred I/O.
  - I/O-memory mappings are explicitly rejected.
  - `FBINFO_READS_FAST` is inverted relative to `map_wc`; cached mappings are treated as fast-to-read.
- Study notes: this backend is structurally similar to DMA/TTM but is the simplest deferred-I/O case because the framebuffer storage is already normal page-backed memory.

## `sources/bpf-next/drivers/gpu/drm/drm_fbdev_ttm.c`
- Purpose: fbdev emulation backend for TTM-backed dumb buffers using a shadow system-memory buffer plus deferred I/O and blit-on-dirty.
- Important symbols:
  - `drm_fbdev_ttm_damage_blit_real()` mirrors the DMA shadow blitter, including sub-byte pixel packing.
  - `drm_fbdev_ttm_damage_blit()` transiently maps the client buffer locally with `drm_client_buffer_vmap_local()` under `fb_helper->lock`.
  - `drm_fbdev_ttm_helper_fb_dirty()` blits from shadow buffer, then optionally calls framebuffer `dirty()`.
  - `drm_fbdev_ttm_driver_fbdev_probe()` allocates dumb buffer plus `vzalloc()` shadow buffer and enables deferred I/O.
- Dependencies: DRM client buffer APIs, TTM-backed dumb-buffer implementations behind `drm_fbdev_ttm.h`, fb helper/deferred I/O, `iosys_map`.
- Integration role: shared fbdev backend for TTM drivers where backing storage may move, so dirty flushes must pin/map the BO for each blit rather than holding a permanent CPU mapping.
- Risks:
  - Dirty flush path depends on successful local vmap each time; transient mapping failures surface as dirty failures.
  - Comment notes serialization is only against fbdev modeset operations via `fb_helper->lock`; broader BO movement assumptions are delegated to reservation handling inside buffer mapping.
  - Shadow buffer doubles memory use.
- Study notes: compared with DMA/shmem, TTM here treats the real scanout BO as less stable/less directly CPU-friendly, so shadowing is mandatory.

## `sources/bpf-next/drivers/gpu/drm/drm_file.c`
- Purpose: DRM core file-descriptor lifecycle and event delivery implementation, including open/release paths, per-file state allocation, async event queues, fdinfo reporting, and anonymous/mock DRM files.
- Important symbols:
  - Open/close: `drm_open()`, `drm_open_helper()`, `drm_release()`, `drm_release_noglobal()`, `drm_close_helper()`.
  - Per-file state: `drm_file_alloc()`, `drm_file_free()`, `drm_file_update_pid()`.
  - Event path: `drm_read()`, `drm_poll()`, `drm_event_reserve_init*()`, `drm_event_cancel_free()`, `drm_send_event*()`.
  - Stats/fdinfo: `drm_show_memory_stats()`, `drm_show_fdinfo()`, `drm_fdinfo_print_size()`, `drm_print_memory_stats()`.
  - Test/internal helper: `mock_drm_getfile()`.
- Dependencies: DRM GEM/syncobj/prime subsystems, debugfs client accounting, anon inodes, RCU/pid tracking, DMA fences, poll/waitqueues, optional old-driver global mutex behavior.
- Integration role: every DRM driver’s `file_operations` typically enters here for `open`, `release`, `read`, and `poll`; event-producing KMS and render paths rely on this queueing model.
- Risks:
  - Legacy `drm_global_mutex` remains for drivers with deprecated `load/unload`, so behavior differs by driver capabilities.
  - Event buffering is bounded by `file_priv->event_space`; producers must reserve correctly or userspace can starve on oversized/unread events.
  - `drm_read()` has a careful unlock/sleep/relock loop; correctness depends on event list and `event_space` accounting staying paired.
- Study notes: this file is a key ABI boundary. `drm_show_memory_stats()` uses GEM object callbacks (`rss`, `status`) when available, so fdinfo accuracy varies by driver implementation.

## `sources/bpf-next/drivers/gpu/drm/drm_flip_work.c`
- Purpose: tiny deferred-work utility for page-flip related callbacks: queue items cheaply, then commit them to a workqueue at a chosen synchronization point such as vblank.
- Important symbols:
  - `drm_flip_work_queue()` allocates `drm_flip_task` and queues it, or falls back to immediate execution if allocation fails.
  - `drm_flip_work_commit()` moves queued tasks to the committed list and schedules the worker.
  - `flip_worker()` drains committed tasks in batches and invokes `work->func`.
  - `drm_flip_work_init()` / `drm_flip_work_cleanup()` manage structure setup and teardown.
- Dependencies: Linux workqueues, list/spinlock primitives, `drm_can_sleep()` to choose GFP flags.
- Integration role: lets interrupt/vblank-side code defer heavier or sleepable follow-up work while preserving explicit “commit now” semantics.
- Risks:
  - Allocation failure causes synchronous execution in caller context, which may violate latency assumptions if callers forget this fallback.
  - Cleanup only warns on non-empty queues; callers must flush/drain externally before destruction.
- Study notes: the structure uses two lists, `queued` and misspelled `commited` in code/API storage, which is harmless but worth recognizing when grepping.

## `sources/bpf-next/drivers/gpu/drm/drm_format_helper.c`
- Purpose: DRM framebuffer copy, byte-swap, and format-conversion helpers, primarily optimized around XRGB8888 source data and `iosys_map` destinations.
- Important symbols:
  - Conversion-state API: `drm_format_conv_state_init()`, `copy()`, `reserve()`, `release()` manage reusable temporary buffers.
  - Copy helpers: `drm_fb_clip_offset()`, `drm_fb_memcpy()`, `drm_fb_swab()`.
  - Core transform engines: `__drm_fb_xfrm()`, `__drm_fb_xfrm_toio()`, `drm_fb_xfrm()`.
  - Packed conversion line helpers: `drm_fb_xfrm_line_32to8/16/24/32`.
  - Exported format conversions: many `drm_fb_xrgb8888_to_*` routines plus `drm_fb_argb8888_to_argb4444()`, grayscale/mono/gray2 conversions.
- Dependencies: `iosys_map`, framebuffer format metadata, `drm_format_internal.h` pixel converters, `memcpy_toio()`, clipping rectangles.
- Integration role: common implementation used by simple display drivers that accept only a native format but want to advertise more common userspace formats like XRGB8888.
- Risks:
  - Most helpers state `TODO` for multi-plane support; many paths effectively assume single-plane RGB input.
  - Some functions assume source is CPU-memory, not I/O memory.
  - Cached-vs-uncached source hint materially changes performance; wrong hints hurt throughput.
  - Mono/gray2 helpers assume `DRM_FORMAT_XRGB8888` and do their own line scratch allocation.
- Study notes: the line helpers pack pixels in endian-aware batches for speed. The conversion-state object exists to amortize scratch allocation across repeated clip conversions.

## `sources/bpf-next/drivers/gpu/drm/drm_format_internal.h`
- Purpose: internal inline pixel-conversion primitives used by `drm_format_helper.c`.
- Important symbols:
  - XRGB8888 converters to grayscale, RGB332, RGB565, RGB565BE, 1555/5551 variants, RGB888/BGR888, 8888 alpha/filler variants, and 10-bit formats.
  - `drm_pixel_argb8888_to_argb4444()` for ARGB source down-conversion.
- Dependencies: only lightweight kernel bit/swab/type headers; all conversions operate on raw little-endian pixel values in `u32`.
- Integration role: encapsulates per-pixel bit manipulation so higher-level blitters can compose line and rectangle transforms without duplicating color math.
- Risks:
  - Comments explicitly frame these as raw little-endian pixel helpers; misuse with host-endian assumptions would be wrong.
  - Coverage is intentionally selective and biased toward XRGB8888 input.
- Study notes: alpha-setting helpers synthesize opaque alpha bits rather than preserving transparency when converting from XRGB inputs.

## `sources/bpf-next/drivers/gpu/drm/drm_fourcc.c`
- Purpose: central DRM pixel-format metadata and legacy-fb-format translation layer.
- Important symbols:
  - `drm_mode_legacy_fb_format()` maps legacy `(bpp, depth)` pairs to DRM fourcc.
  - `drm_driver_legacy_fb_format()` applies driver mode-config quirks for host byte order and preferred XBGR 30bpp.
  - `drm_driver_color_mode_format()` maps fbdev command-line color modes to fourcc.
  - `__drm_format_info()` is the static format table for many RGB and YUV formats.
  - Query helpers: `drm_format_info()`, `drm_get_format_info()`, `drm_format_info_block_width/height/bpp/min_pitch()`.
- Dependencies: DRM mode-config quirks, format table consumers throughout framebuffer and plane code.
- Integration role: foundational metadata source used by framebuffer validation, plane address math, fbdev sizing, and format conversion helpers.
- Risks:
  - Unsupported formats return `NULL` internally; public `drm_format_info()` also emits a warning.
  - `drm_get_format_info()` lets drivers override metadata via mode-config callback, so downstream logic may depend on driver-specific format info rather than the static table.
  - Some formats have `cpp == 0` and rely on block geometry instead; callers must use the proper helpers, not assume `cpp`.
- Study notes: the table carries more than bpp: subsampling, block dimensions, number of planes, alpha/YUV/indexed flags, and modifier-sensitive callers may bypass the static table.

## `sources/bpf-next/drivers/gpu/drm/drm_framebuffer.c`
- Purpose: DRM core framebuffer object implementation and KMS framebuffer ioctls: create, query, dirty, close, remove, and lifetime management.
- Important symbols:
  - Validation/creation: `drm_mode_addfb()`, `drm_mode_addfb2()`, `drm_internal_framebuffer_create()`, `framebuffer_check()`.
  - Query/removal: `drm_mode_getfb()`, `drm_mode_getfb2_ioctl()`, `drm_mode_rmfb()`, `drm_mode_closefb_ioctl()`, `drm_mode_dirtyfb_ioctl()`.
  - Lifetime/core object ops: `drm_framebuffer_init()`, `lookup()`, `cleanup()`, `remove()`, `free()`, `unregister_private()`, `drm_fb_release()`.
  - Removal internals: `atomic_remove_fb()` and `legacy_remove_fb()` clear active plane/CRTC usage before dropping refs.
- Dependencies: DRM mode object infrastructure, GEM handle creation/deletion, mode-config limits/quirks, atomic state machinery, legacy modeset helpers, userspace copy helpers.
- Integration role: this is the user-visible framebuffer ABI layer between addfb/getfb/rmfb ioctls and driver `fb_create` / framebuffer function callbacks.
- Risks:
  - Validation is strict around pitch/offset/modifier/unused-plane fields; callers must honor block-based formats and same-modifier-per-plane rules.
  - `drm_mode_rmfb()` may need asynchronous work-stack cleanup when active references remain.
  - GETFB/GETFB2 deliberately hide handles from non-master/non-root callers; security-sensitive ABI behavior lives here.
  - `drm_framebuffer_remove()` explicitly notes userspace can race and recreate usage after cleanup, yielding active fb usage with `fb-id == 0`.
- Study notes: handle references for framebuffer planes are tracked via `DRM_FRAMEBUFFER_HAS_HANDLE_REF(i)` internal flags, so framebuffer init/cleanup participates in GEM handle lifetime as well as framebuffer refcounting.
