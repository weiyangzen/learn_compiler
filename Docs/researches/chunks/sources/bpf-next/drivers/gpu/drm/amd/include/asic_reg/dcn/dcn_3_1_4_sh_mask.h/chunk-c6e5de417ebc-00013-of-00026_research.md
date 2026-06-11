## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

Partial generated-style hardware register mask header for AMD DCN 3.1.4 display blocks. This chunk contains only preprocessor constants: each register field has a `__SHIFT` bit position and a `_MASK` value, used by driver code to pack, unpack, and update memory-mapped display controller registers.

Purpose:
- Defines bitfield layouts for display color management, output pixel processing, timing generation, performance counters, CRC capture, dynamic refresh, DSC/ODM routing, and clock/update control.
- No functions, structs, or executable logic are present in this chunk; integration is through macro inclusion by AMDGPU display code.

Important symbols/configuration:
- `CM3_*`: color-management shaper RAM regions, 3D LUT mode/index/data, LUT output normalization/offset/scale, memory power control/status, test/debug access.
- `DC_PERFMON13_*` and `DC_PERFMON14_*`: performance counter control, counted value type, counter state, interrupt status/ack fields, high/low counter readback.
- `FMT0_*` through `FMT3_*`: formatter clamp bounds, dynamic expansion, pixel encoding/subsampling, truncation/dithering/FRC controls, random seed offsets, 4:2:0 memory power, 4:2:2 edge handling.
- `DPG0_*` through `DPG3_*`: display pattern generator enable/mode, ramp controls, active dimensions, color values, segment offsets, double-buffer status.
- `OPPBUF0_*` through `OPPBUF3_*`: output pixel processor buffer active width, segmentation, overlap, repetition, 3D dummy data, padded pixels.
- `OPP_PIPE0_*` through `OPP_PIPE3_*`: OPP pipe clock enable/status and digital bypass.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC3_*`: per-pipe CRC control, mask, and result fields.
- `DSCRM0_*` through `DSCRM3_*`: DSC forward enable/source/status fields.
- `ODM0_*` through `ODM3_*`: OPTC input global control, data source segment routing, DSC format/bytes-per-pixel, width, clock, memory selection, spare register.
- `OTG0_*` and beginning of `OTG1_*`: timing generator horizontal/vertical timing, sync, trigger, flow control, stereo, snapshot, interrupt, update-lock, CRC, static screen, 3D structure, global sync, GSL, DRR, DTO, DSC start position, and pipe update status fields.

Dependencies:
- Depends on consumers using the AMD register access conventions that combine `*_MASK` and `*__SHIFT` macros.
- The visible code assumes 32-bit register fields; masks use `L` suffix constants such as `0xFFFFFFFFL`, `0x80000000L`, and split 16-bit fields like low/high component pairs.
- Address offsets are not present in this chunk; this file provides masks/shifts only, likely paired with a register-offset header.

Integration role:
- Acts as ABI-like hardware description for the DCN 3.1.4 display engine. Driver logic can remain symbolic instead of hard-coding numeric bit positions.
- Repeated numbered blocks (`FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE_CRCn`, `ODMn`, `OTGn`) expose per-pipe/per-instance register layouts with identical field shapes.
- Critical for display mode programming, timing updates, CRC validation/debugging, power gating, and performance monitoring.

Risks:
- Any incorrect mask or shift can silently program the wrong hardware bits, causing display corruption, failed mode sets, bad power-state transitions, missed interrupts, or misleading diagnostics.
- Many fields share packed registers; callers must preserve unrelated bits during read-modify-write.
- Status/ack/clear fields are mixed with enable/config fields in several registers, so careless writes may clear interrupts or latch events unexpectedly.
- This chunk is truncated at `OTG1_OTG_TRIGA_CNTL__OTG_TRI`, so the visible file view ends mid-macro and cannot establish whether the actual source file is complete or valid.

Study notes:
- Treat this as generated hardware metadata, not hand-written algorithmic code.
- Learn the naming pattern: `BLOCK_REGISTER__FIELD__SHIFT` plus `BLOCK_REGISTER__FIELD_MASK`.
- For display debugging, map fields by subsystem: `FMT` handles output format/dither/clamp, `OTG` handles timing and interrupts, `ODM` handles segmented output/DSC routing, `OPP_PIPE_CRC` and `OTG_CRC` handle validation checksums, and `DC_PERFMON` handles counters.
- When using these macros, verify field width from the mask before assigning values; shifts alone do not enforce range.
