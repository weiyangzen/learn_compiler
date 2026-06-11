# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_sideband.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_sideband.h`
Purpose: header of inline wrappers for IOSF sideband units such as BUNIT, CCK, CCU, DPIO, FLISDSI, NC, and PUNIT. Important symbols are the `*_get/read/write/put` helpers and the `I915`-guarded DPIO prototypes. Integration role is convenience and unit-selection centralization for display/PLL code; study note is that many “special” VLV/CHV control paths in this subset are actually sideband transactions, not plain MMIO.
