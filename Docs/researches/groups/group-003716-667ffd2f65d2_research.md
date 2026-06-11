## `sources/bpf-next/include/drm/drm_atomic.h`
- Purpose: core KMS atomic state model. It defines the per-commit synchronization object (`struct drm_crtc_commit`), the global transaction container (`struct drm_atomic_state`), per-object old/new state arrays, private-object atomic plumbing, bridge-private state, and high-traffic access/iteration helpers.
- Important symbols: `drm_crtc_commit` tracks `flip_done`, `hw_done`, and `cleanup_done` completions plus refcounted lifetime; `drm_atomic_state` carries feature flags (`allow_modeset`, `async_update`, `duplicated`, `checked`, `plane_color_pipeline`), object arrays (`planes`, `crtcs`, `connectors`, `private_objs`, `colorops`), `fake_commit`, and `commit_work`; `drm_private_obj` / `drm_private_state_funcs` define an extensible private-object vtable.
- Dependencies: pulls in `drm_crtc.h` and `drm_util.h`, and assumes the larger DRM object model (`drm_plane`, `drm_connector`, `drm_colorop`, `drm_bridge`, modeset locks, `kref`, `completion`, workqueues, list helpers).
- Integration role: this is the main contract between DRM core, atomic helpers, and drivers. Inline getters/indexed accessors and `for_each_*_in_state` macros make the structure the canonical way to traverse commit deltas during check/commit/cleanup.
- Risks: heavy lifetime/ordering sensitivity. Callers must respect refcounting (`drm_crtc_commit_get/put`, `drm_atomic_state_get/put`), array bounds for connectors/private objects, and lock requirements around “current state” access. `__drm_atomic_get_current_plane_state()` is explicitly unsafe unless external locking guarantees correctness. Shared private objects across concurrent nonblocking commits can use-after-free unless drivers serialize via stored `drm_crtc_commit` dependencies.
- Study notes: the file documents old/new-state semantics well; read the comments around `state_to_destroy`, `allow_modeset`, and private-object lifetime carefully. The type name `__drm_connnectors_state` contains a spelling oddity that matters when grepping.

## `sources/bpf-next/include/drm/drm_atomic_helper.h`
- Purpose: public helper API for implementing atomic checks, atomic commits, legacy emulation on top of atomic, plane preparation/cleanup, and bridge/CRTC sequencing.
- Important symbols: `DRM_PLANE_NO_SCALING`; end-to-end helpers such as `drm_atomic_helper_check()`, `drm_atomic_helper_commit()`, `drm_atomic_helper_swap_state()`, `drm_atomic_helper_setup_commit()`, `drm_atomic_helper_commit_hw_done()`, and `drm_atomic_helper_commit_cleanup_done()`; iteration macros over planes attached to a CRTC state; state transition predicates `drm_atomic_plane_enabling()` / `drm_atomic_plane_disabling()`.
- Dependencies: includes `drm_modeset_helper_vtables.h`, `drm_modeset_helper.h`, `drm_atomic_state_helper.h`, and transitively depends on the atomic core types from `drm_atomic.h` and object definitions from `drm_crtc.h`.
- Integration role: sits between DRM core and drivers. Drivers wire these helpers into mode_config/plane/connector/CRTC callbacks instead of hand-rolling commit sequencing, legacy IOCTL translation, suspend/resume state duplication, and bridge/encoder ordering.
- Risks: helpers assume drivers obey atomic semantics and callback contracts. Deprecated non-atomic bridge hooks are still present; mixing them with atomic hooks incorrectly can create double-programming or ordering bugs. `drm_atomic_helper_wait_for_fences()` / vblank / flip helpers imply asynchronous sequencing that drivers must honor with correct completion signaling.
- Study notes: the helper surface maps closely to the atomic commit pipeline: check, prepare, swap, modeset disable, plane commit, enable, fence/vblank completion, cleanup. The CRTC-plane iteration macros explicitly use `__drm_atomic_get_current_plane_state()`, so lock safety concerns from `drm_atomic.h` carry through here.

## `sources/bpf-next/include/drm/drm_atomic_state_helper.h`
- Purpose: helper prototypes for reset/duplicate/destroy operations on atomic sub-states: CRTCs, planes, connectors, private objects, and bridges.
- Important symbols: paired low-level and convenience helpers such as `__drm_atomic_helper_crtc_state_reset()` vs `drm_atomic_helper_crtc_reset()`, equivalent plane/connector helpers, TV-specific connector reset/check helpers, private-object state helpers, and bridge atomic-state helpers (`drm_atomic_helper_bridge_duplicate_state`, `drm_atomic_helper_bridge_reset`, `drm_atomic_helper_bridge_destroy_state`).
- Dependencies: only includes `linux/types.h` and forward-declares the DRM types, keeping this header lightweight for broad inclusion.
- Integration role: driver implementations of `reset`, `atomic_duplicate_state`, and `atomic_destroy_state` callbacks typically delegate to these helpers, especially when the driver subclasses a standard state structure but wants core-consistent base-field handling.
- Risks: these are lifecycle primitives; incorrect pairing between duplicate/destroy/reset hooks leaks references or corrupts base state. Bridge helpers are specifically for atomic-capable bridges, so using them on non-atomic bridges would violate the model implied by `drm_bridge_funcs.atomic_*`.
- Study notes: this header is intentionally declaration-only. Its value is in showing the standard lifecycle split: allocate/reset current state at init, duplicate for transactions, destroy uncommitted or old state after swap.

## `sources/bpf-next/include/drm/drm_atomic_uapi.h`
- Purpose: narrow API layer for updating atomic state in response to userspace/KMS property changes.
- Important symbols: `drm_atomic_set_mode_for_crtc()`, `drm_atomic_set_mode_prop_for_crtc()`, `drm_atomic_set_crtc_for_plane()`, `drm_atomic_set_fb_for_plane()`, `drm_atomic_set_colorop_for_plane()`, and `drm_atomic_set_crtc_for_connector()`.
- Dependencies: forward-declared KMS types only; intended to be included widely without pulling the full atomic core definitions.
- Integration role: these helpers are the sanctioned mutators for core relationships inside atomic states. They encapsulate side effects such as connector/plane/CRTC linkage updates instead of having callers write structure fields directly.
- Risks: comment wording elsewhere in DRM makes clear that direct field assignment is often invalid. Misusing raw state fields instead of these helpers can desynchronize cross-object bookkeeping.
- Study notes: this header is small but important: it marks which state mutations are “publicly legal” during atomic assembly.

## `sources/bpf-next/include/drm/drm_audio_component.h`
- Purpose: defines the component-style handshake between DRM display drivers and HDA/audio drivers for HDMI/DP audio control.
- Important symbols: `drm_audio_component_ops` exposes DRM-side services (`get_power`, `put_power`, `codec_wake_override`, `get_cdclk_freq`, `sync_audio_rate`, `get_eld`); `drm_audio_component_audio_ops` exposes HDA-side callbacks (`pin_eld_notify`, `pin2port`, optional `master_bind`/`master_unbind`); `drm_audio_component` stores both vtables and a `master_bind_complete` completion.
- Dependencies: `linux/completion.h`, `linux/types.h`, plus `struct device`/module ownership.
- Integration role: serves as a direct cross-subsystem ABI inside the kernel so audio drivers can query display pipeline power/state and DRM can notify ELD/pin changes without routing through userspace.
- Risks: function-pointer contracts are strict and timing-sensitive. Power-well cookies from `get_power` must round-trip back to `put_power`. Port/pipe numbering must match between subsystems. Partial ELD copies are explicitly allowed, so callers must handle truncation.
- Study notes: this is a bidirectional interface, not just a callback table. The naming split (`ops` vs `audio_ops`) is important when tracing which side owns which behavior.

## `sources/bpf-next/include/drm/drm_auth.h`
- Purpose: internal DRM authentication/mastering definitions, including legacy magic-token auth and DRM leasing relationships.
- Important symbols: `struct drm_master` with `refcount`, `unique` busid string, `magic_map`, `driver_priv`, leasing fields (`lessor`, `lessee_id`, `lessees`, `leases`, `lessee_idr`), plus helpers `drm_master_get()`, `drm_file_get_master()`, `drm_master_put()`, `drm_is_current_master()`, `drm_master_create()`.
- Dependencies: `linux/idr.h`, `linux/kref.h`, `linux/wait.h`, `struct drm_file`, and `struct drm_device`.
- Integration role: central authority object for primary-node access control and KMS resource leasing. Other DRM subsystems consult the current master to decide whether a file may manipulate leased objects.
- Risks: lifetime and lock domains matter. Comments tie fields to either `master_mutex` or `mode_config.idr_mutex`; violating those rules can corrupt auth token tables or lease topology. Lessor/lessee references also imply nontrivial destruction ordering.
- Study notes: the header reveals that “master” now covers both old auth tokens and modern display leasing. For study, separate those concerns mentally: `magic_map` is legacy auth, `leases`/`lessees` are lease management.

## `sources/bpf-next/include/drm/drm_blend.h`
- Purpose: defines common plane blending/rotation/zpos/color property helpers.
- Important symbols: blend-mode constants (`DRM_MODE_BLEND_PREMULTI`, `COVERAGE`, `PIXEL_NONE`), `DRM_BLEND_ALPHA_OPAQUE`, rotation helper `drm_rotation_90_or_270()`, property creation helpers for alpha/rotation/zpos/blend mode/background color, and `drm_atomic_normalize_zpos()`.
- Dependencies: `linux/list.h`, `linux/ctype.h`, `drm_mode.h`, and forward-declared atomic/KMS objects.
- Integration role: lets drivers expose consistent standard plane properties to userspace while reusing DRM core validation/normalization behavior, especially for z-position ordering.
- Risks: supported rotation masks and zpos ranges are driver-defined; exposing incorrect limits produces user-visible ABI problems. `drm_atomic_normalize_zpos()` implies that per-plane zpos values may need canonicalization before hardware programming.
- Study notes: this header is mostly property plumbing. The inline rotation check is a small but common utility for layout calculations and stride handling.

## `sources/bpf-next/include/drm/drm_bridge.h`
- Purpose: comprehensive DRM bridge framework API. It describes bridge callbacks, atomic/non-atomic sequencing, bridge chain traversal, bus-format negotiation, HDMI/DP audio/CEC/infoframe integration, and bridge object lifetime.
- Important symbols: `struct drm_bridge_funcs` is the key vtable, spanning attach/detach, legacy mode hooks, atomic hooks, state duplication/reset, output/input bus-format negotiation, mode validation/check, detect/get_modes/EDID/HPD, HDMI infoframe and audio ops, DP audio ops, CEC ops, and debugfs; `struct drm_bridge` embeds `drm_private_obj base`, bridge-chain links, refcount, ops bitmask, HDMI/audio metadata, HPD callback state, and `next_bridge`; chain helpers and scoped iteration macros manage traversal with references.
- Dependencies: includes `drm_atomic.h`, `drm_encoder.h`, `drm_mode_object.h`, `drm_modes.h`, plus Linux list/mutex/cleanup helpers. It depends heavily on connector, bridge-state, EDID, HDMI codec, I2C, OF, and panel types via forward declarations.
- Integration role: bridges model display pipeline elements between encoder and connector/panel. Atomic bridges participate as private atomic objects via the `drm_private_obj` base and `drm_bridge_state`, and bridge-chain helpers let the core validate and program entire downstream chains consistently.
- Risks: this API mixes deprecated legacy hooks with atomic replacements; drivers must not implement conflicting semantics. Many ops are conditionally mandatory based on flags (`DRM_BRIDGE_OP_*`) or use of atomic hooks. Refcount-safe chain traversal matters because bridges can hot-unplug and `next_bridge` is specifically protected against UAF. Bus-format negotiation has fallback paths (`MEDIA_BUS_FMT_FIXED`) that bridge drivers must handle.
- Study notes: this file is a major abstraction boundary. Pay attention to the rules around `mode_valid` vs `mode_fixup` vs `atomic_check`, and how `drm_bridge` inherits from `drm_private_obj` to participate in atomic state like any other private object.

## `sources/bpf-next/include/drm/drm_bridge_connector.h`
- Purpose: declaration for creating a connector wrapper around a bridge chain.
- Important symbols: `drm_bridge_connector_init(struct drm_device *drm, struct drm_encoder *encoder)`.
- Dependencies: only forward declarations for connector/device/encoder.
- Integration role: likely used when the final bridge should surface as a connector without every bridge driver creating its own connector object.
- Risks: the header provides no contract details here; callers must rely on implementation semantics elsewhere. Since it returns a `drm_connector *`, ownership/lifetime rules need to be learned from the implementation, not inferred here.
- Study notes: very small header, but conceptually important because it shows the DRM bridge framework can synthesize connectors from bridge chains.

## `sources/bpf-next/include/drm/drm_bridge_helper.h`
- Purpose: tiny helper surface for bridge-related CRTC reset.
- Important symbols: `drm_bridge_helper_reset_crtc(struct drm_bridge *bridge, struct drm_modeset_acquire_ctx *ctx)`.
- Dependencies: forward declarations only.
- Integration role: bridges that need to trigger CRTC-side reset/recovery can use this helper instead of duplicating acquire-context logic.
- Risks: acquire-context-based helpers usually participate in modeset locking and deadlock retry flows; misuse likely causes lock ordering problems.
- Study notes: sparse header; the existence of this helper suggests bridge code sometimes needs to reach “upstream” into encoder/CRTC state management.

## `sources/bpf-next/include/drm/drm_buddy.h`
- Purpose: DRM-specific print helpers for the generic GPU buddy allocator.
- Important symbols: `drm_buddy_print()` and `drm_buddy_block_print()`.
- Dependencies: includes `linux/gpu_buddy.h` and forward-declares `drm_printer`.
- Integration role: gives DRM drivers/debug paths a standard way to dump GPU memory allocator state through the DRM printer abstraction.
- Risks: debugging-only surface here, but the helper signatures expose allocator internals (`gpu_buddy_block`) so callers need valid allocator/block pointers.
- Study notes: no allocator API is defined here; it is purely a DRM-facing diagnostics adapter around the Linux GPU buddy core.

## `sources/bpf-next/include/drm/drm_cache.h`
- Purpose: cache-management and write-combine capability helpers for DRM memory handling.
- Important symbols: flushing helpers (`drm_clflush_pages`, `drm_clflush_sg`, `drm_clflush_virt_range`), `drm_need_swiotlb()`, architecture policy helper `drm_arch_can_wc_memory()`, early init `drm_memcpy_init_early()`, and `drm_memcpy_from_wc()`.
- Dependencies: `linux/scatterlist.h`, `struct page`, `struct sg_table`, `struct iosys_map`, and build-time architecture config macros.
- Integration role: low-level support for GEM/TTM/buffer-management code that needs explicit cache maintenance or optimized copies from write-combined mappings.
- Risks: architecture behavior is explicitly non-uniform. `drm_arch_can_wc_memory()` disables WC on PPC, Loongson64 MIPS, ARM/ARM64, and LoongArch for coherence reasons; assuming x86-like behavior on those platforms would corrupt data. These APIs are inherently performance- and correctness-critical around DMA.
- Study notes: the long ARM/ARM64 comment explains a hardware-coherency design assumption in the DRM stack. It is one of the clearest statements of cross-arch caveats in this subset.

## `sources/bpf-next/include/drm/drm_client.h`
- Purpose: internal DRM client framework for in-kernel clients such as fbdev emulation or simple display managers.
- Important symbols: `drm_client_funcs` lifecycle/event hooks (`free`, `unregister`, `restore`, `hotplug`, `suspend`, `resume`); `drm_client_dev` stores device/file handle, per-client modesets, suspension/hotplug flags; `drm_client_buffer` wraps a client-owned GEM/fb/mapping tuple; APIs cover init/register/release, buffer creation/mapping/flush, modeset creation/probe/check/commit/DPMS/vblank wait; iterator macros for client modesets and usable connectors.
- Dependencies: Linux mutex/lockdep/types/iosys-map, plus DRM connector/CRTC types and framebuffer/GEM/file structures.
- Integration role: provides a standard way for kernel consumers of KMS to open a DRM file, discover connectors/CRTCs, allocate dumb buffers, and drive modesets without going through userspace.
- Risks: concurrency is explicit. `restore` may race with `drm_open()` unless the client handles master acquisition itself. `modeset_mutex` must protect `modesets`, and `drm_client_for_each_modeset()` asserts that lock. The `gem` field in `drm_client_buffer` is marked discouraged for new code because framebuffer refs already own GEM lifetimes.
- Study notes: this header exposes a fairly complete internal “mini userspace” API. The `drm_client_for_each_connector_iter` macro intentionally filters out writeback connectors, which is an important policy detail.

## `sources/bpf-next/include/drm/drm_client_event.h`
- Purpose: conditional event-dispatch API from DRM core into registered DRM clients.
- Important symbols: `drm_client_dev_unregister()`, `drm_client_dev_hotplug()`, `drm_client_dev_restore()`, `drm_client_dev_suspend()`, `drm_client_dev_resume()`, with stubbed no-op inline versions when `CONFIG_DRM_CLIENT` is disabled.
- Dependencies: only `linux/types.h` and `struct drm_device`.
- Integration role: lets generic DRM code raise lifecycle and hotplug events without open-coding `#ifdef CONFIG_DRM_CLIENT` everywhere.
- Risks: behavior is compile-time optional. Callers get silent no-ops when the config is off, so relying on side effects unconditionally would be wrong.
- Study notes: a classic config-gated facade header; useful to trace where client support is truly optional in the subsystem.

## `sources/bpf-next/include/drm/drm_color_mgmt.h`
- Purpose: shared color-management helpers for LUT/CTM conversion, standard color properties, LUT validation, and gamma/palette programming.
- Important symbols: inline converters `drm_color_lut_extract()` and `drm_color_lut32_extract()`, CTM converter `drm_color_ctm_s31_32_to_qm_n()`, CRTC color-mgmt enable/setup helpers, LUT-size helpers, enums for `drm_color_encoding` and `drm_color_range`, property creator `drm_plane_create_color_properties()`, LUT-test flags (`DRM_COLOR_LUT_EQUAL_CHANNELS`, `DRM_COLOR_LUT_NON_DECREASING`), validators (`drm_color_lut_check`, `drm_color_lut32_check`), and gamma/palette load/fill helpers.
- Dependencies: `linux/ctype.h`, `linux/math64.h`, `drm_property.h`, and `struct drm_color_lut`/`drm_color_lut32` from DRM UAPI types.
- Integration role: centralizes user-to-hardware numeric conversions and common standard property exposure so drivers can implement color pipelines with consistent ABI semantics.
- Risks: numeric precision matters. Bit-precision conversion rules intentionally follow OpenGL fixed-point semantics; deviating in drivers would create user-visible mismatches. LUT blob lengths must match the expected element struct size. Validation flags encode hardware limitations that drivers must choose correctly.
- Study notes: this file bridges abstract userspace color properties and concrete hardware tables. The helpers for loading 888/565/555 gamma or 332/8-bit palettes show the subsystem still supports a wide range of legacy hardware formats.

## `sources/bpf-next/include/drm/drm_colorop.h`
- Purpose: defines the newer DRM “colorop” object model for per-plane color pipelines, including object/state types, property schema, initialization helpers, and stringification.
- Important symbols: `DRM_COLOROP_FLAG_ALLOW_BYPASS`; `enum drm_colorop_curve_1d_type` enumerating common transfer functions; `struct drm_colorop_state` with `bypass`, `curve_1d_type`, `multiplier`, blob `data`, and atomic-state backpointer; `struct drm_colorop` with mode object base, plane ownership, current state, standard property pointers, pipeline `next`, LUT interpolation metadata, and init helpers for 1D curve, 1D LUT, CTM, multiplier, and 3D LUT objects.
- Dependencies: includes `drm_mode_object.h`, `drm_mode.h`, `drm_property.h`; relies on atomic state, planes, property blobs, and enums like `drm_colorop_type` / interpolation types defined elsewhere.
- Integration role: extends DRM KMS with explicitly modeled, chainable color-processing stages attached to planes. `drm_atomic_state` in `drm_atomic.h` already contains a `colorops` array, so colorops participate directly in transactions.
- Risks: properties are type-dependent, so drivers/userspace must not assume every field is meaningful for every colorop. Current state is protected by a mutex in comments, but nonblocking commits may access it locklessly through atomic ordering, matching the general atomic-state hazards. The `next` pointer builds a pipeline graph; incorrect setup can misrepresent hardware topology.
- Study notes: this is a newer abstraction than classic CRTC color management. Compare it against `drm_color_mgmt.h`: that file focuses on CRTC/connector color properties, while this one models programmable per-plane stages as first-class KMS objects.

## `sources/bpf-next/include/drm/drm_connector.h`
- Purpose: central connector framework header. It defines connector status/registration/state enums, sink capability data structures, connector atomic state, HDMI/CEC/audio substructures, the main `drm_connector` object, connector vtables, property helpers, registration/lookup/lifetime APIs, and connector iteration utilities.
- Important symbols: large enum/data surface including `drm_connector_status`, `drm_connector_registration_state`, TV mode enums, HDMI/DP colorspace/output-format enums, `drm_display_info`, `drm_connector_state`, `drm_connector_hdmi_funcs`, `drm_connector_funcs`, `drm_cmdline_mode`, and the full `drm_connector` struct with registration state, mode lists, display info, property pointers, EDID fields, current atomic state, HDMI/CEC helpers, and tiling metadata.
- Dependencies: includes Linux list/llist/HDMI/notifier helpers, DRM mode-object/property/util headers, and UAPI mode definitions. It forward-declares many DRM subsystems: panel, encoder, privacy screen, EDID, I2C, codec params, etc.
- Integration role: connectors are the DRM representation of sinks/outputs. This header is the integration point for EDID parsing, HDMI/DP feature exposure, privacy screen controls, tiling, audio/CEC, property registration, command-line mode overrides, and atomic connector state duplication/validation.
- Risks: very stateful object with multiple lock domains. Comments explicitly distinguish fields protected by `mode_config.mutex`, connector `mutex`, `connection_mutex`, `eld_mutex`, and override mutexes. Registration state restricts legal post-unregister operations. Atomic drivers must implement state duplication/destruction correctly, and must fill `best_encoder` for correct IOCTL reporting. Many properties become user-visible ABI once attached.
- Study notes: this header is the public face of KMS sink management. For focused reading, break it into layers: sink capability data (`drm_display_info`), mutable transaction state (`drm_connector_state`), hardware-control vtables (`drm_connector_funcs`/HDMI funcs), then the long-lived runtime object (`drm_connector`).
