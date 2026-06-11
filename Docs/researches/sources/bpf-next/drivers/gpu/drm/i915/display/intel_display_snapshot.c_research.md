# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_snapshot.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_snapshot.c`
- Purpose: captures a lightweight diagnostic snapshot of display identity/runtime state plus IRQ and DMC sub-snapshots.
- Important details: `intel_display_snapshot_capture()` copies `DISPLAY_INFO()`, `DISPLAY_RUNTIME_INFO()`, and global display params, then attaches results from `intel_display_irq_snapshot_capture()` and `intel_dmc_snapshot_capture()`; `print()` dumps those pieces and `free()` releases them. Risks/study notes: allocation uses `GFP_ATOMIC`, so this is meant for constrained/debug contexts; the code tolerates `NULL` sub-snapshots and prints only what was captured.
