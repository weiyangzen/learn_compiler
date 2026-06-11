## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

Partial header chunk defining AMD DCN 3.2.0 display register offsets as C preprocessor macros. It contains no executable code, types, includes, or tests in the visible range. The file is register-map source: each `reg...` macro maps a named hardware register to a hex offset, paired with `reg..._BASE_IDX` selecting an address-space/base index.

Important visible register families:

- `HUBP2`, `HUBP3`: surface configuration, tiling, viewport, request sizing, hubp clock/control, MALL status.
- `HUBPREQ2`, `HUBPREQ3`: surface pitch/address/meta-address, flip control, VM/TTU/QoS, prefetch, vblank/flip/nominal timing parameters, cursor settings, status.
- `HUBPRET2`, `HUBPRET3`: return path control, memory power, read-line control/status, interrupts.
- `CURSOR0_2`, `CURSOR0_3`: cursor surface address, size, position, hotspot, stereo, memory power, DMDATA controls.
- `DPP0` through `DPP3`: repeated display pipe processor blocks:
  - `CNVC_CFG*`: pixel format, format control, FP bias/scale, color keying, pre-CSC matrices, degamma/realpha.
  - `CNVC_CUR*`: cursor color/control conversion registers.
  - `DSCL*`: scaler coefficient RAM, scale ratios/init values, overscan, recout/MPC size, line buffer, memory power.
  - `CM*`: color management, post-CSC, gamut remap, gamma correction LUT and RAM A/B region tables, HDR multiplier, memory power, debug.
  - `DPP_TOP*`: DPP control, reset, CRC, host read control.
- `MPC` / `MPCC0` through `MPCC3`: compositor plane selection, OPP routing, blending/gain/background, update lock, memory power/status.
- `MPC_CFG`: clock/reset/CRC, bypass background, pending status, vupdate lock sets, DWB mux.
- `MPCC_OGAM0`: output gamma LUT/RAM A/B region registers plus gamut remap coefficients; chunk ends at start of `MPCC_OGAM1`.

Dependencies are implicit: consumers need matching bitfield/mask headers and MMIO access helpers elsewhere. In this chunk, `*_BASE_IDX` is `2` for the DCN/DPP/HUBP-style blocks and `3` for MPC/MPCC blocks, so register access code must combine the offset with the correct base table.

Integration role: this header provides compile-time symbolic names for the AMD DRM display driver’s DCN 3.2.0 hardware programming paths. The repeated instance layout lets higher-level code address pipe-specific blocks by choosing `0`, `1`, `2`, or `3` suffixed macros.

Risks: these constants are hardware ABI. A wrong hex offset or base index can direct reads/writes to the wrong MMIO register. The chunk starts and ends mid-file, so surrounding guard macros, generated-file metadata, earlier/later instances, and related mask definitions are not visible. Apparent gaps in offsets should be treated as reserved or unavailable registers, not omissions to fill manually.

Study notes: read this as a generated register map, not hand-authored logic. The naming hierarchy encodes subsystem, instance, and register purpose: `regCM2_CM_GAMCOR_LUT_DATA` means color-management block for DPP instance 2, gamma-correction LUT data register. Repetition across instances is the main consistency signal; differences in base address comments and offset ranges identify physical block placement.
