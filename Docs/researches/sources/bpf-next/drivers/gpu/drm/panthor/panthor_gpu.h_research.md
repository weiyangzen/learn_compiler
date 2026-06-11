# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_gpu.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gpu.h`
- Purpose: public GPU-block API and convenience macros for block power control.
- Important symbols: init/unplug/suspend/resume, L2 power helpers, cache flush, soft reset, power-change tracing toggles, plus `panthor_gpu_power_on/off` macros that assemble register arguments.
- Integration role: called from HW abstraction, power management, and reset code.
- Study notes: the macros encode the convention that register names are derived from block type tokens like `L2`.
