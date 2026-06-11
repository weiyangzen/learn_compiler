## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h` (partial chunk)

This chunk is a generated bitfield-definition header for AMD DCE 10.0 display hardware. It does not implement logic; it supplies `#define` constants of the form `REG__FIELD_MASK` and `REG__FIELD__SHIFT` so driver code can pack/unpack MMIO register fields reliably at compile time.

Important visible symbol groups:
- Large reserved-field blocks such as `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, and `DPHY_MACRO_CNTL_RESERVED*`, all exposing full-width `0xffffffff` masks. These indicate raw/undocumented or intentionally opaque register space.
- Graphics plane control: `GRPH_*` covers enablement, tiling/format (`GRPH_CONTROL`), surface addresses, pitch, update/flip state, interrupt status, compression, stereo sync, and XDMA underflow detection.
- Overlay plane control: `OVL_*` mirrors much of the graphics-plane surface/update machinery, including stereo-flip handling and scaler edge-pixel configuration.
- Color pipeline blocks: `INPUT_GAMMA_CONTROL`, `PRESCALE_*`, `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIX*`, `DENORM_CONTROL`, `OUT_CLAMP_CONTROL_*`, `DEGAMMA_CONTROL`, `GAMUT_REMAP_*`, `REGAMMA_*`, and `DC_LUT_*` define programmable color transforms, LUT formats, and piecewise-linear gamma tables.
- Cursor/display composition: `CUR_*`, `KEY_*`, `ALPHA_CONTROL`, and `DCP_SPATIAL_DITHER_CNTL` define cursor fetch/position/state, color keying, blending, and dithering.
- Digital output path: `DIG_FE_CNTL`, `DIG_BE_CNTL`, `TMDS_*`, `HDMI_*`, `AFMT_*`, `LVDS_*`, and `DIG_LANE_ENABLE` cover front-end/back-end muxing, TMDS/HDMI packetization, audio infoframes, ACR, random/test patterns, LVDS formatting, and lane enablement.
- Embedded microcontroller/control plane: `DMCU_*`, `MASTER_COMM_*`, `SLAVE_COMM_*`, and `DMCU_PERFMON_*` define reset/fw RAM access, host/uC interrupt routing, comm-port mailboxes, and a very large performance-monitor interrupt matrix.

Dependencies and integration role:
- These constants depend on companion register-address headers and the driver’s register-field helper macros/functions elsewhere in the AMD DRM stack; by themselves they only describe field layout, not register location.
- They are ABI-relevant at the hardware interface level: any code programming display planes, HDMI/TMDS output, LUTs, cursor state, or the DMCU must use these exact masks/shifts to avoid misprogramming MMIO registers.

Risks visible in this chunk:
- Many names end in patterns like `_MASK_MASK` or pair `*_OCCURRED`/`*_CLEAR` on the same bit, which is mechanically correct for hardware semantics but easy to misuse in hand-written code.
- The repeated `RESERVED*` full-width fields invite accidental raw writes; they should generally be treated as opaque unless a caller has hardware-specific knowledge.
- Address fields are split across low/high registers (`*_ADDRESS` plus `*_ADDRESS_HIGH`), so callers must assemble them carefully.
- This is only a partial chunk: field definitions are present, but register offsets, enums for field values, and any usage sites are not visible here.

Study notes:
- Read this header as a hardware schema, not an algorithmic file.
- The most useful way to study it is by subsystem: plane fetch (`GRPH_`/`OVL_`), color pipeline (`CSC`/`LUT`/`REGAMMA`), output transport (`DIG`/`TMDS`/`HDMI`/`AFMT`), then DMCU control.
- When tracing driver behavior, search for writes that combine these macros with register-offset headers; that is where the actual programming model appears.
