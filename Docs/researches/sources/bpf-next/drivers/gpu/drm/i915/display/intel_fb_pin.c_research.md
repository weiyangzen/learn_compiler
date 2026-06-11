# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb_pin.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb_pin.c`
Handles pinning framebuffer GEM objects either directly into GGTT or through DPT-backed page tables, and wires the result into plane state. `intel_fb_pin_to_ggtt()` manages RPM, WW locking, migration/pinning/fencing, while `intel_fb_pin_to_dpt()` binds the object into the DPT VM and `intel_plane_pin_fb()` chooses the path based on `intel_fb_uses_dpt()`, then computes `plane_state->surf`; unpin reverses both routes. Integration is with plane commit preparation and memory-placement constraints; risks are around migration races, WW deadlock handling, fence requirements on older gens, dual-VMA lifetime in DPT mode, and strict alignment/vtd-guard assumptions.
