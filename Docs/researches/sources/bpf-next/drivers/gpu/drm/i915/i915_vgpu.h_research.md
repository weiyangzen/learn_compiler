# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vgpu.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vgpu.h`
- Purpose: public declarations for vGPU detection/capability/ballooning helpers.
- Important symbols/config: `intel_vgpu_detect()`, `intel_vgpu_active()`, capability queries, `intel_vgt_balloon()/deballoon()`.
- Dependencies/integration: used by probe and GGTT setup paths.
- Risks/study notes: thin interface header; semantics depend heavily on the implementation and paravirtual interface definitions elsewhere.
