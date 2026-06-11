## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc.c`
Purpose: full FBC implementation across gens, from capability checks and stolen-memory allocation to register programming, runtime invalidation, underrun recovery, and debugfs. Important symbols: `intel_fbc`, `intel_fbc_state`, per-gen `intel_fbc_funcs`, validation helpers for format/stride/rotation/size, dirty-rect support, sys-cache support, and atomic hooks like `intel_fbc_atomic_check()`, `intel_fbc_pre_update()`, `intel_fbc_update()`, `intel_fbc_flush()`. Dependencies/integration: wired into atomic plane/CRTC state, frontbuffer tracking, stolen memory manager, workarounds, display MMIO, and FIFO underrun handling; risks are heavy generation-specific branching, lock ordering (`fbc->lock` vs stolen lock), many WA-gated disable paths, and subtle plane/fence/stride constraints that can silently suppress FBC.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc.h`
Public FBC interface and enum namespace. Important symbols: `enum intel_fbc_id`, lifecycle hooks for init/cleanup/sanitize/update, frontbuffer invalidate/flush hooks, dirty-rect helpers, FIFO-underrun handling, and `intel_fbc_need_pixel_normalizer()` for FP16-capable formats. Integration role: this is the contract used by display atomic, frontbuffer, debugfs, and underrun code; study the call flow around `atomic_check -> update -> pre/post_update -> invalidate/flush`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc_regs.h`
Register map and bitfield definitions for legacy FBC, DPFC/ILK+ FBC, dirty-rect programming, debug status, stride override, and system-cache usage. Important configuration points: `FBC_CONTROL`, `DPFC_CONTROL`, `GLK_FBC_STRIDE`, `XE3_FBC_DIRTY_*`, `SNB_DPFC_*`, `MSG_FBC_REND_STATE`, `XE3P_LPD_FBC_SYS_CACHE_USAGE_CFG`. Risk/study note: several bit meanings are generation-specific or overloaded (`DPFC_CTL_FALSE_COLOR` vs `DPFC_CTL_SR_EN`), so these macros must be read alongside the per-gen programming paths in `intel_fbc.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev.c`
Implements DRM fbdev emulation glue for i915: reuse a BIOS framebuffer when possible, otherwise allocate one, pin it into GGTT, expose mmap/suspend/pan/blank ops, and invalidate the frontbuffer on fbcon-visible changes. Important symbols: `struct intel_fbdev`, `intel_fbdev_driver_fbdev_probe()`, `intel_fbdev_init_bios()`, `intel_fbdev_setup()`, and the `fb_ops`/`drm_fb_helper_funcs` tables. Dependencies/integration: sits between `drm_fb_helper`, Intel framebuffer objects/VMAs, runtime PM, and frontbuffer invalidation; risks are leaked VMA pinning by design on destroy, BIOS fb suitability checks, and stolen-backed buffers needing explicit zeroing on resume.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev.h`
Small fbdev emulation API surface with `CONFIG_DRM_FBDEV_EMULATION` gating. Important symbols: `INTEL_FBDEV_DRIVER_OPS`, setup/probe accessors, and no-op inline stubs when fbdev is disabled. Integration role: keeps callers buildable regardless of config; study note is that all real behavior lives in `intel_fbdev.c`/`intel_fbdev_fb.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev_fb.c`
Framebuffer-object backend for fbdev: pitch alignment, stolen-vs-shmem-vs-lmem allocation policy, and `fb_info` population with physical/iomap addresses. Important symbols: `intel_fbdev_fb_pitch_align()`, `intel_fbdev_fb_prefer_stolen()`, `intel_fbdev_fb_bo_create()`, `intel_fbdev_fb_fill_info()`. Dependencies/integration: depends on GEM object creation, LMEM/stolen/shmem allocators, GGTT/VMA iomap pinning, and ww locking; risks are Meteor Lake’s forced stolen avoidance, size heuristics that reserve stolen for more important features, and iomap failures surfacing late.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev_fb.h`
Declarations for fbdev framebuffer allocation/fill helpers. Important configuration: exposes the allocation preference predicate, pitch alignment helper, and BO lifecycle helpers used by `intel_fbdev.c`. Study note: ABI is narrow and implementation-specific to i915 GEM/`i915_vma`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi.c`
FDI transport control for pre-DDI and hybrid platforms: link training, PLL enable/disable, bandwidth/lane computation, affected-CRTC propagation, and state assertions. Important symbols: assert helpers, `intel_fdi_link_train()`, `ilk_fdi_compute_config()`, `intel_fdi_atomic_check_link()`, per-platform trainers (`ilk`, `gen6`, `ivb`, `hsw`), and IVB bifurcation logic for shared B/C lanes. Dependencies/integration: tied to atomic CRTC state, DP M/N computation, link-BW fallback logic, DDI buffer setup on HSW+, and MMIO register programming; main risks are platform/stepping-specific training sequences, precise udelay/posting-read timing, and IVB 3-pipe lane-sharing corner cases.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi.h`
Public header for FDI config, training, PLL control, and state assertions. Important symbols: compute/check helpers, normal/manual training entry points, HSW FDI-over-DDI helpers, and underrun-style assertion utilities. Study note: there is a duplicated `struct intel_display;` forward declaration, but otherwise this is a straightforward API header.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi_regs.h`
FDI register definitions for PLL BIOS settings, TX/RX control, link training patterns, misc timing knobs, TU size, and RX interrupt bits. Important configuration points: different training encodings for ILK/SNB/IVB/CPT, `FDI_DP_PORT_WIDTH()`, `FDI_RX_MISC`, and IIR/IMR lock bits. Risk/study note: many macros are raw shifts rather than `REG_FIELD_PREP()`, reflecting older register style and making misuse easier in new code.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fifo_underrun.c`
Central FIFO-underrun reporting/clearing logic for CPU pipes and PCH transcoders, including debug register decoding and FBC escalation. Important symbols: platform-specific enable/disable/check helpers, `intel_cpu_fifo_underrun_irq_handler()`, `intel_pch_fifo_underrun_irq_handler()`, `intel_check_*_fifo_underruns()`, and `read_underrun_dbg_info()` which also calls `intel_fbc_read_underrun_dbg_info()`. Dependencies/integration: uses IRQ locking, display IRQ programming, per-CRTC disable flags, tracepoints, and FBC’s “disable on underrun” path; risks are shared interrupt domains that effectively gate all pipes together and stale debug bits that must be cleared before re-enabling reporting.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fifo_underrun.h`
Public API for initializing, toggling, checking, and handling FIFO underrun reporting. Integration role: consumed by modeset and IRQ paths; the main study point is the distinction between CPU-pipe and PCH-transcoder reporting.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fixed.h`
Header-only 16.16 unsigned fixed-point utility layer. Important symbols: `uint_fixed_16_16_t`, conversion helpers, min/max/clamp, and multiply/divide/add helpers with round-up variants. Risks: unsigned-only arithmetic, `WARN_ON()` truncation on overflow into `u32`, and implicit precision loss on multiply/divide; useful as low-level math infrastructure, not a full numeric abstraction.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_flipq.c`
Implements Pipe DMC flip queues for timed DSB execution on newer platforms. Important symbols: queue sizing/offset helpers, per-CRTC init, support gating in `intel_flipq_supported()`, execution-time estimation, preemption, queue-tail writes, enable/disable/reset, `intel_flipq_add()`, and distinct entry layouts for LNL vs PTL. Dependencies/integration: requires loaded DMC firmware, pipe DMC MMIO, DSBs, vblank/VRR timing, and several display WAs; risks are queue overflow, preempt timeouts, firmware/platform version coupling, and assumptions about event triggering/scanline timing.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_flipq.h`
Public flip-queue API: capability query, init/reset, enable/disable, enqueue, timing helpers, and debug dump. Integration role: used by display update code that wants DMC-scheduled DSB execution rather than immediate programming.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_frontbuffer.c`
Frontbuffer tracking fanout layer for power-saving/display-coherency features. Important symbols: `frontbuffer_flush()`, `intel_frontbuffer_flip()`, `__intel_frontbuffer_invalidate()`, `__intel_frontbuffer_flush()`, queued flush work, and `intel_frontbuffer_track()`. Dependencies/integration: coordinates PSR, DRRS, FBC, TD, and parent frontbuffer hooks using `display->fb_tracking.busy_bits`; risk is mostly correctness around busy-bit races and origin-specific semantics (`ORIGIN_CS`, `ORIGIN_FLIP`, `ORIGIN_DIRTYFB`).

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_frontbuffer.h`
Defines frontbuffer object shape, operation-origin enum, bit layout per pipe/plane, and inline wrappers for invalidate/flush. Important symbols: `INTEL_FRONTBUFFER()`, `INTEL_FRONTBUFFER_ALL_MASK()`, `struct intel_frontbuffer`, and the atomic-bit based tracking model. Study note: this is the conceptual glue between GEM objects and display-side cache/refresh invalidation.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_global_state.c`
Generic atomic-global-state framework for display-wide objects that are not per-CRTC/plane. Important symbols: `intel_global_obj`, `intel_global_state`, internal `intel_global_commit`, state duplication/acquire/swap/clear helpers, serialization, dependency waiting, and commit completion signaling. Dependencies/integration: layered on top of `intel_atomic_state`, krefs, completions, and modeset locks; risks are subtle lifetime/ownership transitions, requirement to hold or acquire all CRTC locks for write serialization, and 10-second dependency timeouts.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_global_state.h`
Type and API declarations for the atomic global-state subsystem. Important configuration: object vtable (`atomic_duplicate_state`/`atomic_destroy_state`), state flags (`changed`, `serialized`), and the public swap/lock/commit functions. Integration role: intended for shared display resources needing atomic commit ordering beyond per-CRTC state.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus.c`
Full Intel GMBUS/I2C transport implementation with MMIO transfers, GPIO bit-banging fallback, per-platform pin maps, and HDCP AKSV output support. Important symbols: `struct intel_gmbus`, pin tables, GPIO helpers, `do_gmbus_xfer()`, chunked read/write paths, indexed transfers, `intel_gmbus_setup()`, and `intel_gmbus_force_bit()`. Dependencies/integration: uses runtime power, interrupt wakeups, display clock-gating WAs, Linux I2C core, and parent IRQ state; major risks are NAK/timeout recovery, burst-read quirks, per-platform valid-pin differences, and WA-driven GPIO mask-bit preservation on newer hardware.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus.h`
Public GMBUS API and pin-number constants across platform families. Important symbols: `GMBUS_PIN_*`, setup/teardown/get-adapter, force-bit controls, reset, IRQ handler, and AKSV output helper. Study note: pin numbering is architecture-specific, so callers should validate via `intel_gmbus_is_valid_pin()`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus_regs.h`
Register and bit definitions for GPIO and GMBUS0-5. Important configuration points: GPIO direction/value bits, GMBUS rate selection, command cycle encodings, byte-count limits (`256` vs `511` on Gen9+), status flags, and `GMBUS_2BYTE_INDEX_EN`. Integration role: used by both hardware-transfer and bit-banging paths; risks lie in mixing display MMIO bases across GMCH/PCH/VLV families.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gvt_api.c`
Tiny exported ABI surface for GVT consumers to query display MMIO offsets and pipe validity from an `intel_display`. Important symbols: exported namespace functions for pipe/transcoder/cursor offsets, display MMIO base, and `intel_display_device_pipe_valid()`. Integration role: wraps internal macros into stable exported helpers; risk is low, but the behavior is entirely tied to runtime display-info masks/macros.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gvt_api.h`
Header for the GVT-facing display helper exports. Important symbols: function declarations only, covering pipe/transcoder/cursor offsets, MMIO base, and pipe validity. Study note: this is ABI-facing infrastructure, so even seemingly trivial signature changes matter.
