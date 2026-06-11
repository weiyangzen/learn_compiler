# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/display.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/display.h`
- Purpose: shared display-emulation data structures and helpers for GVT.
- Important symbols/config: `struct intel_vgpu_port`, `struct intel_vgpu_dpcd_data`, `struct intel_vgpu_vblank_timer`; port/EDID helper macros; EDID enum and resolution helpers; exported display emulation APIs.
- Dependencies/integration: consumed by `display.c` and likely by other GVT display/I2C/opregion paths.
- Risks/study notes: the header encodes a small fixed monitor model (`GVT_EDID_NUM == 2`, `DPCD_SIZE == 0x700`); `vrefresh_k` uses x1000 scaling for fractional refresh support.
