## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible region covers display I/O blocks for `DIG3`, `DP4`, `DIG4`, and audio formatter blocks `AFMT0` plus the beginning of `AFMT1`.

Important symbol pattern: each hardware field has paired macros like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These encode bit positions and masks for register programming. Examples include HDMI packet controls, DisplayPort stream controls, FIFO controls, TMDS controls, audio infoframes, CRC controls, ALPM controls, and MST/MSO slot allocation fields.

Major visible blocks:

- `DIG3_*`: HDMI/DIG backend fields for digital output 3, including HDMI metadata packets, ACR/audio/VBI/infoframe/generic packet controls, HDMI double-buffer control, AFMT clock control, backend enable/clock control, TMDS test/control patterns, and `DIG3_DIG_VERSION`.
- `DP4_*`: DisplayPort link/stream block for DP instance 4. Defines link training status, pixel format, MSA timing/colorimetry, stream enable/status, DPHY controls, CRC, fast training, secondary-data packet controls, MST/MSE slot allocation, MSO, DSC, ALPM, AUX-less ALPM, GSP8-GSP11 packet controls, and link/stream symbol counters.
- `DIG4_*`: digital output 4 frontend/backend and HDMI/TMDS controls. The fields closely mirror the visible `DIG3_*` HDMI/TMDS layout but are namespaced for DIG4.
- `AFMT0_*`: audio formatter 0 controls for ACP, VBI audio packet behavior, audio layout/channel enable, HDMI/DP audio infoframes, IEC 60958 channel status, audio CRC, ramp/test generation, AFMT status, audio packet control, source selection, and memory power state.
- `AFMT1_*`: begins the same audio formatter layout for instance 1, but the chunk cuts off mid-`AFMT1_AFMT_RAMP_CONTROL0`.

Dependencies are implicit: this header is intended to be consumed by AMD DRM display code that writes MMIO registers using these masks and shifts. No includes, types, functions, structs, or enums are visible in this chunk.

Integration role: this file acts as ABI-like hardware description data for the kernel driver. Higher-level register access helpers can combine values with `*_MASK` and `*_SHIFT` to set fields safely without hardcoding bit positions in driver logic. The instance prefixes (`DIG3`, `DP4`, `DIG4`, `AFMT0`, `AFMT1`) let shared display code target repeated hardware blocks.

Risks: the constants must exactly match silicon/register documentation. A wrong mask or shift can corrupt unrelated register fields, especially where packed fields share a 32-bit register. Names like `*_MASK_MASK` are awkward but intentional for fields whose name includes `MASK`; avoid “cleanup” renames. This appears generated or vendor-derived, so manual edits are high-risk and should be validated against the generator/source spec.

Study notes: read these macros by grouping around the `//REGISTER` comments. The suffix before `__` is the register, the middle token is the bitfield, and the suffix is either bit shift or mask. Treat this chunk as partial: it begins after earlier `DIG3` fields and ends before completing `AFMT1`.
