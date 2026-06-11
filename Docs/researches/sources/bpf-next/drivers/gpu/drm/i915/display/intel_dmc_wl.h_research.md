# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc_wl.h

Source group: `group-001656-b56168827c29`
Grouped report: `Docs/researches/groups/group-001656-b56168827c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc_wl.h`
- Purpose: declaration header for the DMC wakelock subsystem.
- Important symbols: `struct intel_dmc_wl` stores the spinlock-protected state (`enabled`, `taken`, `refcount`, cached `dc_state`, delayed release work). Public APIs cover init, enable/disable, work flushing, and register-aware or registerless get/put operations.
- Dependencies: pulls in `workqueue.h`, `refcount.h`, `linux/types.h`, and `i915_reg_defs.h` for `i915_reg_t`; only forward-declares `struct intel_display`.
- Integration role: this header gives display MMIO paths a small synchronization interface for asserting a DMC wakelock around accesses that might otherwise hit powered-down registers.
- Risks: comments make it explicit that `dc_state` is cached here to avoid mutex acquisition in atomic context; that means correctness depends on callers updating it only through the provided enable path and keeping it in sync with actual dynamic DC-state transitions.
- Study notes: read this together with `intel_dmc_wl.c`; the header alone already shows the intended ownership model: cheap reference-based API around a delayed hardware unlock.
