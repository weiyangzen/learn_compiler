## `sources/bpf-next/include/drm/drm_gpusvm.h`
- Purpose: public DRM header for GPU shared virtual memory tracking. It models a per-`mm_struct` SVM space (`struct drm_gpusvm`), MMU interval notifiers (`struct drm_gpusvm_notifier`), tracked address subranges (`struct drm_gpusvm_range`), and page-state metadata (`struct drm_gpusvm_pages`).
- Important symbols: `struct drm_gpusvm_ops` is the driver extension point; only `invalidate()` is mandatory, while notifier/range alloc/free hooks are optional. Core lifecycle and range APIs are declared via `drm_gpusvm_init/fini/free`, `drm_gpusvm_range_find_or_insert/remove/evict/get_pages/unmap_pages`, plus lower-level page helpers like `drm_gpusvm_get_pages()` and `drm_gpusvm_scan_mm()`.
- Dependencies/configuration: depends on Linux MM internals (`mmu_notifier.h`, interval trees, `kref`) and DRM page-map abstractions (`drm_pagemap`, `dev_pagemap`). `CONFIG_LOCKDEP` adds `lock_dep_map` plus `drm_gpusvm_driver_set_lock()` annotation support.
- Integration role: sits beside `drm_gpuvm` but targets CPU/GPU shared VA invalidation and page migration state. The inline iterator macros expose notifier/range trees as list walks, making this header central to fault handling and invalidation paths in drivers implementing SVM.
- Risks/study notes: locking is critical. Comments explicitly distinguish data that must be updated under `notifier_lock`; iterator macros are only safe under the driver SVM lock or notifier lock, with `_safe` variants required for removal. The page flags encode subtle state combinations (`partial_unmap`, `has_devmem_pages`, `allow_mixed`) that likely drive migration correctness.

## `sources/bpf-next/include/drm/drm_gpuvm.h`
- Purpose: generic DRM GPU virtual address manager. It tracks GPU mappings (`struct drm_gpuva`) inside a VM (`struct drm_gpuvm`), plus per-object indirection/caching through `struct drm_gpuvm_bo`.
- Important symbols: map storage uses an RB/interval-tree hybrid plus list links in `drm_gpuva`. `drm_gpuvm_init/get/put`, `drm_gpuva_insert/remove/find*`, BO helpers (`drm_gpuvm_bo_create/find/evict`), lock-preparation helpers (`drm_gpuvm_prepare_*`, `drm_gpuvm_exec_*`), and split/merge map-operation builders (`drm_gpuvm_sm_map_ops_create`, `drm_gpuvm_sm_unmap_ops_create`, `drm_gpuvm_prefetch_ops_create`) define the public surface.
- Operation model: `struct drm_gpuva_op` and `struct drm_gpuva_ops` represent synthesized map/remap/unmap/prefetch work. `struct drm_gpuvm_ops` lets drivers supply custom allocators, validation, and split/merge callbacks (`sm_step_map/remap/unmap`), so drivers can embed these core structs in larger objects.
- Dependencies/integration: depends on GEM, `dma_resv`, `drm_exec`, Linux lists/RB trees. `DRM_GPUVM_RESV_PROTECTED` and `DRM_GPUVM_IMMEDIATE_MODE` govern how reservation/gpuva locking is expected to work across shared and external BOs.
- Risks/study notes: concurrency and lifetime are the hard parts. The header mixes VM-level krefs, BO-level krefs, extobj/evict side lists, and deferred cleanup (`bo_defer`). There is also a visible maintenance smell: `drm_gpuvm_resv_held` and `drm_gpuvm_resv_assert_held` are each defined twice in this header. Iterator macro `drm_gpuvm_bo_for_each_va` appears to use `(vm_bo)` instead of `(vm_bo__)`, worth validating against the implementation tree.

## `sources/bpf-next/include/drm/drm_ioctl.h`
- Purpose: core DRM ioctl descriptor/header. It standardizes ioctl handler typedefs, permission flags, descriptor tables, and dispatcher entry points.
- Important symbols: `drm_ioctl_t`, `drm_ioctl_compat_t`, `enum drm_ioctl_flags`, and `struct drm_ioctl_desc`. `DRM_IOCTL_DEF_DRV()` is the table-construction macro used by drivers to populate per-driver command arrays.
- Dependencies/integration: tied to Linux ioctl encoding (`asm/ioctl.h`) and DRM file/device objects. Public entry points are `drm_ioctl()`, `drm_ioctl_kernel()`, `drm_compat_ioctl()`, `drm_ioctl_flags()`, plus trivial handlers `drm_noop()` and `drm_invalid_op()`.
- Integration role: this header is the policy layer between driver ioctl implementations and common DRM dispatch. Flags distinguish authentication, master-only, root-only, and render-node-allowed behavior.
- Risks/study notes: authorization semantics matter more than mechanics here. `DRM_AUTH` and `DRM_RENDER_ALLOW` are expected to be paired for render-capable ioctls; misuse would expose privileged ioctls on render nodes or incorrectly deny them.

## `sources/bpf-next/include/drm/drm_kunit_helpers.h`
- Purpose: KUnit-only helper API for constructing mock DRM devices and common KMS objects in tests.
- Important symbols: allocation helpers for `struct device` and `struct drm_device`, atomic state creation, primary plane/CRTC creation, connector enablement, and display-mode utilities (`drm_kunit_display_mode_from_cea_vic`).
- Dependencies/configuration: depends on `kunit/test.h`, `drm_drv.h`, and device-managed allocation. The inline `__drm_kunit_helper_alloc_drm_device()` allocates a temporary `drm_driver`, sets `driver_features`, and passes it to the more general constructor.
- Integration role: provides test scaffolding without forcing each DRM unit test to open-code fake device/driver creation.
- Risks/study notes: these helpers encode assumptions about devm lifetime and test-managed cleanup. For research, pay attention to the “embedded `drm_device` inside outer type” pattern used by the macros; tests rely on correct `size` and `offsetof()`.

## `sources/bpf-next/include/drm/drm_lease.h`
- Purpose: leasing interface for DRM masters and mode objects. It exposes ownership queries, lease checks, revoke/destroy helpers, and lease-related ioctls.
- Important symbols: `drm_lease_owner()`, `drm_lease_destroy()`, `drm_lease_held()`, `_drm_lease_held()`, `drm_lease_revoke()`, and the four mode ioctls for create/list/get/revoke lease.
- Dependencies/integration: forward-declares `drm_master`, `drm_file`, `drm_device`; integrates with mode-object permission checks elsewhere in DRM.
- Integration role: this is the narrow public surface for DRM object leasing, letting KMS resources be delegated to sub-clients while preserving master ownership structure.
- Risks/study notes: `_drm_lease_held()` suggests an internal/raw check distinct from the public wrapper. The actual policy is not visible here, so consumers should treat lease checks as part of object lookup/authorization, not a standalone convenience.

## `sources/bpf-next/include/drm/drm_managed.h`
- Purpose: DRM-managed resource API, analogous to devres but tied to `struct drm_device` lifetime. It provides cleanup actions, managed allocations, and managed mutex/workqueue helpers.
- Important symbols: `drmm_add_action`, `drmm_add_action_or_reset`, `drmm_release_action`, `drmm_kmalloc/kzalloc/kmalloc_array/kcalloc/kstrdup/kfree`, `drmm_mutex_init`, and `drmm_alloc_ordered_workqueue`.
- Dependencies/configuration: uses GFP allocation flags, overflow checking, mutexes, workqueues, and DRM device final `drm_dev_put()` cleanup ordering. Cleanup functions are passed as `drmres_release_t`.
- Integration role: simplifies driver teardown by tying resource release to DRM device lifetime rather than probe/remove spaghetti.
- Risks/study notes: the API is intentionally LIFO for cleanup actions. `drmm_add_action_or_reset()` changes failure semantics by running cleanup immediately on registration failure, so callers must ensure idempotent release logic. The array helpers explicitly guard multiplication overflow.

## `sources/bpf-next/include/drm/drm_mipi_dbi.h`
- Purpose: helper layer for small MIPI DBI LCD controllers, especially SPI-backed “Type C” panels, built on top of DRM simple KMS helpers.
- Important symbols: `struct mipi_dbi` encapsulates transport and GPIO state; `struct mipi_dbi_dev` embeds `struct drm_device` with fixed mode, format, offsets, regulators, backlight, and transfer buffers. Transport helpers include `mipi_dbi_spi_init`, `mipi_dbi_command_*`, `mipi_dbi_spi_transfer`, and power/reset helpers.
- Dependencies/integration: depends heavily on atomic/KMS helpers, GEM shadow helpers, framebuffer helpers, SPI/GPIO/regulator/backlight types. Macros like `DRM_MIPI_DBI_PLANE_FUNCS`, `..._HELPER_FUNCS`, `..._CRTC_FUNCS`, and `..._MODE_CONFIG_FUNCS` provide canned vtable fragments for tiny drivers.
- Integration role: reduces boilerplate for DBI panel drivers by pairing a minimal DRM device with bus-specific command transport and shadow-buffer updates.
- Risks/study notes: `mipi_dbi_command()` assumes `dbi->spi` exists for error logging, which fits Type C but is a coupling worth noticing. `swap_bytes`, `write_memory_bpw`, and `tx_buf9` reflect transport quirks that can easily break scanout formatting if configured incorrectly.

## `sources/bpf-next/include/drm/drm_mipi_dsi.h`
- Purpose: core MIPI DSI bus/peripheral API. It defines DSI messages/packets, host and device abstractions, DCS/generic transfer helpers, and convenience macros for repeated panel command sequences.
- Important symbols: `struct mipi_dsi_msg`, `struct mipi_dsi_packet`, `struct mipi_dsi_host_ops`, `struct mipi_dsi_host`, `struct mipi_dsi_device`, `struct mipi_dsi_multi_context`, and `struct mipi_dsi_driver`. Large helper surface covers host/device registration, attach/detach, compression, generic read/write, and DCS command families.
- Dependencies/configuration: depends on Linux device model, delays, OF lookup helpers, and DRM DSC types. Mode flags and pixel formats encode core DSI link configuration. `mipi_dsi_pixel_format_to_bpp()` is an inline format translator.
- Integration role: common transport/control API used by panel and bridge drivers; the `*_multi` and `mipi_dsi_dual*` helpers are specifically aimed at batching error handling or mirroring commands across dual-DSI links.
- Risks/study notes: the header itself warns that `mipi_dsi_dual()` re-evaluates arguments twice, so callers must avoid side-effecting expressions. `mipi_dsi_multi_context.accum_err` intentionally turns later operations into no-ops after first failure, which is convenient but can hide partial-sequence state unless callers inspect the final error.

## `sources/bpf-next/include/drm/drm_mm.h`
- Purpose: DRM’s generic range allocator for GPU-visible address spaces and memory regions, with allocation, reservation, interval lookup, and eviction scanning support.
- Important symbols: `struct drm_mm_node`, `struct drm_mm`, `struct drm_mm_scan`, `enum drm_mm_insert_mode`, and APIs such as `drm_mm_init/takedown`, `drm_mm_insert_node_in_range`, `drm_mm_remove_node`, `drm_mm_reserve_node`, scan helpers, and iterator macros.
- Data structure design: nodes live in ordered lists plus RB trees for intervals and hole search (`holes_size`, `holes_addr`), with per-node hole metadata. Optional `color_adjust()` lets drivers further constrain placements, e.g. guard pages or bank/coloring rules.
- Dependencies/configuration: depends on Linux lists/RB trees/spinlocks; `CONFIG_DRM_DEBUG_MM` upgrades `DRM_MM_BUG_ON()` and records stack depot handles for debugging.
- Integration role: foundational allocator used by many DRM subsystems and drivers when carving GPU VA, GTT, or VRAM-like linear regions.
- Risks/study notes: iterator contracts are strict. `drm_mm_for_each_node_in_range()` can misbehave if the queried range exceeds allocator bounds, as documented. Scan mode temporarily restricts allowed operations to add/remove from the scan list only, so eviction workflows must be carefully serialized.

## `sources/bpf-next/include/drm/drm_mode_config.h`
- Purpose: central KMS mode-configuration state for a DRM device, plus driver-global callbacks for framebuffer creation, mode validation, and atomic check/commit.
- Important symbols: `struct drm_mode_config_funcs` and the very large `struct drm_mode_config`. Public lifecycle is `drmm_mode_config_init()`, `drm_mode_config_reset()`, and `drm_mode_config_cleanup()`.
- Dependencies/integration: ties together modeset locks, object/tile IDRs, connector/encoder/plane/CRTC/property lists, framebuffer tracking, polling work, blob properties, and the default KMS property pointers. It is the global nexus for atomic and legacy KMS state.
- Integration role: every modesetting driver fills this structure on `struct drm_device`. Driver hooks like `fb_create`, `atomic_check`, and `atomic_commit` are effectively the top-level KMS ABI implementation points.
- Risks/study notes: the comments are almost a contract specification. Atomic hooks must separate validation from commit, avoid extra lock acquisition in commit, and preserve current display enablement semantics. The structure also carries many legacy quirks (`quirk_addfb_*`, `fb_modifiers_not_supported`) that affect user ABI and compatibility.

## `sources/bpf-next/include/drm/drm_mode_object.h`
- Purpose: base type and property container for user-visible DRM mode objects.
- Important symbols: `struct drm_mode_object`, `struct drm_object_properties`, and APIs for lookup/refcount/property access: `drm_mode_object_find/get/put`, `drm_object_property_set_value/get_value/get_default_value`, `drm_object_attach_property`, and `drm_mode_object_lease_required()`.
- Dependencies/integration: depends on `kref`, DRM leasing, and the property system. `DRM_OBJECT_MAX_PROPERTY` fixes the inline property/value array size at 64.
- Integration role: shared substrate for KMS objects such as framebuffers, connectors, and property blobs. It centralizes userspace ID, type tagging, property attachment, and optional dynamic-lifetime refcounting.
- Risks/study notes: the comments explicitly warn that atomic drivers should not use the mutable property value array for live state; mutable values belong in per-object atomic state. That split is a frequent source of confusion when reading DRM property code.

## `sources/bpf-next/include/drm/drm_modes.h`
- Purpose: kernel-internal display-mode representation and related mode construction, conversion, validation, sorting, and parsing utilities.
- Important symbols: `enum drm_mode_status`, `struct drm_display_mode`, initializer macros (`DRM_MODE`, `DRM_MODE_INIT`, `DRM_SIMPLE_MODE`), equality/match helpers, timing conversion helpers, CVT/GTF generators, OF parsing helpers, and command-line mode parsing.
- Dependencies/integration: depends on HDMI aspect-ratio enums, `drm_mode_object.h`, and connector definitions. `struct drm_display_mode` is the common currency between connectors, CRTCs, helpers, and userspace mode IOCTL translation.
- Integration role: this is the canonical timing model for KMS. It keeps both logical timings and hardware-adjusted CRTC timings in one object, with helper APIs to derive and compare them.
- Risks/study notes: the dual-timing model (`clock` vs `crtc_clock`, logical vs adjusted timings) is easy to misuse. Comments also stress that userspace can request custom modes outside probed lists, so validation must not rely solely on exposed connector modes.

## `sources/bpf-next/include/drm/drm_modeset_helper.h`
- Purpose: small helper-declaration header for common modeset helper entry points.
- Important symbols: `drm_helper_move_panel_connectors_to_head()`, `drm_helper_mode_fill_fb_struct()`, `drm_crtc_init()`, and suspend/resume helpers `drm_mode_config_helper_suspend/resume`.
- Dependencies/integration: thin wrapper layer around KMS helpers; depends on DRM CRTC/framebuffer/format types.
- Integration role: convenience API for drivers using helper-based KMS initialization and PM suspend/resume flows.
- Risks/study notes: this header is minimal but important because `drm_helper_mode_fill_fb_struct()` is the documented way to populate framebuffer metadata consistently before `drm_framebuffer_init()`.

## `sources/bpf-next/include/drm/drm_modeset_helper_vtables.h`
- Purpose: the large helper-vtable contract for CRTC, encoder, connector, plane, and global atomic-helper callbacks.
- Important symbols: `struct drm_crtc_helper_funcs`, `drm_encoder_helper_funcs`, `drm_connector_helper_funcs`, `drm_plane_helper_funcs`, `drm_mode_config_helper_funcs`, plus the inline `*_helper_add()` setters.
- Dependencies/integration: pulls in `drm_crtc.h` and `drm_encoder.h`; almost every KMS helper path described in the comments routes through one of these vtables.
- Integration role: this is the functional spec for helper-based DRM drivers. It documents how legacy hooks, atomic hooks, and helper call ordering interact across the display pipeline.
- Risks/study notes: the comments encode many non-obvious semantic rules: legacy vs atomic meaning of `disable`, `mode_set` incompatibility with universal planes, `atomic_check` purity requirements, commit ordering around `atomic_begin/flush`, and lifetime split between `prepare_fb` and `begin_fb_access`. This header is essential reading before implementing any helper-backed KMS driver.

## `sources/bpf-next/include/drm/drm_modeset_lock.h`
- Purpose: DRM’s wound-wait modeset locking API for atomic KMS object locking and deadlock backoff.
- Important symbols: `struct drm_modeset_acquire_ctx`, `struct drm_modeset_lock`, `drm_modeset_acquire_init/fini`, `drm_modeset_lock/unlock`, `drm_modeset_backoff`, `drm_modeset_lock_all_ctx`, and the `DRM_MODESET_LOCK_ALL_BEGIN/END` macros.
- Dependencies/integration: built on `ww_mutex`; integrates directly with `drm_mode_config.connection_mutex` and per-object modeset locks.
- Integration role: provides the canonical locking protocol for multi-object atomic updates. The acquire context tracks held locks and the contended lock across retries.
- Risks/study notes: callers must honor `-EDEADLK` by backing off through `drm_modeset_backoff()`. The begin/end macros encode this retry loop and also special-case non-atomic drivers by taking `mode_config.mutex`. Misusing trylock mode is explicitly restricted to panic contexts.

## `sources/bpf-next/include/drm/drm_module.h`
- Purpose: module-registration helpers for DRM PCI and platform drivers.
- Important symbols: `drm_module_pci_driver`, `drm_module_pci_driver_if_modeset`, and `drm_module_platform_driver`, backed by inline register/unregister helpers that consult `drm_firmware_drivers_only()`.
- Dependencies/integration: depends on PCI/platform driver APIs and `drm_drv.h`.
- Integration role: reduces module boilerplate while honoring global DRM policy around firmware-only driver mode.
- Risks/study notes: `drm_module_pci_driver_if_modeset()` is explicitly deprecated and preserved for existing drivers only. The helper short-circuits registration with `-ENODEV` based on either global DRM state or the per-driver `modeset` parameter.

## `sources/bpf-next/include/drm/drm_of.h`
- Purpose: device-tree helpers for DRM pipelines, panel/bridge discovery, component matching, LVDS dual-link interpretation, lane counting, and optional DSI-bus lookup.
- Important symbols: `drm_of_find_possible_crtcs`, `drm_of_component_probe`, `drm_of_encoder_active_endpoint`, `drm_of_find_panel_or_bridge`, LVDS helpers, data-lane-count helpers, `drm_of_get_dsi_bus()`, and `drm_of_panel_bridge_remove()`.
- Dependencies/configuration: behavior is heavily compile-time gated by `CONFIG_OF`, `CONFIG_DRM_PANEL_BRIDGE`, and `CONFIG_DRM_MIPI_DSI`. When disabled, most helpers inline to `-EINVAL` or empty stubs.
- Integration role: this is the common glue between OF graph descriptions and DRM object wiring, especially for bridge/panel/component-based drivers.
- Risks/study notes: many helpers silently degrade to stubs depending on Kconfig, so call sites must handle `-EINVAL`/`ERR_PTR` cleanly. `drm_of_panel_bridge_remove()` performs remote-node lookup and bridge ref management inline, so error handling around absent graph links matters.
