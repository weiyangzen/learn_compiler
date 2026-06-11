## `sources/bpf-next/drivers/gpu/drm/drm_prime.c`
- Purpose: DRM PRIME/GEM dma-buf interop core. It implements fd↔handle import/export, per-file de-duplication caches, generic GEM dma-buf ops, and helper glue for map/mmap/vmap/import/export paths.
- Important symbols: `drm_prime_add_buf_handle()` / lookup/remove maintain two rbtrees in `drm_prime_file_private` keyed by `dma_buf *` and handle; `drm_gem_prime_fd_to_handle()` and `drm_gem_prime_handle_to_dmabuf()/..._fd()` are the main userspace-facing helpers; `drm_gem_prime_dmabuf_ops` wires attach/detach/map/unmap/mmap/vmap/release; `drm_gem_prime_import_dev()` and `drm_prime_gem_destroy()` define import lifetime rules.
- Dependencies/integration/risks: depends on dma-buf, GEM, reservation locks, sg_table helpers, and driver hooks such as `gem_prime_import`, `gem_prime_import_sg_table`, `get_sg_table`, `pin/unpin`, `mmap`. Locking and refcounting are central study points: `prime.lock`, `object_name_lock`, `dma_buf_get/put`, `drm_gem_object_get/put`, and self-import short-circuiting. Risk areas are cache coherence with handle close paths, reliance on weak cache entries, and permanent pinning behavior for helper-based import/export.

## `sources/bpf-next/drivers/gpu/drm/drm_print.c`
- Purpose: common DRM printing/logging backend for debug categories, `drm_printer` sinks, coredump/seq_file output, and register/hexdump helpers.
- Important symbols/config: global module/debug knob `__drm_debug`; dynamic-debug integration via `DECLARE_DYNDBG_CLASSMAP` when `CONFIG_DRM_USE_DYNAMIC_DEBUG`; printer backends `__drm_puts_coredump`, `__drm_printfn_*`, `drm_puts()`, `drm_printf()`, `drm_print_bits()`, `drm_print_regset32()`, `drm_print_hex_dump()`.
- Dependencies/integration/risks: integrates with `dev_printk`, `seq_file`, debugfs regsets, dynamic debug, and DRM category macros like `__drm_debug_enabled()`. Study how `drm_printer` abstracts multiple output targets and how origin/prefix are threaded through `__drm_dev_vprintk()`. Risk is mostly formatting-path correctness and coredump offset/remain bookkeeping rather than algorithmic complexity.

## `sources/bpf-next/drivers/gpu/drm/drm_privacy_screen.c`
- Purpose: core privacy-screen provider/consumer class so non-KMS platform drivers can expose privacy-screen state and KMS drivers can consume it through standard connector properties.
- Important symbols: global lookup/device lists with `drm_privacy_screen_lookup_add/remove()` and `drm_privacy_screen_get()/put()`; state APIs `drm_privacy_screen_set_sw_state()`, `drm_privacy_screen_get_state()`; notifier APIs; provider registration via `drm_privacy_screen_register()/unregister()` plus sysfs attributes `sw_state` and `hw_state`.
- Dependencies/integration/risks: depends on `drm_class`, generic device model, notifier chains, and three public headers for machine/consumer/driver roles. Matching is fuzzy and precedence-based (`dev+con > dev > con`), so study the lookup algorithm and deferred-probe behavior (`-EPROBE_DEFER`). Risk areas are provider lifetime versus lookup list contents, correct locking around `priv->ops`, and honoring locked HW state semantics.

## `sources/bpf-next/drivers/gpu/drm/drm_privacy_screen_x86.c`
- Purpose: x86-specific bootstrap for the privacy-screen lookup table, auto-detecting known providers and registering one static lookup entry at init time.
- Important symbols/config: gated by `CONFIG_X86`; optional detectors behind `CONFIG_THINKPAD_ACPI` and `CONFIG_CHROMEOS_PRIVACY_SCREEN`; `drm_privacy_screen_lookup_init()` selects the first matching provider and copies it into `arch_lookup`, `..._exit()` removes it.
- Dependencies/integration/risks: uses ACPI discovery (`acpi_get_devices`, `acpi_evaluate_integer`, `acpi_dev_present`) and feeds results into the generic lookup list from `drm_privacy_screen.c`. Study notes: only one provider is registered, and the data table is `__initconst` so a writable copy is required. Risk is narrow platform coverage and hard-coded provider names.

## `sources/bpf-next/drivers/gpu/drm/drm_probe_helper.c`
- Purpose: connector probing/mode enumeration helper library plus HPD/polling infrastructure for KMS drivers.
- Important symbols/config: module param `drm_kms_helper_poll`; validation path `drm_connector_mode_valid()`, `drm_mode_validate_pipeline()`, `__drm_helper_update_and_validate()`; main probe entry `drm_helper_probe_single_connector_modes()`; hotplug/poll APIs `drm_kms_helper_poll_init/enable/disable/fini`, `drm_helper_hpd_irq_event()`, `drm_connector_helper_hpd_irq_event()`.
- Dependencies/integration/risks: depends on connector/encoder/crtc/bridge helper vtables, EDID helpers, sysfs hotplug events, delayed work, and modeset locking with `drm_modeset_acquire_ctx`. Study the lock/retry pattern around `-EDEADLK`, the difference between detect-only and full mode fill, and the fallback/no-EDID DP logic. Risk areas are polling races, connector status churn via `epoch_counter`, and drivers needing correct `polled` flags plus non-destructive `detect(force=false)` behavior.

## `sources/bpf-next/drivers/gpu/drm/drm_property.c`
- Purpose: DRM property object and blob implementation, including property creation helpers, value validation, and userspace get/create/destroy blob ioctls.
- Important symbols: `drm_property_create_*()` family for enum/bitmask/range/object/bool; `drm_property_add_enum()` and `drm_property_destroy()`; blob lifecycle `drm_property_create_blob()`, `drm_property_blob_get/put/lookup`, `drm_property_replace_*`; validation helpers `drm_property_change_valid_get/put()`.
- Dependencies/integration/risks: integrates with mode objects, per-device property/blob lists, userspace copy helpers, and atomic property storage on DRM objects. Study how property flags define legal value spaces and how blob/object properties return referenced objects to close lifetime races. Risk areas are strict flag/name validation, blob ownership across file-private lists, and callers needing external locking when swapping blob pointers.

## `sources/bpf-next/drivers/gpu/drm/drm_ras.c`
- Purpose: core DRM RAS node registry plus Generic Netlink handlers for listing nodes and querying error counters.
- Important symbols: global `DEFINE_XARRAY_ALLOC(drm_ras_xa)` storing `drm_ras_node`; node APIs `drm_ras_node_register()/unregister()`; netlink dump/doit handlers `drm_ras_nl_list_nodes_dumpit()`, `drm_ras_nl_get_error_counter_dumpit()`, `..._doit()`, with helper paths `get_node_error_counter()` and `msg_reply_value()`.
- Dependencies/integration/risks: depends on `drm_ras_nl.h`, generated UAPI enums/attrs, xarray, and Generic Netlink multipart dump state via `drm_ras_ctx`. Study the contract for `query_error_counter()` and sparse counter ranges using `-ENOENT` to skip IDs. Visible risk: `ret` is not initialized before some dump loops, and `doit_reply_value()` returns early on query failure without freeing the allocated skb, so this new code deserves extra review.

## `sources/bpf-next/drivers/gpu/drm/drm_ras_genl_family.c`
- Purpose: tiny lifecycle wrapper around the generated `drm_ras` Generic Netlink family.
- Important symbols: static `registered` guard; `drm_ras_genl_family_register()` calls `genl_register_family(&drm_ras_nl_family)`; `..._unregister()` conditionally unregisters.
- Dependencies/integration/risks: integrates with DRM core init/exit (`drm_drv_init()` / `drm_drv_exit()` per comments) and the generated family object in `drm_ras_nl.c`. Risk is minimal; the only meaningful state is avoiding double unregister.

## `sources/bpf-next/drivers/gpu/drm/drm_ras_nl.c`
- Purpose: auto-generated Generic Netlink family/ops/policy description for the DRM RAS API.
- Important symbols/config: per-command `nla_policy` arrays for `GET_ERROR_COUNTER` do/dump; `drm_ras_nl_ops[]` split-op table mapping commands to handlers with `GENL_ADMIN_PERM`; `drm_ras_nl_family` sets name/version, `parallel_ops`, and module ownership.
- Dependencies/integration/risks: pure glue between UAPI attributes in `uapi/drm/drm_ras.h` and the hand-written handlers in `drm_ras.c`. Study this as ABI surface: command IDs, maxattr values, dump vs doit split, and admin permission requirements. Risk comes from generated/API mismatch rather than local logic.

## `sources/bpf-next/drivers/gpu/drm/drm_ras_nl.h`
- Purpose: generated internal header exposing the DRM RAS netlink handlers and family object.
- Important symbols: prototypes for `drm_ras_nl_list_nodes_dumpit()`, `drm_ras_nl_get_error_counter_doit()`, `..._dumpit()`, and `extern struct genl_family drm_ras_nl_family`.
- Dependencies/integration/risks: included by the RAS core and family registration unit; also includes netlink/genetlink and UAPI DRM RAS definitions. Risk is low; it is ABI-plumbing, not algorithmic code.

## `sources/bpf-next/drivers/gpu/drm/drm_rect.c`
- Purpose: rectangle math helpers used across display plane/clipping/scaling/rotation code.
- Important symbols: intersection/clipping via `drm_rect_intersect()` and `drm_rect_clip_scaled()`; scale calculation via `drm_rect_calc_hscale()/vscale()` and internal `drm_calc_scale()` / `clip_scaled()`; transform/debug helpers `drm_rect_rotate()`, `drm_rect_rotate_inv()`, `drm_rect_debug_print()`.
- Dependencies/integration/risks: depends on `drm_rect`/mode rotation flags and DRM debug printing. Study the fixed-point scaling behavior: it rounds differently for upscaling vs downscaling to preserve pessimistic limits and avoid flipping scale direction during clipping. Risk is mostly boundary math, zero-width/height handling, and callers needing to understand that source and destination rectangles are mutated in place.

## `sources/bpf-next/drivers/gpu/drm/drm_self_refresh_helper.c`
- Purpose: helper framework for panel self-refresh (PSR/SR) built on atomic commits and delayed work.
- Important symbols: per-CRTC `drm_self_refresh_data` with delayed `entry_work` and EWMA averages; work handler `drm_self_refresh_helper_entry_work()` builds an atomic commit that sets `self_refresh_active`; public helpers `drm_self_refresh_helper_update_avg_times()`, `..._alter_state()`, `..._init()`, `..._cleanup()`.
- Dependencies/integration/risks: depends on atomic state helpers, modeset locking/backoff, connector `self_refresh_aware`, and EWMA timing macros. Study the hidden-to-userspace model: normal commits can be rewritten to force modesets when exiting SR, and entry delay is derived from averaged entry/exit costs. Risk areas are delayed-work races during teardown, atomic retry paths, and drivers needing to reject SR-capable states in `atomic_check` when hardware/panel cannot actually enter SR.

## `sources/bpf-next/drivers/gpu/drm/drm_simple_kms_helper.c`
- Purpose: convenience helpers for very simple KMS/display-pipe drivers that only need one primary plane, one CRTC, and one encoder/connector path.
- Important symbols: `drm_simple_encoder_init()` / `__drmm_simple_encoder_alloc()`; CRTC/plane helper+func tables dispatching into `drm_simple_display_pipe_funcs`; `drm_simple_display_pipe_init()` wires plane, CRTC, encoder, and optional connector; `drm_simple_display_pipe_attach_bridge()` attaches downstream bridges.
- Dependencies/integration/risks: built on atomic helpers, bridge helpers, GEM FB prep fallback, and linear-only modifier support (`DRM_FORMAT_MOD_LINEAR`). Study which callbacks are optional and which silently fall back to generic helpers, especially FB prep/cleanup, state duplication/reset, and vblank hooks. Risk is mostly in driver misuse: unsupported modifiers, missing GEM support for default FB prep, or incomplete callback sets.

## `sources/bpf-next/drivers/gpu/drm/drm_suballoc.c`
- Purpose: ring-style suballocator for carving aligned ranges out of a fixed backing store and reclaiming them after fences signal.
- Important symbols: manager lifecycle `drm_suballoc_manager_init()/fini()`; allocation paths `drm_suballoc_alloc()`, `drm_suballoc_insert()`, `drm_suballoc_new()`; reclamation/free paths `drm_suballoc_free()`, internal hole movement `drm_suballoc_try_free()`, `drm_suballoc_next_hole()`, and optional debugfs dump.
- Dependencies/integration/risks: depends on `dma_fence`, wait queues, spin locking, and per-context free lists (`DRM_SUBALLOC_MAX_QUEUES`). Study the algorithm comment at the top: allocation prefers the region after the last allocation and advances toward the “oldest likely idle” ranges, waiting on earliest fences when needed. Risk areas are fairness/fragmentation, correct fence-context bucketing, and strict preconditions on size/alignment relative to manager limits.

## `sources/bpf-next/drivers/gpu/drm/drm_syncobj.c`
- Purpose: full DRM syncobj implementation, covering binary and timeline syncobjs, fd/handle import-export, waits, eventfd signaling, transfers, resets/signals, and query ioctls.
- Important symbols: object/handle lifecycle `drm_syncobj_create()`, `drm_syncobj_find()`, `drm_syncobj_get_handle()/get_fd()`, `drm_syncobj_open()/release()`; fence mutation via `drm_syncobj_replace_fence()` and `drm_syncobj_add_point()`; wait machinery around `syncobj_wait_entry`, `drm_syncobj_find_fence()`, `drm_syncobj_array_wait_timeout()`; eventfd integration with `syncobj_eventfd_entry`.
- Dependencies/integration/risks: depends heavily on dma-fence, dma-fence-chain timelines, sync_file, anon inodes, eventfd, xarray handle tables, and many DRM_SYNCOBJ ioctl flags. Study the distinction between binary point `0` semantics and timeline points, plus wait-for-submit vs wait-available behavior. Risk is high because of concurrency/refcount complexity: callback lists under `syncobj->lock`, chain lookup semantics, user copy paths, and subtle behavior when a timeline point is already signaled or not yet materialized.

## `sources/bpf-next/drivers/gpu/drm/drm_sysfs.c`
- Purpose: DRM sysfs/class infrastructure for minors and connectors, including standard connector attributes and hotplug/property uevents.
- Important symbols/config: global `drm_class`, `drm_sysfs_init()/destroy()`, connector add/remove helpers, minor allocation `drm_sysfs_minor_alloc()`, sysfs attributes `status`, `enabled`, `dpms`, `modes`, `connector_id`, binary `edid`, and event emitters `drm_sysfs_hotplug_event()`, `drm_sysfs_connector_hotplug_event()`, `drm_sysfs_connector_property_event()`.
- Dependencies/integration/risks: integrates with the Linux device model, ACPI companion binding, component links to Type-C connectors, connector mode probing, and DRM minor registration. Study how connector sysfs writes to `status` manipulate `connector->force` and immediately call `fill_modes()`. Risk areas are user-triggered reprobe side effects, lifetime of `connector->kdev`, and keeping sysfs links/components in sync with connector/DDC/fwnode presence.

## `sources/bpf-next/drivers/gpu/drm/drm_trace.h`
- Purpose: tracepoint definition header for a small DRM vblank-related trace set.
- Important symbols: `TRACE_EVENT` definitions for `drm_vblank_event`, `drm_vblank_event_queued`, and `drm_vblank_event_delivered`; `TRACE_SYSTEM drm`; `TRACE_INCLUDE_PATH ../../drivers/gpu/drm`.
- Dependencies/integration/risks: uses kernel tracepoint infrastructure and is paired with a single C file that defines `CREATE_TRACE_POINTS`. Study this as ABI/tooling surface for tracing rather than runtime logic. Risk is low; changes here affect trace event names/fields consumed by tracing tools.

## `sources/bpf-next/drivers/gpu/drm/drm_trace_points.c`
- Purpose: compilation unit that instantiates the tracepoints declared in `drm_trace.h`.
- Important symbols: `#define CREATE_TRACE_POINTS` before including `"drm_trace.h"`; includes `drm/drm_file.h` because trace event prototypes reference `struct drm_file *`.
- Dependencies/integration/risks: standard kernel tracepoint pattern; no standalone logic. Risk is negligible beyond build linkage if includes or trace declarations drift.
