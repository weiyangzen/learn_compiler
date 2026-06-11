# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vgpu.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vgpu.c`
- Purpose: Intel GVT-g guest support: detect vGPU environment, expose capabilities, notify display readiness, and balloon unavailable GGTT address space.
- Important symbols/config: `intel_vgpu_detect()`, `intel_vgpu_register()`, capability queries (`intel_vgpu_has_*`), ballooning helpers `intel_vgt_balloon()/deballoon()`, static `bl_info` reservation storage.
- Dependencies/integration: reads paravirtual interface data directly from PCI BAR space before normal uncore setup, then later uses uncore register access and GGTT reservation APIs.
- Risks: ballooning depends on hypervisor-provided ranges being valid relative to `ggtt->mappable_end` and total GGTT size; bad configuration yields reservation errors or address-space corruption. `bl_info` is global static state, so lifecycle assumptions are important.
- Study notes: the long documentation block explains the “address space ballooning” model clearly; this is the main conceptual value of the file.
