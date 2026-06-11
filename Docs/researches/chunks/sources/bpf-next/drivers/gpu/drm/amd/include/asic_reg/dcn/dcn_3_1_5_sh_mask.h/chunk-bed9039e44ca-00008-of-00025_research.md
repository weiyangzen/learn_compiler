## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `#define` constants for hardware register field shifts and masks, not executable logic. The visible slice starts mid-definition in `CM2` blend gamma RAMB region fields and ends mid-`CM3_CM_SHAPER_RAMB_*` block, so this is only a partial view.

Purpose: provide packed bitfield metadata for display pipeline MMIO/register programming. Each register field has a `__SHIFT` value and a corresponding `_MASK`, used by AMDGPU/DC display code to compose, extract, or update register values safely.

Important visible register groups:

- `CM2_CM_*`: color management block 2 fields for blend gamma, HDR multiplier, memory power control/status, dealpha, coefficient formats, shaper LUT, shaper RAMA/RAMB region layout, and 3D LUT programming.
- `DPP_TOP2_*`: DPP top-level control, soft reset, CRC values/control, and host read control for display pipe 2.
- `DC_PERFMON13_*`: display performance monitor counter controls, state, interrupt/status, high/low counter value registers.
- `CNVC_CFG3_*`: converter configuration for pipe 3: surface pixel format, format conversion, floating-point bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR3_*`: cursor 0 control and color/scale/bias fields.
- `DSCL3_*`: scaler coefficient RAM programming, scaler mode/tap control, filter ratios/init values, overscan, output sizes, line buffer controls, memory power controls, and output buffer controls.
- `CM3_CM_*`: color management block 3, mirroring much of `CM2`: post-CSC, gamut remap matrices, bias, gamma correction, blend gamma, shaper LUT/RAM programming, HDR multiplier, memory power, dealpha, and coefficient format.

Dependencies are implicit: this header is intended to be included by AMDGPU display driver code that knows the register addresses and uses these masks/shifts with register access helpers. No includes, types, functions, structs, or runtime dependencies are visible in this chunk.

Integration role: this is hardware ABI/binary-interface data. The constants encode exact bit positions for DCN display hardware registers. Higher-level driver code likely combines these with address headers and macros to write fields like LUT indices/data, CSC matrix coefficients, scaler ratios, power gating states, CRC controls, and perf counter configuration.

Risks:

- Any incorrect mask or shift can silently program the wrong hardware bits, causing display corruption, hangs, bad power state transitions, or invalid diagnostics.
- Many blocks are repetitive across RAMA/RAMB, regions `0_1` through `32_33`, and CM2/CM3; copy/generated drift is a real maintenance risk.
- Several fields share packed registers, so callers must preserve unrelated bits when updating a single field.
- LUT/RAM selectors and “current” status fields imply double-buffered or ping-pong hardware state; programming order matters, though the ordering rules are not visible here.
- The chunk is incomplete at both ends, so do not treat it as a complete inventory of the file.

Study notes: focus on naming structure. Prefixes identify pipeline/block instances (`CM2`, `DPP_TOP2`, `CNVC_CFG3`, `DSCL3`, `CM3`), middle names identify the register, and suffixes identify fields. `_MASK` values show field width; `__SHIFT` values show placement. The repeated region registers pack two regions per 32-bit word: lower region offset at bits `0..8`, segment count around bits `12..14`, upper region offset at bits `16..24`, and upper segment count around bits `28..30`.
