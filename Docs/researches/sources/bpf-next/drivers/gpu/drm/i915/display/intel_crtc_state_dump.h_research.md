# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc_state_dump.h

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc_state_dump.h`
- Purpose: public declarations for the CRTC-state dump helper and output-format name helper.
- Important symbols: `intel_crtc_state_dump()` and `intel_output_format_name()`.
- Dependencies: only forward declarations for `intel_crtc_state`, `intel_atomic_state`, and `enum intel_output_format`, keeping callers lightweight.
- Integration role: lets other display code emit standardized debug dumps without pulling in the large implementation unit.
- Risks: include guard comment ends with `__INTEL_CRTC_STATE_H__`, which does not match the actual guard name; harmless, but a small maintenance inconsistency.
- Study notes: this header confirms the dump facility is intentionally reusable outside the defining C file.
