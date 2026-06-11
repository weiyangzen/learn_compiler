## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_regs.h`
- Purpose: central MMIO register map for the i915 display block across many generations; it defines offsets plus field encodings for clocks/PLLs, pipe/transcoder timing, hotplug, interrupts, DDI/DP, power wells, scalers, and workaround/chicken registers.
- Important details: everything is macro-based on helpers from `intel_display_reg_defs.h` such as `_MMIO*`, `REG_BIT`, `REG_FIELD_PREP`, and `_PICK*`; integration is broad because higher-level modeset, IRQ, PHY, power, and WA code all program these names instead of raw addresses. Risks/study notes: semantics are highly generation-specific, many names alias the same bits/registers under different platform meanings, and helpers often encode “width-1” or port/pipe/transcoder selection, so misuse is easy if the caller ignores platform context.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reset.c`
- Purpose: coordinates display-side reset preparation and restoration around a GPU/display reset. `intel_display_reset_prepare()` wedges out a stuck modeset if `pending_fb_pin` is set, serializes with `mode_config.mutex`, acquires all modeset locks, duplicates atomic state, and disables all CRTCs.
- Important details: `intel_display_reset_finish()` either re-commits the duplicated state for test-only resets or reinitializes display HW with `intel_pps_unlock_regs_wa()`, `intel_display_driver_init_hw()`, `intel_clock_gating_init()`, `intel_cx0_pll_power_save_wa()`, `intel_hpd_init()`, then resumes from saved state. Risks/study notes: callers must treat a `true` return as “finish must run” even after internal failures; lock lifetime spans the prepare/finish pair; `fetch_and_zero()` is used to consume `modeset_state` exactly once.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reset.h`
- Purpose: public reset API for the display subdriver, exposing the prepare/finish pair and a `modeset_stuck_fn` callback type used to break wedged modesets.
- Important details: the interface is intentionally small and stateful; integration relies on callers pairing `intel_display_reset_prepare()` with `intel_display_reset_finish()`. Study note: `intel_display_reset_test()` is a policy query over `display->params.force_reset_modeset_test`, not a reset action.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rpm.c`
- Purpose: thin adapter layer from display code to the parent runtime-PM interface stored under `display->parent->rpm`.
- Important details: it exposes normal/raw/noresume/if-in-use wakeref getters plus put and assertion helpers, keeping display code decoupled from the concrete parent implementation. Risks/study notes: there is no local validation or fallback here, so pairing and lifetime rules come entirely from the upstream RPM backend.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rpm.h`
- Purpose: declares the display RPM wrapper API and provides scoped helper macros `__with_intel_display_rpm()` and `with_intel_display_rpm()`.
- Important details: the scope macro acquires a `struct ref_tracker *` in a single-iteration `for` loop and releases it in the loop increment expression. Risks/study notes: this is convenient but not fully RAII-safe in C, since `break`, `goto`, or `return` can bypass the release path.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rps.c`
- Purpose: ties display activity to RPS/GPU-frequency behavior. The main path, `intel_display_rps_boost_after_vblank()`, attaches a waitqueue callback that boosts RPS if a fence is still not started by the next vblank wakeup.
- Important details: it depends on DRM vblank refs/waitqueues, `dma_fence`, parent RPS hooks, and display IRQ helpers; `intel_display_rps_mark_interactive()` mirrors interactive state into `intel_atomic_state`, while the `ilk_*` helpers enable/disable/handle `DE_PCU_EVENT`. Risks/study notes: the wait object self-frees in the callback, so the wake path owns cleanup; boosting is gated to platforms with parent RPS support and display version >= 6.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rps.h`
- Purpose: declares the display-to-RPS integration surface: post-vblank boosting, interactive marking, and Ironlake IRQ hooks.
- Important details: this header is just the contract layer; real policy lives in `intel_display_rps.c` and in parent RPS callbacks. Study note: `intel_display_rps_mark_interactive()` mutates both hardware-facing policy and atomic-state bookkeeping.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_snapshot.c`
- Purpose: captures a lightweight diagnostic snapshot of display identity/runtime state plus IRQ and DMC sub-snapshots.
- Important details: `intel_display_snapshot_capture()` copies `DISPLAY_INFO()`, `DISPLAY_RUNTIME_INFO()`, and global display params, then attaches results from `intel_display_irq_snapshot_capture()` and `intel_dmc_snapshot_capture()`; `print()` dumps those pieces and `free()` releases them. Risks/study notes: allocation uses `GFP_ATOMIC`, so this is meant for constrained/debug contexts; the code tolerates `NULL` sub-snapshots and prints only what was captured.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_snapshot.h`
- Purpose: declares the snapshot capture/print/free API used for display diagnostics and crash-style reporting.
- Important details: the type is opaque outside the implementation, so callers only manage it through the three helper functions. Study note: the header exposes no mutation API, reinforcing that snapshots are immutable records.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_trace.c`
- Purpose: the single translation unit that instantiates tracepoints by defining `CREATE_TRACE_POINTS` and including `intel_display_trace.h`.
- Important details: the `#ifndef __CHECKER__` guard avoids confusing static-analysis/checker tooling with tracepoint generation. Risks/study notes: this file must remain unique in the build, otherwise tracepoint symbol duplication occurs.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_trace.h`
- Purpose: defines display trace events for pipe enable/disable, flip/CRC/underrun, watermark programming, plane/scaler updates, FBC, vblank work, pipe update timing, and frontbuffer activity.
- Important details: it depends on the kernel tracepoint framework plus display helpers like `intel_crtc_get_vblank_counter()` and `intel_get_crtc_scanline()`; `TRACE_SYSTEM` is selected as `i915` or `xe`, and compile-time assertions lock the fixed four-pipe format string to `I915_MAX_PIPES`. Risks/study notes: trace fast-assign blocks execute nontrivial reads on hot paths, the format model assumes pipes A-D, and the standard `TRACE_INCLUDE_PATH`/`define_trace.h` pattern means include path correctness matters for build integration.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_types.h`
- Purpose: core type hub for the display subsystem. It defines the major runtime and atomic state objects: framebuffer/view, encoder/connector/panel/HDCP/DP, plane/CRTC state, watermark state, PSR/PPS, flip queues, and many conversion helpers.
- Important details: the file is the shared contract between most display modules, with large callback tables in `struct intel_encoder`/`struct intel_plane`, dual `uapi` vs `hw` state in atomic structs, and `_Generic`-based `to_intel_display()` conversions. Risks/study notes: this is state-dense and generation-heavy code, so invariants are easy to break; when studying it, separate “userspace requested state” from “derived/programmed HW state” and treat the inline conversion/accessor helpers as part of the subsystem ABI.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_utils.c`
- Purpose: provides small environment queries about virtualization and IOMMU/VT-d status for display code.
- Important details: `intel_display_run_as_guest()` is x86-only and returns true for non-native hypervisors, while `intel_display_vtd_active()` first checks `device_iommu_mapped()` and otherwise assumes VT-d-like protection when running as a guest. Risks/study notes: non-x86 always reports “not guest,” and the guest fallback is a policy assumption rather than a hardware proof.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_utils.h`
- Purpose: utility macro/header layer exposing `MISSING_CASE`, `fetch_and_zero`, frequency helpers, and the guest/VT-d query prototypes.
- Important details: `fetch_and_zero(ptr)` is a simple destructive read used by reset code, and `KHz`/`MHz` are plain arithmetic macros. Risks/study notes: `fetch_and_zero` is not atomic despite the name, and the frequency macros have no overflow/type protection.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_wa.c`
- Purpose: centralizes display workaround application and workaround-presence predicates. `intel_display_wa_apply()` eagerly programs a small set of platform-specific registers, while `__intel_display_wa()` answers “does this platform/step need WA X?” for a larger catalog.
- Important details: dependencies are register helpers from `intel_de.h`, register names from `intel_display_regs.h`, and platform/stepping predicates from `intel_step.h`; the predicate switch is keyed by `enum intel_display_wa` and mixes display version, platform booleans, stepping ranges, and PCH type checks. Risks/study notes: this table is maintenance-sensitive because enum order and switch coverage must stay synchronized, and defaulting to a warning means missing entries are caught only at runtime.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_wa.h`
- Purpose: declares the workaround API, the WA enum, and the `intel_display_wa()` wrapper that stringifies the requested WA for diagnostics.
- Important details: the header also provides an `I915`-specific inline stub for `intel_display_needs_wa_16023588340()` so i915 builds can compile without an out-of-line implementation. Risks/study notes: the comment explicitly states that every enum entry must have a corresponding `__intel_display_wa()` case.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy.c`
- Purpose: serialized accessor layer for Dekel PHY registers, which require programming a HIP index register before touching the banked MMIO register.
- Important details: `intel_dkl_phy_init()` initializes `display->dkl.phy_lock`; all read/write/rmw/posting-read helpers take that spinlock, call `dkl_phy_set_hip_idx()`, and then use `intel_de_*()` on `DKL_REG_MMIO(reg)`. Risks/study notes: bank selection and data access are inseparable, so callers should not bypass these helpers; invalid TC-port decoding only warns and returns, and lock-based serialization implies register access ordering is a correctness requirement.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy.h`
- Purpose: public header for the Dekel PHY access helpers and the `struct intel_dkl_phy_reg`-based API.
- Important details: it includes `intel_dkl_phy_regs.h` so callers can construct typed PHY register identifiers and then use the serialized accessors from `intel_dkl_phy.c`. Study note: this header intentionally exposes only primitive access operations, keeping higher-level PHY policy elsewhere.
