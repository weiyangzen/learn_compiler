# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_lrc.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_lrc.h`
- Purpose: public LRC API plus key context-image constants and descriptor bit definitions.
- Important symbols/configuration: `LRC_PPHWSP_*`, `LRC_STATE_OFFSET`, scratch offsets, lifecycle APIs (`lrc_alloc`, `lrc_pin`, `lrc_update_regs`, `lrc_update_runtime`), descriptor enums/bitfields (`GEN8_CTX_*`, `GEN12_CTX_PRIORITY_*`), and DG2 predicate WA constants.
- Dependencies/integration: imports `intel_context.h` and priority-list types; callers use this during context creation, pinning, submission, and runtime tracking.
- Risks/study notes: constants here mirror hardware context-image layout; changes would ripple into batch programming and register save/restore assumptions.
