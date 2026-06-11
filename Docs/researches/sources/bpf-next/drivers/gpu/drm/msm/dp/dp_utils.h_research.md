# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_utils.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_utils.h`
- Purpose: declarations and bitfield definitions for SDP header packing.
- Important symbols/configuration: defines byte/parity bit positions and masks `HEADER_*_MASK` / `PARITY_*_MASK`; declares parity and pack helpers.
- Dependencies/integration: shared only where SDP headers must be assembled for DP generic packet registers.
- Risks: mask definitions are tightly coupled to the register packing expected by `dp_panel.c`.
- Study notes: read alongside `dp_utils.c`; it is purely format support, not transport logic.
