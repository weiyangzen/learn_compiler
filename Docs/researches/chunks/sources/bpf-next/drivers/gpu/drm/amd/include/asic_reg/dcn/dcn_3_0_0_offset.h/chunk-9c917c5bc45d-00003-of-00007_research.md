## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is a generated register-offset table for DCN 3.0.0 display hardware. It contains only preprocessor macros, mapping symbolic MMIO register names to hex offsets plus a companion `_BASE_IDX` macro, and is organized by `addressBlock` comments that identify hardware sub-blocks and base addresses.

Purpose and structure:
- The file is an address map, not executable logic. Drivers use these constants to read/write display pipeline registers without hardcoding raw offsets.
- This slice covers the tail of `CM1`, then `DC_PERFMON13`, and large repeated register families for DPP instances `2` through `5`.
- Repetition is highly regular: each pipeline instance exposes the same functional blocks with a different numeric suffix and offset range.

Important symbols visible here:
- `mmDPP_TOP{2..5}_*`: top-level DPP controls, soft reset, CRC, host read.
- `mmCNVC_CFG{2..5}_*`: input format conversion / pre-processing registers, including pixel format, FP bias/scale, color keying, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, pre-realpha.
- `mmCNVC_CUR{2..5}_*`: cursor control/color/scale-bias registers.
- `mmDSCL{2..5}_*`: scaler and line-buffer programming, including tap RAM access, horizontal/vertical scale ratios, init values, overscan, recout size, MPC size, memory power control/status.
- `mmCM{2..5}_*`: color-management pipeline registers. Visible groups include post-CSC, gamut remap, gamma correction (`GAMCOR_*`), blend gamma (`BLNDGAM_*`), HDR multiplier, shaper LUTs, 3D LUT programming, and memory power control/status.
- `mmDC_PERFMON{13..16}_*`: per-pipeline performance monitor / counter control and sampled value registers.
- `_BASE_IDX` is consistently `2` in this chunk, suggesting a shared register-base indexing scheme used by consumers.

Dependencies and integration role:
- This header depends only on the C preprocessor in the visible chunk.
- Its real dependency is external: code that performs MMIO access and chooses the right macro per ASIC block/pipeline instance.
- The `addressBlock` comments and repeated naming scheme are the main integration contract: higher-level display code can select the correct DPP/CM/DSCL/CNVC register family by instance number.

Risks:
- Because this file is pure data, the main failure mode is wrong offsets or mismatched instance suffixes, which would silently program the wrong hardware block.
- The repetitive layout makes copy/paste or generation errors hard to spot in review.
- Similar names across `GAMCOR`, `BLNDGAM`, `SHAPER`, and `3DLUT` raise the risk of using the right register family with the wrong stage of the color pipeline.
- `_BASE_IDX` being constant here may hide assumptions; consumers must still pair the right base block with the right offset family.

Study notes:
- Read this as a hardware map grouped by display-pipe stage: `DPP_TOP -> CNVC_CFG/CUR -> DSCL -> CM -> PERFMON`.
- The suffix number is the key axis: same functional register set, different DPP instance.
- Within `CM*`, the chunk shows a full HDR/color pipeline progression: matrix transforms, gamma/blend gamma, shaper LUTs, then 3D LUTs.
- Since this is only a partial view, conclusions should be limited to naming, offset layout, and block repetition visible in the chunk.
