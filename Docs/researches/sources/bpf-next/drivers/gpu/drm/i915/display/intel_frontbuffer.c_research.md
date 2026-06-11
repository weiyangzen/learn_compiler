# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_frontbuffer.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_frontbuffer.c`
Frontbuffer tracking fanout layer for power-saving/display-coherency features. Important symbols: `frontbuffer_flush()`, `intel_frontbuffer_flip()`, `__intel_frontbuffer_invalidate()`, `__intel_frontbuffer_flush()`, queued flush work, and `intel_frontbuffer_track()`. Dependencies/integration: coordinates PSR, DRRS, FBC, TD, and parent frontbuffer hooks using `display->fb_tracking.busy_bits`; risk is mostly correctness around busy-bit races and origin-specific semantics (`ORIGIN_CS`, `ORIGIN_FLIP`, `ORIGIN_DIRTYFB`).
