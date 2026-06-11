# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb.h`
Declares the public DSB API: prepare/build/finish/commit/wait plus helpers for writes, waits, chaining, and IRQ handling. `enum intel_dsb_id` exposes up to three engines, and the API surface makes DSB usage look like a write-command builder layered on atomic state timing decisions; study it together with the register definitions and CRTC commit flow.
