## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` (chunk `00003/00006`)

Purpose: this chunk is a dense register-offset map for DCN 2.1.0 display hardware blocks in AMD DRM. It defines symbolic MMIO addresses and `*_BASE_IDX` values for color-management, composition, output formatting, perf counters, ABM/backlight, DSC routing, and ODM input blocks. There is no executable logic here; the value is in giving stable names to hardware registers.

Important symbols/configuration:
- DPP color pipeline, instance 3: `mmCM3_CM_DGAM_*`, `mmCM3_CM_BLNDGAM_*`, `mmCM3_CM_SHAPER_*`, `mmCM3_CM_3DLUT_*`, plus `mmCM3_CM_MEM_PWR_*`, `mmCM3_CM_HDR_MULT_COEF`, `mmCM3_CM_COEF_FORMAT`. These cover degamma, blend gamma, shaper LUTs, 3D LUT programming, and memory power/debug controls.
- Perfmon blocks: `mmDC_PERFMON14_*`, `mmDC_PERFMON15_*`, `mmDC_PERFMON16_*` expose per-block counters/state for display performance monitoring.
- MPC/MPCC composition: repeated `mmMPCC[0-7]_*` groups define per-compositor selection, gain, background color, update-lock, stall, and status registers. Global MPC control appears in `mmMPC_*`, including CRC, pending/taken status, vupdate lock sets, output muxing, and denorm/clamp controls.
- MPCC output gamma: repeated `mmMPCC_OGAM[0-7]_*` groups mirror LUT/RAM A/RAM B programming for each MPCC output gamma block.
- MPC output CSC: `mmMPC_OUT[0-3]_CSC_*` plus `mmMPC_OUT_CSC_COEF_FORMAT` define output color-space conversion matrices.
- OPP/output pipeline blocks: repeated `mmFMT[0-5]_*`, `mmDPG[0-5]_*`, `mmOPPBUF[0-5]_*`, `mmOPP_PIPE[0-5]_*`, `mmOPP_PIPE_CRC[0-5]_*` cover formatter, test-pattern generator, output buffering, pipe control, and CRC capture.
- ABM/backlight: `mmBL1_PWM_*` and `mmDC_ABM1_*` provide adaptive backlight management, histogram/luma stats, thresholds, and PWM control.
- DSC forwarding: `mmDSCRM[0-5]_DSCRM_DSC_FORWARD_CONFIG`.
- ODM input routing: `mmODM[0-3]_OPTC_*` define input source, format, bpp, width, clock, and memory config.
- `*_BASE_IDX` is consistently `2` in this chunk; callers likely combine these constants with a shared register-base selection scheme.

Dependencies and integration role:
- This header is a low-level dependency of AMD display-driver code that performs register reads/writes; the names here are the bridge between higher-level pipeline programming and raw MMIO offsets.
- The `// addressBlock:` and `// base address:` comments show how registers are grouped by hardware IP block and instance. Repeated families with fixed strides (`MPCC0..7`, `FMT0..5`, `OGAM0..7`, `ODM0..3`) are especially important for code that indexes block instances.
- On its own, this file only gives offsets. Real register programming also needs field definitions/masks from companion headers and MMIO access helpers from surrounding driver code, which are not shown here.

Risks:
- Because this is pure address data, any wrong constant silently misprograms hardware; failures would appear as bad color output, broken routing/composition, CRC/perfmon errors, or display hangs rather than compile errors.
- The repeated instance patterns invite copy/paste/indexing mistakes. Study the stride regularity, but do not assume every block is perfectly uniform without checking the actual defines.
- LUT-related registers (`*_LUT_INDEX`, `*_LUT_DATA`, `*_WRITE_EN_MASK`, RAMA/RAMB region controls) are especially sensitive: mixing block/instance families would corrupt color pipeline state.
- `BASE_IDX` uniformity in this chunk should not be generalized to the whole file or other ASIC generations without verification.

Study notes:
- Read this chunk as a hardware map, not as API design. Group by block family first: DPP CM, MPC/MPCC, OPP, ODM, perfmon.
- The most structurally important repeated programming model here is LUT-based color processing: index/data registers plus RAMA/RAMB piecewise-region control.
- Instance numbering and address-block comments are the quickest way to correlate registers with pipeline stages: DPP color management feeds MPC composition, then MPCC OGAM / MPC CSC, then OPP formatter/output, then ODM routing.
- For later research, pair these offsets with the corresponding shift/mask header and with code that writes one representative family such as `CM_SHAPER`, `MPCC_CONTROL`, or `FMT_BIT_DEPTH_CONTROL`.
