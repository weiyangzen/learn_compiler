# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpt.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpt.c`
Implements DPT configuration and suspend/resume handling for display page-table backed framebuffers. `intel_dpt_configure()` toggles DPT disable bits differently on display ver 13 vs 14, while `intel_dpt_suspend()`/`resume()` iterate all framebuffers under `fb_lock` and forward to `intel_parent_dpt_*()` for `fb->dpt` objects. Integration is with framebuffer lifetime and system PM ordering; risk is strict sequencing dependence on GGTT suspend/resume and generation-specific register selection.
