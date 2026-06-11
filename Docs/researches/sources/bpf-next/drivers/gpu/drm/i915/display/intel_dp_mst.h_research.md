# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_mst.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_mst.h`
- Purpose: public MST interface for encoder init/cleanup, topology-state plumbing, bandwidth checks, and probe helpers.
- Important symbols/config:
  - APIs for active-stream queries, master/slave transcoder checks, atomic state addition/checks, and MTP TU config computation.
- Dependencies:
  - Forward declarations only plus `linux/types.h`.
- Integration role:
  - Narrow API layer used by DP core, atomic code, and test/tunnel code to interact with MST-specific functionality.
- Risks:
  - None visible here; complexity sits in the implementation.
- Study notes:
  - The presence of `intel_dp_mtp_tu_compute_config()` here shows MST bandwidth allocation is reused outside just MST file-local code.
