## `sources/bpf-next/drivers/gpu/drm/drm_pagemap.c`
- Purpose: core DRM pagemap implementation for migrating anonymous `mm_struct` ranges between system RAM and device-private memory, plus eviction back to RAM and page-fault recovery for device pages.
- Important symbols: `struct drm_pagemap_zdd` stores per-zone-device page metadata and owns deferred `drm_pagemap_devmem` release; `drm_pagemap_migrate_to_devmem()` is the main RAM->device migration entry; `drm_pagemap_evict_to_ram()` and `__drm_pagemap_migrate_to_ram()` handle device->RAM paths; `drm_pagemap_pagemap_ops_get()` exposes `dev_pagemap_ops` callbacks (`folio_free`, `migrate_to_ram`, `folio_split`).
- Dependencies/configuration: tightly coupled to Linux HMM/migration APIs (`migrate_vma_*`, `migrate_device_*`, `MIGRATE_PFN_*`), DMA mapping, folios, `dev_pagemap`, DMA fences, and DRM driver callbacks in `drm_pagemap_ops` / `drm_pagemap_devmem_ops`.
- Integration role: this is the runtime bridge between DRM SVM-style users of device memory and generic kernel migration/page-fault infrastructure; drivers provide allocation/copy/map/unmap hooks while core code sequences migration, refcounting, page tagging, and fallback-to-RAM behavior.
- Risks: migration logic is order/folio-sensitive and handles compound pages manually; partial migration races turn into `-EBUSY`; same-pagemap fragmentation behavior is policy-driven via `mdetails`; error paths must unlock/put migrated folios precisely; `drm_pagemap_page_to_dpagemap()` is explicitly unsafe for non-pagemap pages.
- Study notes: pay attention to the `migrate_range_loc` batching heuristic, `timeslice_expiration` throttling of fault-driven bounce-back, and the deferred device/module put path via global workqueue in `drm_pagemap_release()`.

## `sources/bpf-next/drivers/gpu/drm/drm_pagemap_util.c`
- Purpose: support utilities around pagemap caching, shrinker-based reclamation of inactive pagemaps, and “owner” grouping for fast-interconnect peer devices.
- Important symbols: `struct drm_pagemap_cache` tracks one cached `drm_pagemap`; `drm_pagemap_get_from_cache()` revives active/inactive cached pagemaps; `drm_pagemap_shrinker_add()` / `drm_pagemap_shrinker_scan()` hand inactive pagemaps to VM shrinker reclaim; `drm_pagemap_acquire_owner()` / `drm_pagemap_release_owner()` manage shared interconnect-group ownership.
- Dependencies/configuration: uses DRM managed cleanup (`devm_add_action_or_reset`), Linux shrinker API, completions, `drm_dev_enter()/exit()` liveness checks, and list/spinlock/mutex coordination.
- Integration role: lets drivers reuse destroyed pagemaps instead of reallocating them, and lets pagemap peers that share a fast interconnect advertise a common owner token for higher-level policy decisions.
- Risks: cache revival has subtle races with shrinker reclaim, mitigated by `queued` completion plus `drm_pagemap_shrinker_cancel()`; `drm_pagemap_cache_set_pagemap()` assumes caller serialized lookup/create/set; owner grouping depends entirely on caller-supplied `has_interconnect()` symmetry and consistency.
- Study notes: cache semantics distinguish active `refcount > 0` from inactive `refcount == 0 but cached`; shrinker teardown assumes device-managed destruction drains inactive entries cleanly.

## `sources/bpf-next/drivers/gpu/drm/drm_panel.c`
- Purpose: generic DRM panel registry and lifecycle helpers, plus optional panel follower and backlight integration.
- Important symbols: `drm_panel_init()`, `drm_panel_add()/remove()`, power-sequencing helpers `drm_panel_prepare()/unprepare()/enable()/disable()`, lookup helpers `of_drm_find_panel()` and `find_panel_by_fwnode()`, follower API `drm_panel_add_follower()/remove_follower()`, and managed allocator `__devm_drm_panel_alloc()`.
- Dependencies/configuration: depends on backlight class support, device tree / fwnode lookup, DRM connector/panel abstractions, and per-panel callback table `drm_panel_funcs`. OF-specific helpers are gated by `CONFIG_OF`; backlight helper by `CONFIG_BACKLIGHT_CLASS_DEVICE`.
- Integration role: central registry for panel providers so display drivers and follower devices can find and coordinate with a panel object without direct driver coupling.
- Risks: registry lookup is global and lock-based; `of_drm_find_panel()` and fwnode lookup return raw panel pointers without taking a panel refcount; prepare/enable paths ignore follower callback failures except logging; repeated prepare/enable/disable/unprepare calls only warn.
- Study notes: follower callbacks run while `panel->follower_lock` is held and are ordered around panel callbacks; `drm_panel_of_backlight()` wires automatic backlight toggling into enable/disable without driver-specific code.

## `sources/bpf-next/drivers/gpu/drm/drm_panel_backlight_quirks.c`
- Purpose: table-driven DMI/EDID quirks for panel backlight behavior when firmware-reported limits are wrong.
- Important symbols: `struct drm_get_panel_backlight_quirk`, static `drm_panel_min_backlight_quirks[]`, matcher `drm_panel_min_backlight_quirk_matches()`, exported lookup `drm_get_panel_backlight_quirk()`.
- Dependencies/configuration: uses DMI matching, EDID identification (`drm_edid_ident`, `drm_edid_match()`), and returns `struct drm_panel_backlight_quirk` containing fields like `min_brightness` and `brightness_mask`. Behavior is effectively disabled when `CONFIG_DMI` is off.
- Integration role: gives panel/backlight consumers a centralized way to override platform-specific brightness floor or masking quirks for specific laptops/handhelds.
- Risks: pure static match table means coverage is only as good as DMI and EDID specificity; some entries rely only on DMI and can be fragile if vendor strings change or are reused.
- Study notes: several OLED-related entries use `brightness_mask = 3`, distinct from minimum-brightness fixes; matching short-circuits on first table hit.

## `sources/bpf-next/drivers/gpu/drm/drm_panel_orientation_quirks.c`
- Purpose: DMI-based orientation quirk database for systems whose internal panels are mounted rotated relative to what firmware exposes.
- Important symbols: `struct drm_dmi_panel_orientation_data`, many reusable resolution/orientation descriptors, large `orientation_data[]` DMI table, exported `drm_get_panel_orientation_quirk()`.
- Dependencies/configuration: depends only on DMI and `drm_connector.h` enums by design, explicitly avoiding broader DRM dependencies so other subsystems like `efifb` can reuse it. Alternate stub returns `UNKNOWN` when `CONFIG_DMI` is off.
- Integration role: shared platform quirk source for early framebuffer and DRM drivers that need a corrected panel orientation before full display stack bring-up.
- Risks: many matches rely on generic DMI strings and therefore require BIOS date plus resolution filtering to avoid false positives; duplicate model families with different resolutions depend on caller passing correct panel dimensions.
- Study notes: resolution is part of the quirk key, not just metadata; `dmi_first_match()` iterates through all matching entries and BIOS-date filtering is applied after DMI match.

## `sources/bpf-next/drivers/gpu/drm/drm_panic.c`
- Purpose: DRM panic handler that renders a panic screen directly into a scanout buffer, optionally showing user text, kernel log text, or a QR code.
- Important symbols: scanout drawing primitives `drm_panic_blit()` / `drm_panic_fill()`, screen composers `draw_panic_screen_user()`, `draw_panic_screen_kmsg()`, QR path `draw_panic_screen_qr_code()`, registration `drm_panic_register()/unregister()`, and panic callback `drm_panic()`.
- Dependencies/configuration: relies on `get_scanout_buffer` and optional `panic_flush` plane helper callbacks, framebuffer format conversion helpers, `kmsg_dump`, `kmap_local_page_try_from_panic()`, optional logo support, optional QR support via `CONFIG_DRM_PANIC_SCREEN_QR_CODE`, and debugfs test hooks under `CONFIG_DRM_PANIC_DEBUG`.
- Integration role: attaches one `kmsg_dumper` per eligible plane and uses whichever plane can expose a writable scanout buffer during panic; supports direct mapped buffers, page arrays, or driver-provided pixel callback.
- Risks: panic-context restrictions dominate design: no sleeping, no allocation in callback, best-effort locking only via `drm_panic_trylock`; only certain single-plane pixel formats are supported; 24-bit page-backed paths have special cross-page writes that are easy to get wrong.
- Study notes: module parameter `panic_screen` selects `user`, `kmsg`, or `qr_code`; QR buffers are preallocated at init; `panic_msg`’s last line is dynamically replaced with panic description then cleared.

## `sources/bpf-next/drivers/gpu/drm/drm_panic_qr.rs`
- Purpose: allocation-free Rust QR encoder used by DRM panic to encode compressed panic data or raw kmsg into a QR image.
- Important symbols: `Version` and `VPARAM` hold QR low-ECC layout data; `Segment` supports binary and numeric encoding; `EncodedMsg` performs segment packing and Reed-Solomon ECC; `QrImage` draws finder/alignment/timing/data/mask patterns; exported C ABI functions are `drm_panic_qr_generate()` and `drm_panic_qr_max_data_size()`.
- Dependencies/configuration: Rust-for-Linux kernel crate only; no heap allocation inside exported functions; ABI is C-facing via `#[export]`, taking caller-owned buffers and optional C string URL.
- Integration role: backing implementation for the QR-code panic screen path in `drm_panic.c`; supports a compact URL+numeric-data mode to avoid base64 overhead and fit more compressed log data in a version-limited QR code.
- Risks: intentionally simplified QR generation uses only low error correction and a fixed checkerboard mask, so robustness is lower than a full encoder; capacity calculations must stay aligned with QR spec tables; exported unsafe functions trust caller buffer sizes and pointer validity.
- Study notes: numeric segment encoding packs every 7 bytes into 17 decimal digits following a FIDO-style density trick; ARM32 avoids `u64 / 10` helper calls with manual reciprocal math in `div10()`.

## `sources/bpf-next/drivers/gpu/drm/drm_pci.c`
- Purpose: minimal PCI-specific helpers for DRM bus ID exposure.
- Important symbols: `drm_get_pci_domain()` preserves legacy userspace behavior by hiding PCI domain on most architectures for interface versions `< 1.4`; `drm_pci_set_busid()` formats `master->unique` as `pci:dddd:bb:dd.f`.
- Dependencies/configuration: depends on PCI core and DRM master/auth structures. Behavior varies by architecture due to the `__alpha__` special case.
- Integration role: fills the legacy DRM master bus ID string used by userspace compatibility paths.
- Risks: legacy interface-version handling is intentionally “busticated”; drivers/userspace relying on old interface versions see domain `0` even on multi-domain systems.
- Study notes: this file is narrow and purely compatibility-oriented; no broader PCI probe/remove logic lives here.

## `sources/bpf-next/drivers/gpu/drm/drm_plane.c`
- Purpose: core DRM plane object lifecycle, legacy/atomic plane IOCTL plumbing, format/modifier advertisement, and standardized plane properties.
- Important symbols: initialization path `__drm_universal_plane_init()` plus `drm_universal_plane_init()` / managed allocators; IOCTL handlers `drm_mode_getplane_res()`, `drm_mode_getplane()`, `drm_mode_setplane()`, cursor helpers, and `drm_mode_page_flip_ioctl()`; property helpers for damage clips, scaling filter, size hints, hotspot, and color pipeline.
- Dependencies/configuration: depends on mode-setting core, property blobs, framebuffer lookup/refcounting, leases, atomic vs legacy modeset paths, and driver callbacks in `drm_plane_funcs`. Modifier blobs rely on `drm_format_modifier_blob`.
- Integration role: this is the central plane API surface consumed by drivers and exposed to userspace; it mediates plane registration, property exposure, cursor emulation on cursor planes, and legacy page flips through primary planes.
- Risks: many code paths must support both legacy non-atomic and atomic drivers; page-flip path mixes event reservation, vblank targeting, and old/new fb refcount transitions; `plane_list` is treated as static, so runtime removal assumptions are limited.
- Study notes: format support is split between declared arrays and optional driver `format_mod_supported()` callbacks; legacy cursor IOCTL transparently routes to universal cursor planes when present and can propagate hotspot state into plane state.

## `sources/bpf-next/drivers/gpu/drm/drm_plane_helper.c`
- Purpose: helper layer for non-atomic primary plane support built on top of older CRTC configuration hooks.
- Important symbols: `drm_plane_helper_check_update()` wraps atomic plane-state validation logic for legacy callers; `drm_plane_helper_update_primary()` translates a primary-plane update into a `set_config()` call on the CRTC; `drm_plane_helper_disable_primary()` rejects disabling; `drm_plane_helper_destroy()` provides a default free path.
- Dependencies/configuration: depends on atomic helper validation despite serving non-atomic drivers, CRTC connector enumeration under `connection_mutex`, and legacy `set_config` CRTC hooks.
- Integration role: transitional glue for older drivers that model the primary plane implicitly through CRTC state instead of true standalone plane handling.
- Risks: explicitly not suitable for atomic drivers; connector discovery assumes `connection_mutex` is already held; inability to disable primary plane is a legacy limitation surfaced as `-EINVAL`.
- Study notes: visible-region clipping/scaling validation is delegated to atomic helpers even in legacy mode, which makes this a compatibility shim rather than separate policy logic.
