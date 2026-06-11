## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a register-offset catalogue for AMD DCE 12.0 display hardware. It contains only preprocessor constants: `mm*` macros naming MMIO registers and companion `*_BASE_IDX` macros, plus `// addressBlock:` and `// base address:` comments that group registers by hardware block. The content is ABI/tooling-relevant because these numeric offsets are the contract between the driver and the display engine MMIO layout.

Important visible symbol families:
- Pipe/display block 5 registers: `mmDCP5_*`, `mmLB5_*`, `mmDCFE5_*`, `mmDMIF_PG5_*`, `mmSCL5_*`, `mmBLND5_*`, `mmCRTC5_*`, `mmFMT5_*`. These cover front-end fetch/unpack, line buffer, scaler, blender, timing controller, formatter, and related memory/power/perf controls for one display pipeline.
- Video/underlay style blocks for instances 0 and 1: `mmUNP0_*` / `mmUNP1_*`, `mmLBV0_*` / `mmLBV1_*`, `mmSCLV0_*` / `mmSCLV1_*`, `mmCOL_MAN0_*` / `mmCOL_MAN1_*`, `mmDCFEV0_*` / `mmDCFEV1_*`, `mmDMIFV_PG0_*` / `mmDMIFV_PG1_*`, `mmBLNDV0_*` / `mmBLNDV1_*`, `mmCRTCV0_*` / `mmCRTCV1_*`. These expose luma/chroma surface addresses, scaling, CSC/gamma/gamut-remap state, memory power control, and video timing.
- Hotplug detect and link I/O blocks: `mmHPD0_*` through `mmHPD5_*`, `mmDP_AUX0_*` through `mmDP_AUX5_*`, `mmDIG0_*`, and the start of `mmDP0_*`. These define hotplug interrupt/control, DisplayPort AUX channel control/status, HDMI/audio/infoframe/TMDS/DIG frontend/backend, and DP main-link stream configuration.
- Performance monitor blocks: `mmDC_PERFMON8_*`, `mmDC_PERFMON11_*`, `mmDC_PERFMON12_*`, `mmDC_PERFMON2_*`, exposing counter control/state/value registers.

Configuration structure visible in the file:
- Each hardware block is annotated with a textual block name and a base address, but the macros themselves store the final register offset values such as `0x10d3` for `mmCRTC5_CRTC_H_TOTAL`.
- Nearly every register has `*_BASE_IDX 2`. In this file that looks like metadata for the register accessor layer rather than another offset.
- The numbering pattern is highly regular across instances. For example, `UNP0` and `UNP1`, or `CRTCV0` and `CRTCV1`, repeat the same logical register set at different offsets. That regularity is useful when studying instance replication.

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically it depends on companion code that performs MMIO register reads/writes using these numeric offsets.
- It is designed to be paired with per-register field-definition headers elsewhere in the ASIC register tree; this file alone provides addresses, not bitfield meanings.
- The visible comments and repeated naming scheme suggest it is generated from a hardware register database and then consumed by DRM/AMDGPU display code to program per-pipe timing, scaling, color, AUX, HPD, HDMI, and DP behavior.

Risks and maintenance concerns:
- No type safety: every register is a raw integer macro, so mixing blocks or instances is easy and would compile cleanly.
- Copy/pattern errors are hard to spot manually because many blocks differ only by instance number and offset stride.
- `*_BASE_IDX` is opaque in this chunk; misuse by accessor code would be subtle because the value is repeated uniformly.
- This is only a partial view of the file, so some register families are incomplete here, notably `mmDP0_*` which is truncated mid-block.

Study notes:
- Read the file by block, not linearly. The useful units are `DCP/LB/DCFE/DMIF/SCL/BLND/CRTC/FMT`, `UNP/LBV/SCLV/COL_MAN/DCFEV/DMIFV/BLNDV/CRTCV`, then `HPD`, `DP_AUX`, `DIG`, `DP`.
- For display-pipe bring-up, the most central groups in this chunk are `CRTC5_*`, `SCL5_*`, `FMT5_*`, `UNP*_*`, and `COL_MAN*_*`.
- For connector/link handling, focus on `HPD*`, `DP_AUX*`, `DIG0_*`, and `DP0_*`.
- Since this file has no behavioral code, useful next-step research would be locating where a few representative macros from each family are read/written in driver source.
