# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt.c`
- Purpose: core GT lifecycle and topology orchestration for i915: early allocation, MMIO init, GGTT assignment, scratch/VM setup, hardware bring-up, suspend/remove/release, fault clearing, and multi-GT probe.
- Important symbols: `intel_gt_common_init_early()`, `intel_root_gt_init_early()`, `intel_gt_assign_ggtt()`, `intel_gt_init_mmio()`, `intel_gt_init_hw()`, `intel_gt_init()`, `intel_gt_probe_all()`, `intel_gt_tiles_init()`, `intel_gt_wait_for_idle()`, `intel_gt_clear_error_registers()`, `intel_gt_check_and_clear_faults()`, `intel_gt_bind_context_set_*()`. Several paths are generation- and GT-type-specific (`GT_MEDIA`, `GRAPHICS_VER*`, `MEDIA_VER*`).
- Dependencies/integration: ties together uncore/MMIO, GuC/uc, RPS/RC6, engines, timelines/requests, MCR, TLB, migrate, memory regions, GGTT/PPGTT, debugfs/sysfs, and reset/wedging state. `intel_gt_probe_all()` is the bridge from device-level GT definitions into actual per-tile/media GT objects.
- Risks/study notes: many error paths wedge the GT deliberately to simplify teardown; media GT shares GGTT with primary GT; scratch allocation falls back across LMEM/stolen/internal memory; fault handling varies sharply across gens and MCR-era hardware; suspend/unregister ordering is careful because GSC worker activity can race with wedging.
