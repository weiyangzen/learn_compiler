## `sources/bpf-next/drivers/gpu/drm/drm_mipi_dsi.c`
Purpose: DRM core implementation of the MIPI-DSI bus, DSI device/host registration, driver binding, packet construction, and a large helper surface for generic/DCS command traffic.

Important symbols/configuration:
- `mipi_dsi_bus_type` defines the bus name, `.match`, `.uevent`, and generic PM ops; initialized via `postcore_initcall(mipi_dsi_bus_init)`.
- Device lifecycle: `mipi_dsi_device_alloc()`, `mipi_dsi_device_add()`, `mipi_dsi_device_register_full()`, `mipi_dsi_device_unregister()`, plus managed wrappers.
- Host lifecycle: global `host_list` protected by `host_lock`; `mipi_dsi_host_register()` auto-creates child DSI devices from OF children with `reg`; `mipi_dsi_host_unregister()` detaches/unregisters all children.
- Transport core: `mipi_dsi_attach()/detach()`, `mipi_dsi_device_transfer()`, `mipi_dsi_create_packet()`, packet classifiers `mipi_dsi_packet_format_is_short/long()`.
- Command helpers: generic read/write, DCS read/write, DSC/PPS helpers, brightness/power/display control helpers, and many `_multi()` accumulative-error wrappers.

Dependencies:
- Linux device model, OF/device tree, PM runtime, and kernel driver core.
- DRM headers for DSI ABI and DSC (`drm_mipi_dsi.h`, `drm_dsc.h`).
- `video/mipi_display.h` for command/data type constants.
- OF-dependent enumeration is compiled behind `CONFIG_OF`; DSI-bus lookup helpers interoperate with DT graphs elsewhere.

Integration role:
- Core glue between DSI host controller drivers and DSI peripheral/panel drivers.
- Exposes exported symbols for module drivers to create/register devices, attach, and send MIPI commands without reimplementing protocol framing.
- Bridges DT-described DSI topology into runtime devices and Linux driver binding.

Risks:
- `mipi_dsi_device_register_full()` rejects channels `> 3`; callers must validate virtual channel assumptions.
- `mipi_dsi_device_add()` failure path does `kfree(dsi)` after `device_initialize()`, while normal release goes through `mipi_dsi_dev_release()`; this path is subtle and worth checking against device-core ownership expectations.
- `_multi()` helpers mutate `ctx->dsi` in dual-channel wrappers; callers must treat `ctx` as single-threaded state.
- `mipi_dsi_detach()` clears `attached` before calling host `detach`; failed host detach leaves software state detached.
- Many legacy helpers are explicitly deprecated in favor of `_multi()` variants; new code should avoid older entry points.

Study notes:
- The file is split into three layers: bus/device management, low-level packet/transfer logic, and high-level protocol helpers.
- `mipi_dsi_create_packet()` is the main ABI-relevant framing function: header byte 0 packs channel/type, long packets encode `tx_len` in bytes 1-2, short packets inline up to two params.
- `drm_mipi_dsi_get_input_bus_fmt()` is a small but important bridge/helper for host pixel-format negotiation.

## `sources/bpf-next/drivers/gpu/drm/drm_mm.c`
Purpose: Simple DRM-core range allocator for GPU/display memory regions, with support for placement constraints, interval overlap queries, and eviction scanning.

Important symbols/configuration:
- Core structures are `drm_mm` and `drm_mm_node`; allocations are externally owned.
- Internal indexing:
- Interval tree over allocated nodes via `INTERVAL_TREE_DEFINE(...)`.
- Hole tracking by size (`holes_size`) and address (`holes_addr`) RB trees plus `hole_stack`.
- Allocation APIs: `drm_mm_reserve_node()`, `drm_mm_insert_node_in_range()`, `drm_mm_remove_node()`.
- Scan/eviction APIs: `drm_mm_scan_init_with_range()`, `drm_mm_scan_add_block()`, `drm_mm_scan_remove_block()`, `drm_mm_scan_color_evict()`.
- Init/debug: `drm_mm_init()`, `drm_mm_takedown()`, `drm_mm_print()`.
- `CONFIG_DRM_DEBUG_MM` adds per-node stack capture and leak reporting.

Dependencies:
- Linux RB trees, interval tree helpers, lists, seq/debug printing, slab allocation, and optional stack depot.
- DRM core printing/debug macros and `drm_mm.h` macros/helpers.
- Optional `mm->color_adjust` callback supplied by drivers for custom placement gaps/guard pages.

Integration role:
- Shared allocator substrate for DRM drivers needing contiguous GPU/VRAM/GTT ranges with alignment, range, and color constraints.
- Interval tree export (`__drm_mm_interval_first`) supports overlap searches beyond simple allocation.

Risks:
- Explicitly not thread-safe; callers must serialize all mutations and scan sessions.
- `drm_mm_scan_*` requires strict LIFO removal order matching add order; violating it corrupts allocator state.
- Arithmetic around `start + size`, alignment, and range cropping is carefully guarded, but callers using invalid sizes/ranges still get `-ENOSPC` rather than richer diagnostics.
- `DRM_MM_INSERT_EVICT` and hole-stack behavior bias recently freed holes; fragmentation behavior is policy-sensitive.
- `drm_mm_takedown()` only warns on leaks; allocator misuse can persist until teardown.

Study notes:
- Hole state lives on the node preceding the hole, including `head_node`; that “sentinel hole” trick avoids many special cases.
- Best/low/high/evict placement policies are implemented by selecting different hole-tree traversals, not separate allocators.
- `color_adjust` is central to understanding nontrivial placements and scan-side “extra eviction” via `drm_mm_scan_color_evict()`.

## `sources/bpf-next/drivers/gpu/drm/drm_mode_config.c`
Purpose: Initializes and validates DRM mode-setting core state, creates standard KMS properties, and handles global registration/reset/cleanup of modeset objects.

Important symbols/configuration:
- Registration sequencing: `drm_modeset_register_all()` and `drm_modeset_unregister_all()` cover planes, CRTCs, encoders, connectors.
- Userspace resource query: `drm_mode_getresources()` returns framebuffer/CRTC/encoder/connector IDs and size limits, filtered by leases and writeback visibility.
- Reset path: `drm_mode_config_reset()` invokes reset hooks on colorops, planes, CRTCs, encoders, connectors.
- Property bootstrap: `drm_mode_create_standard_properties()` creates core plane/CRTC properties such as `SRC_*`, `CRTC_*`, `FB_ID`, fences, `MODE_ID`, LUT/CTM blobs, modifier blobs, and size hints.
- Managed init/cleanup: `drmm_mode_config_init()` and `drm_mode_config_cleanup()`.

Dependencies:
- Core DRM object types and registration helpers.
- DRM managed resource API (`drmm_add_action_or_reset`).
- Locking and reservation objects for lockdep warmup (`drm_modeset_*`, `dma_resv`).
- Connector iteration helpers and property constructors.

Integration role:
- Establishes the global `dev->mode_config` state every KMS driver relies on.
- Defines the common property ABI surface exposed to userspace atomic/legacy clients.
- Cleanup tears down lists and object registries in the reverse ownership direction.

Risks:
- Property creation is incremental; failure mid-sequence relies on later `drm_mode_config_cleanup()` to recover.
- `drm_mode_getresources()` notes a FIXME: connectors may be visible before full initialization if driver ordering is wrong.
- Cleanup warns on leaked connectors/framebuffers rather than silently swallowing them, so driver teardown bugs surface here.
- Validation only warns (`WARN`) on inconsistent plane/encoder topology; it does not hard-fail driver init.

Study notes:
- This file is more “global KMS object registry and property ABI” than “modesetting logic.”
- `drmm_mode_config_init()` is the preferred initialization path; it self-registers cleanup.
- Validation logic is especially useful for understanding invariants around `possible_crtcs`, `possible_clones`, primary planes, and cursor-plane exclusivity.

## `sources/bpf-next/drivers/gpu/drm/drm_mode_object.c`
Purpose: Manages generic DRM mode object IDs, optional object refcounting, property attachment/value access, and object property get/set ioctls.

Important symbols/configuration:
- ID/object registration: `__drm_mode_object_add()`, `drm_mode_object_add()`, `drm_mode_object_register()`, `drm_mode_object_unregister()`.
- Lookup/refcounting: `__drm_mode_object_find()`, `drm_mode_object_find()`, `drm_mode_object_get()`, `drm_mode_object_put()`.
- Lease enforcement: `drm_mode_object_lease_required()` limits access to CRTC/connector/plane objects unless leased.
- Property wiring: `drm_object_attach_property()`, `drm_object_property_set_value()`, `drm_object_property_get_value()`, `drm_object_property_get_default_value()`, `drm_object_immutable_property_get_value()`.
- Userspace interfaces: `drm_mode_obj_get_properties_ioctl()` and `drm_mode_obj_set_property_ioctl()`.

Dependencies:
- `idr` protected by `dev->mode_config.idr_mutex`.
- DRM atomic property path (`drm_atomic_get_property`, `drm_atomic_set_property`, `drm_atomic_commit`) for atomic drivers.
- Legacy connector/CRTC/plane property setters for non-atomic drivers.
- DRM lease subsystem and modeset locking macros.

Integration role:
- Shared object/ID layer used by many KMS object types.
- Connects object-local property arrays to either legacy mutable software state or atomic state retrieval/commit paths.
- Central gate for userspace property enumeration and property updates.

Risks:
- Static vs refcounted objects are mixed in one API; `free_cb` presence changes lifetime semantics materially.
- Several warnings assume drivers do not expose/modify properties after registration; ordering bugs can leak userspace-visible inconsistent state.
- Property arrays are fixed-size (`DRM_OBJECT_MAX_PROPERTY`); overflow only warns and drops attachment.
- `set_property_atomic()` retries on `-EDEADLK`, but error paths rely on correct atomic-state cleanup discipline.

Study notes:
- The key split is between immutable/default values stored in `obj->properties->values[]` and mutable atomic values retrieved through atomic hooks.
- Lease checking happens at object lookup time, before property enumeration/set.
- `drm_mode_object_get_properties()` filters atomic-only and plane-color-pipeline properties based on file capabilities.

## `sources/bpf-next/drivers/gpu/drm/drm_modes.c`
Purpose: Implements DRM display mode creation, transformation, comparison, validation, sorting, command-line parsing, DT/videomode conversion, and analog/CVT/GTF modeline generation.

Important symbols/configuration:
- Mode allocation/lifecycle: `drm_mode_create()`, `drm_mode_destroy()`, `drm_mode_duplicate()`.
- Generators: `drm_analog_tv_mode()`, `drm_cvt_mode()`, `drm_gtf_mode_complex()`, `drm_gtf_mode()`.
- Conversion helpers: `drm_display_mode_from_videomode()`, `drm_display_mode_to_videomode()`, `drm_mode_convert_to_umode()`, `drm_mode_convert_umode()`.
- Naming/timing: `drm_mode_set_name()`, `drm_mode_vrefresh()`, `drm_mode_set_crtcinfo()`, `drm_mode_get_hv_timing()`.
- Matching/validation: `drm_mode_match()`, `drm_mode_equal*()`, `drm_mode_validate_driver()`, `drm_mode_validate_size()`, `drm_mode_validate_ycbcr420()`, `drm_mode_prune_invalid()`.
- Connector list management and ordering: `drm_connector_list_update()`, `drm_mode_sort()`.
- Command-line parsing: `drm_mode_parse_command_line_for_connector()` and its helpers; named TV modes are hardcoded in `drm_named_modes`.

Dependencies:
- DRM mode/core/device/EDID APIs.
- Optional videomode/OF helpers behind `CONFIG_VIDEOMODE_HELPERS` and `CONFIG_OF`.
- Linux list sorting, fb timing macros, overflow helpers, and DT display timing conversion.

Integration role:
- Core ABI translation layer between kernel mode objects, userspace `drm_mode_modeinfo`, DT timing descriptions, and generated fallback modes.
- Common policy engine for accepting/rejecting, deduplicating, and prioritizing connector mode lists.

Risks:
- Integer arithmetic and rounding dominate CVT/GTF/analog generation; small mistakes here change exposed timings.
- `drm_mode_parse_command_line_for_connector()` is permissive but syntax-sensitive; mixed extras/options/named modes have many edge cases.
- `drm_mode_convert_umode()` accepts some legacy garbage in `type` by masking, but still strictly validates aspect-ratio bits and mode sanity.
- Analog TV mode generation intentionally relaxes checks for some BT.601-like cases at 13.5 MHz.

Study notes:
- The file has two personalities: timing math/generation and mode-list/userspace plumbing.
- `drm_mode_set_crtcinfo()` is the key place where interlace/doublescan/vscan/stereo transform logical timings into CRTC timings.
- `drm_connector_list_update()` preserves existing modes when equal, merges type bits, and replaces stale modes; useful for understanding reprobe behavior.

## `sources/bpf-next/drivers/gpu/drm/drm_modeset_helper.c`
Purpose: Small collection of modeset helper utilities that do not fit elsewhere: connector list ordering, framebuffer metadata initialization, legacy CRTC bootstrap, and suspend/resume helpers.

Important symbols/configuration:
- `drm_helper_move_panel_connectors_to_head()` reorders LVDS/eDP/DSI connectors to the front of the connector list.
- `drm_helper_mode_fill_fb_struct()` copies userspace framebuffer metadata into `drm_framebuffer`.
- `drm_crtc_init()` is a legacy helper that allocates a default primary plane using `safe_modeset_formats` and wires it into a CRTC.
- `drm_mode_config_helper_suspend()` / `drm_mode_config_helper_resume()` coordinate polling, client suspend/resume, and atomic suspend state.

Dependencies:
- Atomic helper suspend/resume, client device helpers, probe/poll helpers, framebuffer core, plane helper code.
- Static `primary_plane_funcs` uses `DRM_PLANE_NON_ATOMIC_FUNCS`.
- `safe_modeset_formats` is intentionally minimal: `XRGB8888` and `ARGB8888`.

Integration role:
- Provides compatibility scaffolding for older non-atomic drivers and generic PM/resume behavior for KMS devices.
- Connector ordering helper influences userspace’s “first connected connector” heuristics without changing connector semantics.

Risks:
- `drm_crtc_init()` encodes strong assumptions about primary plane behavior and is explicitly for backward compatibility; atomic/new drivers should not rely on it.
- Suspend helper stores atomic suspend state in `dev->mode_config.suspend_state`; resume requires that pointer to be valid and unique.
- Connector reordering operates under `connector_list_lock`; callers should understand it changes list order only, not registration IDs.

Study notes:
- This is a thin helper file, not a central modeset implementation.
- The suspend/resume helpers are mostly orchestration wrappers around other subsystems, with careful poll disable/enable symmetry.
- `drm_helper_mode_fill_fb_struct()` is a useful reference for what the core expects in framebuffer metadata.

## `sources/bpf-next/drivers/gpu/drm/drm_modeset_lock.c`
Purpose: DRM KMS locking infrastructure built on `ww_mutex`, providing acquire contexts, deadlock backoff, all-lock helpers, and debugging support for modeset object locking.

Important symbols/configuration:
- Global ww class: `crtc_ww_class`.
- Debug stack capture under `CONFIG_DRM_DEBUG_MODESET_LOCK` with stack depot.
- Acquire-context lifecycle: `drm_modeset_acquire_init()`, `drm_modeset_acquire_fini()`, `drm_modeset_drop_locks()`, `drm_modeset_backoff()`.
- Lock lifecycle: `drm_modeset_lock_init()`, `drm_modeset_lock()`, `drm_modeset_lock_single_interruptible()`, `drm_modeset_unlock()`.
- Broad helpers: deprecated `drm_modeset_lock_all()/unlock_all()` and preferred `drm_modeset_lock_all_ctx()`.
- Debug assertion: `drm_warn_on_modeset_not_all_locked()`.

Dependencies:
- Linux ww_mutex and stack depot.
- DRM device/CRTC/plane/private object iteration.
- Atomic and KMS debug infrastructure.

Integration role:
- Foundation for safe multi-object KMS locking, especially atomic userspace paths where lock order is not fixed.
- Used pervasively by ioctl/property/state code that must take multiple modeset locks without deadlock.

Risks:
- Callers must honor the ww-mutex protocol: on `-EDEADLK`, stop taking new locks, call `drm_modeset_backoff()`, and retry.
- Deprecated global-context helpers stash state in `dev->mode_config.acquire_ctx`; nesting or misuse is brittle.
- `drm_modeset_drop_locks()` warns if a contended lock exists but backoff was skipped, which indicates broken protocol.
- `trylock_only` mode assumes caller already holds/acquires the ww acquire context correctly.

Study notes:
- The file’s central abstraction is that a `drm_modeset_acquire_ctx` owns the list of locks currently held, enabling uniform unwind.
- `drm_modeset_lock_all_ctx()` takes connection mutex, then all CRTCs, planes, and private objects; it intentionally does not take `mode_config.mutex`.
- The documentation block at top is worth studying; it describes the expected retry loop precisely.

## `sources/bpf-next/drivers/gpu/drm/drm_of.c`
Purpose: DRM helper layer for parsing Device Tree graph/topology data, component matching, panel/bridge discovery, LVDS metadata, lane-count extraction, and DSI host lookup.

Important symbols/configuration:
- CRTC/encoder graph helpers: `drm_of_crtc_port_mask()`, `drm_of_find_possible_crtcs()`.
- Component framework integration: `drm_of_component_match_add()`, `drm_of_component_probe()`.
- Encoder endpoint helper: `drm_of_encoder_active_endpoint()`.
- Panel/bridge discovery: deprecated `drm_of_find_panel_or_bridge()`.
- LVDS helpers: dual-link pixel-order functions and `drm_of_lvds_get_data_mapping()`.
- Lane-count helpers: `drm_of_get_data_lanes_count()` and `_ep()` variant.
- Under `CONFIG_DRM_MIPI_DSI`, `drm_of_get_dsi_bus()` resolves a DSI host from DT graph port 0.

Dependencies:
- Linux OF graph and component framework.
- DRM bridge, encoder, panel, CRTC, DSI APIs.
- Media bus format constants for LVDS data mapping.

Integration role:
- Connects DT graph descriptions to DRM runtime topology: CRTC masks, component bind ordering, sink/source metadata, and downstream device discovery.
- Lets drivers stay declarative and reuse common DT conventions instead of re-parsing graph properties.

Risks:
- Many helpers return `-EPROBE_DEFER`/`-ENODEV`/`-EPIPE` depending on graph state; callers need careful probe sequencing.
- `drm_of_component_probe()` assumes `ports` phandles exist and binds port components before remote encoders; missing or unavailable nodes fail early.
- LVDS dual-link helpers enforce consistent pixel-type metadata across all remote endpoints; mixed or incomplete sink descriptions fail with `-EINVAL`/`-EPIPE`.
- `drm_of_get_dsi_bus()` assumes the device’s `port@0` is the DSI input; that convention is explicit here.

Study notes:
- This file is mostly graph traversal and DT property decoding, not modeset behavior.
- The LVDS helpers are the most policy-heavy part: they translate DT string/boolean properties into concrete media-bus and dual-link ordering decisions.
- `drm_of_find_panel_or_bridge()` is marked deprecated; new code should prefer newer bridge-oriented APIs.
