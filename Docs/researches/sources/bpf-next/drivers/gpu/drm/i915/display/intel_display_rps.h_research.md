# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rps.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rps.h`
- Purpose: declares the display-to-RPS integration surface: post-vblank boosting, interactive marking, and Ironlake IRQ hooks.
- Important details: this header is just the contract layer; real policy lives in `intel_display_rps.c` and in parent RPS callbacks. Study note: `intel_display_rps_mark_interactive()` mutates both hardware-facing policy and atomic-state bookkeeping.
