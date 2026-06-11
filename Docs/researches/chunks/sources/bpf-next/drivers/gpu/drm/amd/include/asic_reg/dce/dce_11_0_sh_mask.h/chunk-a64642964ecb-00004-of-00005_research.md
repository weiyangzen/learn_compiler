## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h` (chunk view)

This chunk is an auto-generated style register bitfield header for AMD DCE 11.0 display/audio hardware. It defines `*_MASK` and `*__SHIFT` macros for packing/unpacking MMIO register fields; there is no executable logic here, but it is part of the driver’s hardware programming ABI because register writes elsewhere depend on these exact constants.

**Purpose**
- Encodes per-register field layouts for multiple DCE IP blocks visible in this chunk: `UNIPHY*`, `DPG*`/`DPGV*`, `AZALIA*`, `BLND*`, `WB*`/`CNV*`, `DCFE*`/`DCFEV*`, `DC_HPD*`, `DISP_INTERRUPT_STATUS*`.
- Supports common driver bitfield operations such as clearing a field with `MASK`, shifting values by `__SHIFT`, and decoding register reads.

**Important symbols/configuration patterns**
- Naming convention is uniform: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- `UNIPHY_*` covers display PHY/PLL and test/calibration controls, including PLL enable/reset/refclk/divider fields and TMDS/DP analog calibration fields (`UNIPHY_PLL_CONTROL*`, `UNIPHY_TMDP_REG*`, `UNIPHY_REG_TEST_OUTPUT*`).
- `DPG_*` and `DPGV0/1_*` define display pipe arbitration, urgency, DPM, stutter, and NB P-state watermarks. These are power-management/performance-tuning knobs for display fetch pipelines.
- `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, stream descriptor, codec converter/pin, sink-info, CRC, and DTO macros cover the HD-audio controller plus HDMI/DP audio codec widgets. The chunk includes both controller-level HDA registers and codec verb-style parameter/control layouts for `F0` and `F2` function blocks, plus input/output endpoint variants.
- `BLND_*` exposes blender/global alpha/stereo/update/underflow state.
- `WB_*` and `CNV_*` expose writeback/capture, crop window, CSC matrices, CRC/test/debug, and input source select.
- `DCFE_*`/`DCFEV_*` define front-end clock gating, soft reset, memory power states, debug, and DMIF/video path memory control.
- `DC_HPD_*` and `DISP_INTERRUPT_STATUS*` define hotplug and interrupt status/control bitfields for display links, AUX, CRTC events, underflow, HPD RX, and related interrupts.

**Dependencies and integration role**
- This header depends conceptually on matching register address headers for DCE 11.0; by itself it only names field masks/shifts, not register offsets.
- It is consumed by lower-level DRM/AMDGPU display code that performs `RREG/WREG`-style MMIO access and needs exact bitfield constants for ASIC-specific programming.
- The repeated families (`F0` vs `F2`, input vs output, `DPGV0` vs `DPGV1`) show that higher-level code likely selects different register blocks or hardware instances while reusing the same bitfield-pack/unpack pattern.

**Risks**
- The file is mechanically repetitive and highly sensitive to copy/paste or generation errors; a single wrong mask/shift silently corrupts hardware programming.
- Many fields have nearly identical names across blocks and functions (`AUDIO_DESCRIPTOR*`, `MULTICHANNEL*`, `PIN_CONTROL*`), so cross-block confusion is a real maintenance risk.
- This chunk is only a partial view: it begins mid-definition and ends truncated in `DISP_INTERR...`, so local completeness cannot be assumed from the prompt.
- Macros assume fixed register widths and exact ASIC layout; reuse outside DCE 11.0 or against mismatched register-offset headers would be unsafe.

**Study notes**
- Read this file by block, not linearly: `UNIPHY` -> `DPG` -> `AZALIA/HDA` -> `BLND/WB/CNV` -> `DCFE/DCFEV` -> `HPD/interrupts`.
- Treat it as a hardware schema. The value is in identifying which subsystem owns a field, not in the macro bodies themselves.
- For code tracing, search for a register stem without the field suffix, then see how callers compose values with these `MASK`/`SHIFT` pairs.
- The dense `AZALIA` region is effectively a map of controller registers plus HDMI/DP codec widget verbs and capabilities; separating controller, converter, pin, and input-path groups makes it more tractable.
