# Research: sources/bpf-next/drivers/gpu/drm/i915/vlv_suspend.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/vlv_suspend.c`
Implements Valleyview/Cherryview S0ix save/restore sequencing. `vlv_s0ix_state` snapshots many GT/Gunit registers; `vlv_save_gunit_s0ix_state()` and `vlv_restore_gunit_s0ix_state()` transfer those registers while intentionally preserving wake/force-clock control bits; helper functions coordinate GT power-well status polling, forced graphics clock control, wake-allow toggling, and access-error checking; high-level entrypoints are `vlv_suspend_complete()`, `vlv_resume_prepare()`, `vlv_suspend_init()`, and cleanup. Dependencies are uncore register access, wait utilities, platform checks, trace hooks, and many VLV register definitions; integration role is platform-specific suspend/resume state retention. Risks: very hardware-specific register list, error recovery is best-effort, and comments explicitly frame the saved set as conservative black-box state rather than minimal principled state.
