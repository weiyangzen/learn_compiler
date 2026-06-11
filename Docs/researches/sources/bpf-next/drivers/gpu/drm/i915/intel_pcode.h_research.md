# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_pcode.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_pcode.h`
- Purpose: declaration header for PCODE mailbox helpers and exported display interface.
- Important symbols: `snb_pcode_read`, `snb_pcode_write_timeout`, macro `snb_pcode_write`, `skl_pcode_request`, `intel_pcode_init`, parameterized helpers, and `i915_display_pcode_interface`.
- Dependencies/configuration: lightweight, only basic types and forward declarations.
- Integration role: public contract for callers that need synchronous mailbox ops without touching implementation details.
- Risks: the write macro hardcodes a 1 ms timeout, so callers needing longer timeouts must use the full function.
- Study notes: the “snb” prefix persists even though later generations reuse the interface.
