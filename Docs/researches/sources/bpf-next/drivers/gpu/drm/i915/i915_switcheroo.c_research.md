# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_switcheroo.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_switcheroo.c`
- Purpose: vga_switcheroo integration for dual-GPU power switching.
- Important symbols/config: `i915_switcheroo_set_state()`, `i915_switcheroo_can_switch()`, static `i915_switcheroo_ops`, register/unregister helpers.
- Dependencies/integration: interacts with PCI power state, display-device presence checks, and driver suspend/resume switcheroo hooks.
- Risks: `open_count` access is intentionally racy per comment; switching is blocked only when no userspace opens are observed. Power-state transitions depend on display initialization already having completed.
- Study notes: this is narrow glue code; it does not implement switching policy, only the i915 client callbacks.
