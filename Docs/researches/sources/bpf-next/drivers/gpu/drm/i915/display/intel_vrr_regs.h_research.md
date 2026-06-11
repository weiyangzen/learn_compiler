# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr_regs.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr_regs.h`
- Purpose: MMIO definitions for VRR/CMRR/transcoder push and DC-balance control/status registers.
- Important symbols/configuration: `TRANS_VRR_CTL`, `TRANS_VRR_VMAX/VMIN/FLIPLINE`, `TRANS_VRR_STATUS`, `TRANS_PUSH`, `TRANS_VRR_VSYNC`, `EMP_AS_SDP_TL`, `TRANS_CMRR_*`, and the DCB register families (`TRANS_VRR_DCB_*`, `PIPEDMC` consumers referenced from C code).
- Dependencies: uses `intel_display_reg_defs.h` helpers like `_MMIO_TRANS2`, `REG_FIELD_PREP`, and masks.
- Integration role: direct hardware contract for `intel_vrr.c`; especially important for packing guardband/pipeline-full, live-status polling, and adaptive-sync transport timing.
- Risks: macros mix display-version-generic names with platform-specific semantics; eg. `VRR_CTL_FLIP_LINE_EN` and guardband fields mean different programming models depending on generation.
- Study notes: `TRANS_VRR_CTL` is the anchor register. From there, map each bit to `trans_vrr_ctl()` and the enable/disable paths in `intel_vrr.c`.
