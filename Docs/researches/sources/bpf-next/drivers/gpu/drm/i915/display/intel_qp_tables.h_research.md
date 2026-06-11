# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_qp_tables.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_qp_tables.h`
- Purpose: declares the two DSC QP lookup helpers.
- Important symbols/config: `intel_lookup_range_min_qp()` and `intel_lookup_range_max_qp()` take `bpc`, buffer index, bpp index, and `is_420`.
- Dependencies and integration: lightweight interface used by display compression code without exposing the large table data.
- Risks and study notes: the contract is implicit; valid index ranges live in the `.c` file and in DSC spec/model assumptions, not in this header.
