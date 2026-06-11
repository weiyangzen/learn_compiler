## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display.h`
- Purpose: umbrella display header for i915 display code. It names core enums/objects, supplies iteration macros, lightweight helpers, and declares a large cross-module API for modesetting, transcoders, PHY/port mapping, M/N link math, power domains, and atomic state handling.
- Important symbols/configuration: `pipe_name()`, `transcoder_name()`, `port_identifier()`, `transcoder_is_dsi()`, `enum tc_port`, `enum phy`, `enum phy_fia`; many `for_each_*` macros over pipes/transcoders/planes/connectors/CRTCs/encoders and atomic state objects; `INTEL_DISPLAY_STATE_WARN()` centralizes noisy state-check reporting behind `verbose_state_checks`.
- Dependencies: pulls in DRM core types plus `i915_reg_defs.h` and `intel_display_limits.h`; most prototypes depend on `intel_crtc_state`, `intel_atomic_state`, `intel_display`, encoder/plane types, and register types like `i915_reg_t`.
- Integration role: this is the shared contract between display submodules. Iteration macros encode common traversal patterns, and function declarations expose the top-level display pipeline operations used by driver bring-up, atomic commits, validation, and hardware programming.
- Risks: many macros evaluate arguments repeatedly and assume stable enum/layout contracts; pipe/transcoder ordering assumptions are important; helper names still straddle legacy aliases (`TRANSCODER_DSI_A/C` vs `TRANSCODER_DSI_0/1`).
- Study notes: read alongside `intel_display_limits.h` and `intel_display_device.h` first, then use the prototype groups here to map which `.c` files own validation, modeset, encoder, and interrupt logic.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_conversion.c`
- Purpose: transitional conversion helper from generic `drm_device` to `intel_display *`.
- Important symbols/configuration: `__drm_to_display()` uses `container_of()` on `struct __intel_generic_device`.
- Dependencies: includes `drm/intel/display_member.h` and `intel_display_conversion.h`; depends on a shared struct-layout contract between `drm_i915_private`, `xe_device`, and `__intel_generic_device`.
- Integration role: provides a common path for display code that wants `intel_display` from a DRM device without hardcoding driver-private types.
- Risks: explicitly relies on relative member offsets across different device structs; if those layouts drift, this becomes ABI-like breakage inside the kernel. The comment points to static assertions as the guard.
- Study notes: this file is tiny but important for i915/xe code sharing; the real safety story lives in the referenced static assertions.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_conversion.h`
- Purpose: declares the transitional DRM-to-display helper.
- Important symbols/configuration: `struct intel_display *__drm_to_display(struct drm_device *drm);`; header comment says this is conversion-only, not a permanent general API.
- Dependencies: only forward declarations.
- Integration role: keeps the conversion helper isolated so display code can include a minimal header.
- Risks: naming with leading `__` and “transitional” comment signals churn; callers should expect this interface to disappear once struct conversion work completes.
- Study notes: pair with `intel_display_conversion.c`; there is no extra policy here beyond the declaration boundary.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_core.h`
- Purpose: central definition of `struct intel_display` and major display-owned substructures.
- Important symbols/configuration: function tables `intel_display_funcs` and `intel_wm_funcs`; subsystem state holders such as `intel_audio`, `intel_dpll_global`, `intel_frontbuffer_tracking`, `intel_hotplug`, `intel_vbt_data`, `intel_wm`; large `struct intel_display` aggregating runtime state, locks, workqueues, global state objects, power, IRQ, backlight, HDCP, GMBUS, FBC, restore state, etc.
- Dependencies: Linux locking/workqueue/list primitives; DRM connector/modeset types; many internal display headers (`intel_cdclk.h`, `intel_display_device.h`, `intel_display_power.h`, `intel_dpll_mgr.h`, `intel_fbc.h`, `intel_gmbus.h`, `intel_wm_types.h`, etc.).
- Integration role: this is the in-memory backbone of the display driver. Almost every other file here reads or mutates fields in this struct, and the nested grouping documents subsystem ownership boundaries.
- Risks: very high coupling and lifetime complexity; correctness depends on following lock comments (`wm_mutex`, `irq.lock`, `gmbus.mutex`, `hdcp_mutex`, etc.); fields like cached IMRs and shadow registers must stay synchronized with HW.
- Study notes: study the nested groups, not just field names. The comments often explain the hardware or locking invariant more clearly than the type alone.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs.c`
- Purpose: debugfs exposure for display capabilities, runtime state, connector/CRTC/plane dumps, power domains, DDBs, MST topology, underrun reset, DSC/FEC controls, LPSP capability, and per-CRTC debug files.
- Important symbols/configuration: `intel_display_debugfs_list[]`; helpers such as `intel_crtc_info()`, `intel_connector_info()`, `intel_plane_uapi_info()`, `intel_plane_hw_info()`; optional `CONFIG_DRM_I915_DEBUG_VBLANK_EVADE` support for update histograms; writable debugfs fops for FIFO underrun reset and DSC/joiner forcing.
- Dependencies: heavy DRM/debugfs usage plus many display subsystems (`intel_dp`, `intel_psr`, `intel_hdcp`, `intel_tc`, `intel_wm`, `intel_fbc`, `intel_drrs`, `intel_vdsc`, etc.).
- Integration role: operator/developer introspection layer. It assembles live state from many modules under DRM object debugfs trees and root-level device debugfs.
- Risks: writable debugfs knobs mutate live policy (`force_dsc_en`, `force_dsc_bpc`, `force_joined_pipes`) and are lightly validated; lock coverage varies by path; many code paths assume connected encoders/CRTCs and return `-ENODEV` if state changes underneath.
- Study notes: useful map of what the driver considers important runtime state. The formatting helpers also reveal which `intel_*_state` fields matter during bring-up/debugging.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs.h`
- Purpose: public debugfs registration declarations with `CONFIG_DEBUG_FS` stubs.
- Important symbols/configuration: `intel_display_debugfs_register()`, `intel_connector_debugfs_add()`, `intel_crtc_debugfs_add()`; no-op inline fallbacks when debugfs is disabled.
- Dependencies: forward declarations only.
- Integration role: lets higher-level probe/register code call debugfs setup without local `#ifdef` noise.
- Risks: none beyond compile-time feature gating; callers must not rely on side effects when `CONFIG_DEBUG_FS` is off.
- Study notes: the stubbed pattern is standard kernel style and keeps call sites simpler.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs_params.c`
- Purpose: generic debugfs export of display module parameters from `display->params`.
- Important symbols/configuration: typed show/open/write handlers for `int` and `unsigned int`; `_Generic`-based `_intel_display_param_create_file()` dispatches to bool/int/uint/ulong/string creators; `INTEL_DISPLAY_PARAMS_FOR_EACH(REGISTER)` drives registration.
- Dependencies: `debugfs`, DRM driver name, `intel_display_core.h`, `intel_display_params.h`.
- Integration role: builds a `<driver>_params` debugfs directory and exposes each display parameter with its configured mode.
- Risks: writes go directly to live parameter storage with minimal validation beyond numeric/bool parsing; type coverage is hardcoded in `_Generic`, so new parameter types need explicit support; `debugfs_create_file_unsafe()` assumes callers accept debugfs lifetime rules.
- Study notes: this file is a good example of macro-driven parameter reflection inside the kernel without separate metadata tables.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs_params.h`
- Purpose: declaration for parameter debugfs registration.
- Important symbols/configuration: `intel_display_debugfs_params(struct intel_display *display)`.
- Dependencies: forward declaration only.
- Integration role: called from main display debugfs registration.
- Risks: none visible.
- Study notes: thin companion header only.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_device.c`
- Purpose: platform/device description database plus display-device probe/runtime-init logic.
- Important symbols/configuration: large `platform_desc`/`subplatform_desc` tables; macros building common feature sets (`I830_DISPLAY`, `GEN3_DISPLAY`, `XE_D_DISPLAY`, `XE_LPD_FEATURES`, etc.); PCI ID map `intel_display_ids[]`; GMD-ID based map `gmdid_display_map[]`; probe flow in `intel_display_device_probe()`; runtime fuse/capability adjustment in `__intel_display_device_info_runtime_init()`.
- Dependencies: PCI, DRM print/color headers, Intel PCI ID headers, display register access (`intel_de_read()`), display workarounds, params, opregion, step decoding.
- Integration role: converts raw PCI/GMD identity into `intel_display_device_info`, runtime feature masks, stepping, port/pipe/transcoder availability, scaler/sprite counts, and final enable/disable decisions. This is the hardware-capability root for most `HAS_*` macros.
- Risks: table maintenance is delicate; feature defaults, port masks, and stepping maps can drift from hardware reality; GMD probing depends on MMIO read success; runtime init may zero the whole runtime-info struct on fused-off/no-display detection, so downstream code must respect `HAS_DISPLAY()`.
- Study notes: separate static defaults from runtime overrides. The most valuable reading path is `intel_display_device_probe()` then `intel_display_device_info_runtime_init()`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_device.h`
- Purpose: shared type and macro definitions for display platform identification and runtime capability queries.
- Important symbols/configuration: `INTEL_DISPLAY_PLATFORMS()` bitmap-backed platform flags; `intel_display_runtime_info` and `intel_display_device_info`; many `HAS_*`/`IS_DISPLAY_VER*`/`DISPLAY_*` macros; MMIO offset helpers like `INTEL_DISPLAY_DEVICE_PIPE_OFFSET()`.
- Dependencies: bitops/types and `intel_display_limits.h`; relies on `STEP_*` values and `drm_WARN_ON()` from included users.
- Integration role: this header is the display feature policy layer. Almost all generation checks in the driver collapse to these macros rather than open-coded platform tests.
- Risks: macro-heavy API hides side effects and can duplicate logic; correctness depends on `intel_display_device.c` filling runtime info accurately; platform aliases and display-version gates can be subtle.
- Study notes: understand the distinction between immutable `DISPLAY_INFO()` flags and mutable `DISPLAY_RUNTIME_INFO()` flags; many runtime checks intentionally use the latter because fuses or straps can disable features.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_driver.c`
- Purpose: high-level display driver lifecycle orchestration: probe, registration, removal, suspend/resume, and display-access gating.
- Important symbols/configuration: staged probe functions `intel_display_driver_early_probe()`, `_probe_noirq()`, `_probe_nogem()`, `_probe()`; registration/removal pairs; access control helpers `intel_display_driver_enable_user_access()`, `disable_...`, `suspend_...`, `resume_...`, `check_access()`; mode config setup in `intel_mode_config_init()`.
- Dependencies: broad integration with BIOS, power domains, CDCLK, CRTC/plane init, DPLL, outputs, hotplug, fbdev, HDCP, PSR, PMDemand, MST, watermark, ACPI, privacy screen, and DRM atomic helpers.
- Integration role: this is the control plane for display bring-up and teardown. It sequences subsystem initialization so lower-level modules can assume prerequisites are satisfied.
- Risks: ordering is the main hazard. Workqueue creation/cleanup, power-domain init, user-access gating, and suspend/resume state duplication must remain matched; failures use many unwind labels, so regressions often show up as leaks or partially initialized subsystems.
- Study notes: read as three timelines: cold probe, unregister/remove, and suspend/resume. The staged naming (`noirq`, `nogem`) mirrors dependency boundaries.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_driver.h`
- Purpose: declarations for the high-level display driver lifecycle and access-control API.
- Important symbols/configuration: probe/remove/register/suspend/resume entry points; internal resume helper `__intel_display_driver_resume()`; access gating functions.
- Dependencies: forward declarations only.
- Integration role: interface between top-level driver code and the display orchestration layer in `intel_display_driver.c`.
- Risks: the staged API implies required call ordering, but the header itself does not encode it.
- Study notes: pair with the `.c` file comments; they document the intended sequencing much more clearly than the prototypes.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_irq.c`
- Purpose: generation-specific display interrupt reset/init/ack/dispatch code, plus vblank enable/disable helpers and limited IRQ snapshot/debug support.
- Important symbols/configuration: low-level helpers `irq_reset()`, `irq_init()`, `error_reset()`, `error_init()`; many handlers split by platform family (`i9xx`, `ilk`, `ivb`, `gen8`, `gen11`, `vlv`, `bdw`, `mtp/icp`); pipe-fault handler tables mapping fault bits to plane IDs; PSR/CRC/flip-done/vblank/hotplug/GMBUS/AUX/PMDemand handling; power-well post-enable/pre-disable hooks.
- Dependencies: DRM vblank/print, many register headers, runtime PM wrappers, hotplug IRQ helpers, PSR, DSB, parent IRQ layer, FIFO underrun, GMBUS, opregion, pmdemand, plane/CRTC helpers.
- Integration role: this is the display-side IRQ engine. It owns mask caching, HW ack ordering, event fanout into subsystem handlers, and generation quirks such as DSI TE as vblank or fused interrupt blocks behind power wells.
- Risks: register ack ordering is critical and generation-specific; cached IMR state must match hardware; many paths assume interrupts only change under `display->irq.lock`; “master control interrupt lied” messages show defensive handling for races/back-queue behavior.
- Study notes: use the file by generation. Start with the common helpers and postinstall/reset functions, then read the handler path for the target platform family.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_irq.h`
- Purpose: public declarations for display IRQ control, vblank ops, reset/postinstall hooks, pipestat helpers, error IRQ helpers, and snapshot capture.
- Important symbols/configuration: exported per-generation enable/disable/reset functions; `gen8_irq_power_well_post_enable()`/`pre_disable()`; `intel_display_irq_snapshot_*()` interface.
- Dependencies: forward declarations and `intel_display_limits.h`.
- Integration role: allows the rest of the display stack and parent driver to call generation-appropriate IRQ routines without seeing implementation details.
- Risks: many functions are generation-specific but exposed uniformly; misuse is possible if callers do not gate on platform/version first.
- Study notes: this header is most useful as an index into `intel_display_irq.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_jiffies.h`
- Purpose: tiny timing helpers for jiffies-based timeout calculation and “wait remaining time since event A” semantics.
- Important symbols/configuration: `msecs_to_jiffies_timeout()` adds one jiffy and caps at `MAX_JIFFY_OFFSET`; `wait_remaining_ms_from_jiffies()` computes a target time once and sleeps uninterruptibly until reached.
- Dependencies: `linux/jiffies.h`, `schedule_timeout_uninterruptible()`, `time_after()`.
- Integration role: shared utility for display code that needs minimum-delay sequencing based on a previously recorded jiffies timestamp.
- Risks: uses uninterruptible sleep; callers must ensure that is acceptable. The helper assumes timestamp and wait duration are sensible and uses current `jiffies` only once to avoid drift.
- Study notes: the added `+1` jiffy is deliberate to avoid undershooting the requested timeout after conversion truncation.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_limits.h`
- Purpose: central enum definitions and hard limits for display pipes, transcoders, planes, ports, HPD pins, AUX channels, and color blocks.
- Important symbols/configuration: fixed-order `enum pipe` and `enum transcoder` with explicit comments about 1:1 mapping assumptions; `enum plane_id` and `I915_MAX_PLANES`; port aliases for Type-C/XE_LPD layouts; HPD and AUX channel enums.
- Dependencies: none besides standard preprocessing.
- Integration role: foundational numeric contract used by iteration macros, register macros, array sizing, and platform capability tables across the display driver.
- Risks: comments explicitly warn that enum values are ABI-like within the driver. Changing ordering or aliasing would break register/addressing logic and array indexing assumptions.
- Study notes: this file is small but essential. Read it before any file that uses `BIT(pipe)`, `BIT(transcoder)`, plane arrays, or port masks.
