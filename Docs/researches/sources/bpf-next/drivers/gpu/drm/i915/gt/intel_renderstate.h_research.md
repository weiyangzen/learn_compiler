# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_renderstate.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_renderstate.h`
- Purpose: render-state rodata definitions and runtime object API.
- Important symbols/configuration: `struct intel_renderstate_rodata`, `RO_RENDERSTATE` helper macro, externs for gen6-9 null-state blobs, `struct intel_renderstate`, and init/emit/fini prototypes.
- Dependencies/integration: bridges generated rodata blobs and runtime submission code.
- Risks/study notes: the rodata contract is simple but rigid: reloc arrays and batch arrays must match what `render_state_setup()` expects.
