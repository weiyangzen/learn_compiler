# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_lrc_reg.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_lrc_reg.h`
- Purpose: register-state indices and helper macros for writing PDP/PML4 entries and parsing execlists status-buffer metadata.
- Important symbols/configuration: `CTX_*` indices, `ASSIGN_CTX_PDP`, `ASSIGN_CTX_PML4`, indirect-context default offsets per generation, CSB sizes/masks, max context HW IDs.
- Dependencies/integration: consumed by `intel_lrc.c` when initializing logical context images and by execlists-related code elsewhere.
- Risks/study notes: these are positional indices into saved context arrays, not MMIO offsets; confusing the two would be catastrophic. The generation-specific context-ID limits are also hardware contract details.
