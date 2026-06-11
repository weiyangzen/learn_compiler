# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc.h`
Public FBC interface and enum namespace. Important symbols: `enum intel_fbc_id`, lifecycle hooks for init/cleanup/sanitize/update, frontbuffer invalidate/flush hooks, dirty-rect helpers, FIFO-underrun handling, and `intel_fbc_need_pixel_normalizer()` for FP16-capable formats. Integration role: this is the contract used by display atomic, frontbuffer, debugfs, and underrun code; study the call flow around `atomic_check -> update -> pre/post_update -> invalidate/flush`.
