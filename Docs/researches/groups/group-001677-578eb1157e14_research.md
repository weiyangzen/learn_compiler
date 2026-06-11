## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt.c`
- Purpose: core GT lifecycle and topology orchestration for i915: early allocation, MMIO init, GGTT assignment, scratch/VM setup, hardware bring-up, suspend/remove/release, fault clearing, and multi-GT probe.
- Important symbols: `intel_gt_common_init_early()`, `intel_root_gt_init_early()`, `intel_gt_assign_ggtt()`, `intel_gt_init_mmio()`, `intel_gt_init_hw()`, `intel_gt_init()`, `intel_gt_probe_all()`, `intel_gt_tiles_init()`, `intel_gt_wait_for_idle()`, `intel_gt_clear_error_registers()`, `intel_gt_check_and_clear_faults()`, `intel_gt_bind_context_set_*()`. Several paths are generation- and GT-type-specific (`GT_MEDIA`, `GRAPHICS_VER*`, `MEDIA_VER*`).
- Dependencies/integration: ties together uncore/MMIO, GuC/uc, RPS/RC6, engines, timelines/requests, MCR, TLB, migrate, memory regions, GGTT/PPGTT, debugfs/sysfs, and reset/wedging state. `intel_gt_probe_all()` is the bridge from device-level GT definitions into actual per-tile/media GT objects.
- Risks/study notes: many error paths wedge the GT deliberately to simplify teardown; media GT shares GGTT with primary GT; scratch allocation falls back across LMEM/stolen/internal memory; fault handling varies sharply across gens and MCR-era hardware; suspend/unregister ordering is careful because GSC worker activity can race with wedging.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt.h`
- Purpose: public GT interface/header with helper macros, iteration macros, and lifecycle/function declarations.
- Important symbols: GT/IP matching macros `IS_GFX_GT_IP_RANGE`, `IS_MEDIA_GT_IP_RANGE`, `IS_*_STEP`; iterators `for_each_gt`, `for_each_engine`, `for_each_engine_masked`; status helpers `intel_gt_has_unrecoverable_error()`, `intel_gt_is_wedged()`, `intel_gt_scratch_offset()`.
- Dependencies/integration: imports GT/reset/engine type headers and exposes cross-subsystem entry points used by IRQ, PM, sysfs/debugfs, engine code, and uc code.
- Risks/study notes: macros encode hardware assumptions with `BUILD_BUG_ON_ZERO`; `intel_gt_is_wedged()` asserts consistency between terminal wedge bits and `I915_WEDGED`; iteration helpers assume sparse arrays with NULL holes.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.c`
- Purpose: reusable pool of GEM objects used as temporary/shadow GT buffers, with aging and asynchronous reclamation.
- Important symbols: `bucket_for_size()`, `intel_gt_get_buffer_pool()`, `intel_gt_buffer_pool_mark_used()`, `pool_retire()`, `pool_free_older_than()`, `intel_gt_flush_buffer_pool()`. Pool buckets are power-of-two-ish, capped into four lists.
- Dependencies/integration: relies on `i915_active` for lifetime/retirement, GEM object pin/unpin and shrinker visibility, GT unordered workqueue, and RCU-protected list reuse.
- Risks/study notes: nodes transition through active/inactive via `age == 0`; reclamation is opportunistic with `spin_trylock_irq`; callers must call `mark_used()` before `mark_active()` or `GEM_WARN_ON` fires; stale nodes can persist up to ~1s unless explicitly flushed.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.h`
- Purpose: small public API for borrowing, marking active, and releasing pooled GT buffers.
- Important symbols: `intel_gt_get_buffer_pool()`, `intel_gt_buffer_pool_mark_used()`, inline `intel_gt_buffer_pool_mark_active()`, inline `intel_gt_buffer_pool_put()`.
- Dependencies/integration: wraps `i915_active_add_request()` / `i915_active_release()` so request retirement drives object return to pool.
- Risks/study notes: API assumes object ownership/locking discipline from GEM layer; `mark_active()` implicitly depends on prior `mark_used()` pinning.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool_types.h`
- Purpose: data layout for buffer-pool state and nodes.
- Important symbols: `struct intel_gt_buffer_pool` with `lock`, `cache_list[4]`, delayed `work`; `struct intel_gt_buffer_pool_node` with `i915_active`, GEM object pointer, age/type/pinned flags, and union for pool/free/RCU chaining.
- Dependencies/integration: shared between implementation and GT type definitions.
- Risks/study notes: unioned fields make node state machine compact but easy to misuse; `u32 pinned` is effectively boolean.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_ccs_mode.c`
- Purpose: computes fixed CCS load-balancing mode register contents for DG2.
- Important symbols: `intel_gt_apply_ccs_mode()`, `CCS_MASK(gt)`, `XEHP_CCS_MODE_CSLICE()`, `gt->ccs.cslices`.
- Dependencies/integration: depends on engine availability masks and GT register bitfield macros from `intel_gt_regs.h`.
- Risks/study notes: returns `0` on non-DG2, so callers must know whether programming is meaningful; all enabled cslices are assigned to the first available CCS only, so this is a policy encoder rather than dynamic balancing logic.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_ccs_mode.h`
- Purpose: declaration header for CCS mode calculation.
- Important symbols: `intel_gt_apply_ccs_mode()`.
- Dependencies/integration: consumed by code that programs CCS-related GT registers.
- Risks/study notes: intentionally minimal; no policy detail lives here.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.c`
- Purpose: derives GT timestamp/reference clock frequency across generations and provides clock/PM interval conversion helpers.
- Important symbols: per-gen readers `gen11_read_clock_frequency()`, `gen9_read_clock_frequency()`, `gen6_*`, `gen5_*`, `g4x_*`, `gen4_*`; public helpers `intel_gt_init_clock_frequency()`, `intel_gt_clock_interval_to_ns()`, `intel_gt_ns_to_pm_interval()`.
- Dependencies/integration: reads uncore MMIO like `CTC_MODE`, `RPM_CONFIG0`, `GEN9_TIMESTAMP_OVERRIDE`; used by PM/RPS/timing-sensitive code and debug checking.
- Risks/study notes: generation-specific math is hardware-contract heavy; gen11 has special `CTX_TIMESTAMP` period handling; SNB `ns_to_pm_interval()` rounds to multiples of 25 as a hang workaround.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.h`
- Purpose: exported timing/frequency conversion interface.
- Important symbols: `intel_gt_init_clock_frequency()`, `intel_gt_check_clock_frequency()`, `intel_gt_*_interval_to_ns()`, `intel_gt_ns_to_*()`.
- Dependencies/integration: used by PM/RPS/telemetry code; debug checker is compiled out unless `CONFIG_DRM_I915_DEBUG_GEM`.
- Risks/study notes: conversion helpers assume `gt->clock_frequency` was initialized correctly first.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_debugfs.c`
- Purpose: registers GT-level debugfs nodes and implements reset/steering file behavior.
- Important symbols: `intel_gt_debugfs_reset_show/store()`, `steering_show()`, `intel_gt_debugfs_register()`, `intel_gt_debugfs_register_files()`.
- Dependencies/integration: hooks into GT error handling/reset path, MCR steering reporting, engine/PM/SSEU/uc debugfs registration, and DRM debugfs root.
- Risks/study notes: manual reset path waits for reset backoff clearance before injecting an error/reset; file creation is conditional via optional `eval` callbacks.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_debugfs.h`
- Purpose: debugfs support header with helper macros for seq-file based GT attributes.
- Important symbols: `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE`, `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE_WITH_SIZE`, `struct intel_gt_debugfs_file`.
- Dependencies/integration: simplifies GT-specific debugfs code across PM, engines, and steering views.
- Risks/study notes: macros hardwire `single_open`/`single_release` patterns; upper layers reuse reset helpers directly.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_defines.h`
- Purpose: tiny GT-wide constant header.
- Important symbols: `I915_MAX_GT 2`.
- Dependencies/integration: bounds GT arrays/iterators in visible code.
- Risks/study notes: this subset only supports at most two GT slots; callers assume fixed compile-time maximum.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_engines_debugfs.c`
- Purpose: debugfs exposure of per-engine dumps under each GT.
- Important symbols: `engines_show()`, `intel_gt_engines_debugfs_register()`.
- Dependencies/integration: iterates engines via `for_each_engine` and calls `intel_engine_dump()`.
- Risks/study notes: output quality depends entirely on engine dump implementation elsewhere.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_engines_debugfs.h`
- Purpose: declaration header for engine debugfs registration.
- Important symbols: `intel_gt_engines_debugfs_register()`.
- Dependencies/integration: called from aggregate GT debugfs setup.
- Risks/study notes: none beyond standard debugfs lifetime assumptions.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_irq.c`
- Purpose: GT interrupt dispatch/reset/postinstall logic across generations 5, 6, 8, and 11+, including engine-class routing, GuC/GSC/PXP/RPS handling, and media-GT steering.
- Important symbols: `gen11_gt_irq_handler()`, `gen11_gt_bank_handler()`, `gen11_gt_identity_handler()`, `pick_gt()`, `gen8_gt_irq_handler()`, `gen6_gt_irq_handler()`, `gen5_gt_irq_handler()`, plus corresponding `*_reset()` and `*_postinstall()`.
- Dependencies/integration: sits between raw uncore registers and engine IRQ callbacks; integrates uc/GSC proxy, PXP, RPS, media GT split, and interrupt mask/enable programming.
- Risks/study notes: gen11+ uses identity registers with timeout-based validity polling; media and standalone GSC routing makes `pick_gt()` important; reset/postinstall code must match exact engine presence bits or interrupts can be lost/misrouted.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_irq.h`
- Purpose: declarations and small helpers for GT IRQ support.
- Important symbols: `GEN8_GT_IRQS`, `intel_engine_cs_irq()`, `intel_engine_set_irq_handler()`, plus generation-specific handler/reset/postinstall declarations.
- Dependencies/integration: used by engine init and higher-level IRQ plumbing.
- Risks/study notes: `intel_engine_set_irq_handler()` uses `smp_store_mb()` because engines can see live interrupts during setup.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_mcr.c`
- Purpose: MCR (multicast/replicated register) support: steering-table initialization, lock/semaphore handling, steered read/write helpers, non-terminated target selection, debug reporting, and MCR-aware waiting.
- Important symbols: `intel_gt_mcr_init()`, `intel_gt_mcr_lock/unlock()`, `intel_gt_mcr_read()`, `intel_gt_mcr_read_any()`, `intel_gt_mcr_unicast_write()`, `intel_gt_mcr_multicast_write()`, `intel_gt_mcr_multicast_rmw()`, `intel_gt_mcr_get_nonterminated_steering()`, `intel_gt_mcr_wait_for_reg()`.
- Dependencies/integration: deeply tied to GT topology (`sseu`, l3/mslice masks), uncore forcewake, hardware semaphore registers on MTL+, and register-range tables per platform/steering type.
- Risks/study notes: explicit steering is required to avoid terminated accesses to fused-off/power-gated instances; lock ordering is documented (`mcr_lock` before `uncore->lock`); MTL+ introduces hardware semaphore plus forcewake workaround; this file is central to any safe access of MCR-defined registers.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_mcr.h`
- Purpose: public MCR API and steering iteration helpers.
- Important symbols: declarations above plus macros `_HAS_SS` and `for_each_ss_steering`.
- Dependencies/integration: consumed by workaround, fault, debugfs, and topology-sensitive code.
- Risks/study notes: DSS/subslice steering differs pre/post Xe_HP (`IP_VER(12,55)`), so the helper macro encodes a subtle topology/steering distinction.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm.c`
- Purpose: GT runtime PM, suspend/resume, park/unpark, awake-time accounting, and post-suspend sanitization/reset orchestration.
- Important symbols: `intel_gt_pm_init_early()`, `intel_gt_pm_init()`, `__gt_unpark()`, `__gt_park()`, `gt_sanitize()`, `intel_gt_resume()`, `intel_gt_suspend_prepare()`, `intel_gt_suspend_late()`, `intel_gt_runtime_suspend/resume()`, `intel_gt_get_awake_time()`.
- Dependencies/integration: coordinates display power domain, wakeref core, RC6/RPS/LLC, uc reset/suspend/resume, engine resume/reset hooks, runtime PM, request retirement, and MCR semaphore sanitization.
- Risks/study notes: suspend path differentiates s2idle from deeper suspend states; `user_wakeref` is explicitly rebased across suspend/resume; resume always reinitializes HW before replaying work; wedged state may be cleared on resume if hardware reset likely occurred.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm.h`
- Purpose: inline wakeref-centric PM API for GTs plus suspend/resume declarations.
- Important symbols: `intel_gt_pm_is_awake()`, `intel_gt_pm_get/put()`, `intel_gt_pm_get_if_awake()`, `with_intel_gt_pm`, `with_intel_gt_pm_if_awake`, `intel_gt_pm_wait_for_idle()`, `is_mock_gt()`.
- Dependencies/integration: wraps generic `intel_wakeref` with GT-specific naming and tracking.
- Risks/study notes: async put helper is exposed for “if awake” patterns; selftest-only mock GT detection relies on `gt->awake` sentinel.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.c`
- Purpose: debugfs views and control hooks for GT PM state, forcewake, RC6/RPS/frequency telemetry, LLC data, and perf-limit reasons.
- Important symbols: `intel_gt_pm_debugfs_forcewake_user_open/release()`, `fw_domains_show()`, `drpc_show()` with `vlv/gen6/ilk/mtl` backends, `intel_gt_pm_frequency_dump()`, `rps_boost_show()`, `perf_limit_reasons_*()`.
- Dependencies/integration: reads uncore/PCODE/IOSF-SB registers, uses RC6/RPS helpers, runtime PM, and GT perf-limit register selector from `intel_gt.c`.
- Risks/study notes: many files are conditional on generation or SLPC usage; `forcewake_user` directly influences PM state and uncore user forcewake accounting, so it is an invasive debug interface.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.h`
- Purpose: declaration header for GT PM debugfs registration and reusable helper entry points.
- Important symbols: `intel_gt_pm_debugfs_register()`, `intel_gt_pm_frequency_dump()`, `intel_gt_pm_debugfs_forcewake_user_open/release()`.
- Dependencies/integration: used by upper-level non-GT interfaces and GT debugfs aggregator.
- Risks/study notes: exposes debugfs user-forcewake helpers beyond this file.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.c`
- Purpose: PM interrupt mask/enable programming for gen6+ GT PM events.
- Important symbols: `gen6_gt_pm_unmask_irq()`, `gen6_gt_pm_mask_irq()`, `gen6_gt_pm_enable_irq()`, `gen6_gt_pm_disable_irq()`, `gen6_gt_pm_reset_iir()`, internal `write_pm_imr()` / `write_pm_ier()`.
- Dependencies/integration: programs different registers for gen6, gen8, and gen11+ layouts while maintaining `gt->pm_imr` and `gt->pm_ier` shadow state under `irq_lock`.
- Risks/study notes: gen11 PM interrupts live in upper register halfwords, so shifting is easy to get wrong; reset writes IIR twice then posts a read.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.h`
- Purpose: declarations for GT PM IRQ helpers.
- Important symbols: `gen6_gt_pm_*` APIs.
- Dependencies/integration: used by RPS/PM control logic.
- Risks/study notes: despite `gen6` prefix, helpers abstract multiple later register layouts too.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_print.h`
- Purpose: GT-scoped logging macros that prefix messages with `GT%u`.
- Important symbols: `gt_err`, `gt_warn`, `gt_dbg`, `gt_probe_error`, `gt_WARN*`, rate-limited variants.
- Dependencies/integration: wraps DRM logging APIs and uses `gt->info.id`/`gt->i915->drm`.
- Risks/study notes: `gt_probe_error()` currently aliases `gt_err()` only; macros centralize GT identity in logs.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_regs.h`
- Purpose: GT register and bitfield catalog for a very large span of hardware generations, including MCR/non-MCR register definitions, PM/RPS, RC6, fault, IRQ, CCS, fuse, and media-GT offsets.
- Important symbols: too many to enumerate; visible high-value groups include MCR selectors (`GEN8_MCR_SELECTOR`, `MTL_MCR_SELECTOR`), fault regs (`GEN8/12/XEHP_RING_FAULT_REG`), PM/RPS regs (`GEN6_RP*`, `GEN6_PM*`), interrupt regs (`GEN11_GT_INTR_*`), GT topology/fuse regs, and `MTL_MEDIA_GSI_BASE`.
- Dependencies/integration: foundational for nearly every GT source file in this subset; mixes `_MMIO` and `MCR_REG` forms to signal steering semantics.
- Risks/study notes: correctness depends on using the right accessor path for MCR vs plain MMIO; register aliases and generation overlaps are common; this file encodes many workaround-related bits and ABI-visible hardware contracts.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_requests.c`
- Purpose: request/timeline retirement machinery, engine retire work, periodic GT retirement work, and watchdog timeout handling.
- Important symbols: `intel_gt_retire_requests_timeout()`, `intel_engine_add_retire()`, `engine_retire()`, `flush_submission()`, `intel_gt_init_requests()`, `intel_gt_unpark_requests()`, `intel_gt_watchdog_work()`.
- Dependencies/integration: integrates timelines, fences, engine submission flush hooks, GT PM awake state, unordered workqueue, and request cancelation on watchdog expiry.
- Risks/study notes: retirement is best-effort under heavy locking contention; timeline pin/unpin via `active_count` plus deferred free is subtle; watchdog cancels incomplete requests after logging fence/timeline identifiers.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_requests.h`
- Purpose: declarations for request retirement/watchdog support.
- Important symbols: `intel_gt_retire_requests_timeout()`, inline `intel_gt_retire_requests()`, engine retire init/add/fini, GT request lifecycle helpers.
- Dependencies/integration: imported by PM, init, and engine code.
- Risks/study notes: zero-timeout retire is intentionally non-blocking.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs.c`
- Purpose: creates GT kobjects and base sysfs structure, including `id` and `.defaults`, while preserving legacy placement for GT0 attributes.
- Important symbols: `is_object_gt()`, `intel_gt_sysfs_get_drvdata()`, `intel_gt_sysfs_register()`, `intel_gt_sysfs_unregister()`, `attr_id`, `kobj_gt_type`.
- Dependencies/integration: bridges DRM minor/device kobjects with GT-specific kobjects and delegates PM-related sysfs population to `intel_gt_sysfs_pm_init()`.
- Risks/study notes: attribute dispatch must distinguish parent-device vs `gtN/` object to recover correct private data; GT0 duplicates legacy parent-level PM attributes for ABI compatibility.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs.h`
- Purpose: declarations and small helpers for GT sysfs support.
- Important symbols: `is_object_gt()`, `kobj_to_gt()`, `intel_gt_sysfs_get_drvdata()`, register/unregister declarations.
- Dependencies/integration: used throughout sysfs PM code to route object ownership.
- Risks/study notes: `kobj_to_gt()` assumes `struct intel_gt` embeds `sysfs_gt`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.c`
- Purpose: implements GT sysfs PM, RC6, RPS, throttle-reason, SLPC, media-ratio, and default-value attributes for both legacy device-level and modern `gtN/` layouts.
- Important symbols: large macro layer for dual kobject/device attrs; RC6 residency readers; RPS freq getters/setters; threshold attrs; `slpc_ignore_eff_freq`, `slpc_power_profile`; throttle-reason bool attrs; media frequency factor and media RP0/RPn attrs; `intel_gt_sysfs_pm_init()`.
- Dependencies/integration: uses runtime PM, RC6/RPS helpers, GuC SLPC state, perf-limit registers, PCODE reads, GT defaults fields, and sysfs group/file creation APIs.
- Risks/study notes: this file is ABI-heavy; some parent-level attrs aggregate across GTs using min/max semantics, while GT-local attrs report per-GT values; write paths fan out to all GTs when invoked from legacy parent object; many attrs are conditional on `intel_uc_uses_guc_slpc()`, `HAS_RC6*`, or platform capabilities.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.h`
- Purpose: declaration header for GT PM sysfs initialization.
- Important symbols: `intel_gt_sysfs_pm_init()`.
- Dependencies/integration: called from GT sysfs registration for both parent and `gtN` kobjects.
- Risks/study notes: header name comment says `SYSFS_RC6_H`, which is just a stale trailer comment, not behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_types.h`
- Purpose: central GT data-model definition covering topology, PM, IRQ shadow state, engines, VM, requests/timelines, MCR steering, sysfs, defaults, and auxiliary subsystems.
- Important symbols: `struct intel_gt`, `struct intel_gt_definition`, enums `intel_steering_type`, `intel_submission_method`, `intel_gt_type`, scratch fields, `struct gt_defaults`, embedded `intel_gt_info`.
- Dependencies/integration: every GT module depends on this layout; embeds uc/gsc/wopcm, RC6/RPS/LLC, reset, wakeref, buffer pool, migrate, perf, GGTT link, and per-engine/class maps.
- Risks/study notes: this is the integration nexus; many fields have lifetime or locking contracts implied by other files (`irq_lock` pointer, `mcr_lock`, timeline locks, `awake`, `default_steering`, `engine_class` indexing). Understanding the struct layout is the fastest way to map subsystem ownership and GT state transitions.
