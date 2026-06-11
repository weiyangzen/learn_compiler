## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

Partial view of an AMD DCE 12.0 register-offset header. This chunk is declarative only: it assigns MMIO register names to numeric offsets and tags each with `*_BASE_IDX 2`, plus `addressBlock` comments that group registers by hardware block and show per-instance base-address spacing. It is likely auto-generated hardware-description input for display/audio driver code rather than handwritten logic.

Important visible symbol groups:
- `mmDCRX_PHY_MACRO_CNTL_RESERVED16` through `...379`: a long reserved DCRX PHY macro range. These exist for address map completeness, but names indicate “do not use” unless another spec defines them.
- Audio transport/control:
  - `mmI2S0_*`, `mmI2S1_*`, `mmSPDIF0_*`, `mmSPDIF1_*`
  - CRC/test helpers such as `mmI2S0_CRC_TEST_CNTL`, `mmSPDIF1_CRC_TEST_DATA`, `mmCRC_I2S_CONT_REPEAT_NUM`
  - `mmAZF0STREAM{0..15}_AZALIA_STREAM_{INDEX,DATA}`
  - `mmAZF0ENDPOINT{0..7}_AZALIA_F0_CODEC_ENDPOINT_{INDEX,DATA}`
  - `mmAZF0INPUTENDPOINT{0..7}_AZALIA_F0_CODEC_INPUT_ENDPOINT_{INDEX,DATA}`
- Display pipe 0/1 blocks, with repeated per-pipe layouts:
  - `DCP{0,1}`: graphics surface addresses, pitches, CSC, gamut remap, cursor, LUT/regamma, CRC, XDMA/underflow, stereo, page-table controls.
  - `LB{0,1}`: line-buffer format, vline/vblank counters, keyer, urgency/buffer status.
  - `DCFE{0,1}`: clock/reset/memory-power/flush control.
  - `DMIF_PG{0,1}`: arbitration, urgency, stutter, DVMM status.
  - `SCL{0,1}`: scaler coefficient RAM, filter ratios/init, viewport, overscan.
  - `BLND{0,1}`: blender control and update/underflow.
  - `CRTC{0,1}`: timing, sync, counters, interrupt controls, CRC windows, stereo, GSL/DRR.
  - `FMT{0,1}`: clamp, bit depth, dither seeds, CRC, stereo/420 formatting.
- `DC_PERFMON3_*` and `DC_PERFMON4_*`: display performance monitor counter/control registers.
- Start of `DCP2_*`: shows the same replicated pipe pattern continuing, but the chunk cuts off mid-block.

Dependencies and integration role:
- This header depends on surrounding AMDGPU/DRM code to perform MMIO reads/writes using these offsets.
- It pairs conceptually with mask/shift headers for field-level programming; this file provides addresses only.
- The repeated `0x800` spacing between pipe instances (`DCP0` to `DCP1`, `LB0` to `LB1`, etc.) is a key integration clue: higher-level code can often derive per-pipe programming patterns from one template plus instance-specific offsets.

Risks visible from the chunk:
- The `RESERVED*` registers are hazardous if touched without silicon documentation.
- Address-only macros have no type/field safety; mixing similar blocks (`DCP0` vs `DCP1`, `CRTC0` vs `FMT0`) is easy.
- Many features require coordinated programming across paired registers, e.g. low/high surface addresses, LUT index/data, CRC control/data, or CSC coefficient sets.
- Because this is a partial chunk, any conclusion about full block coverage or file structure beyond `DCP2` would be speculative.

Study notes:
- Treat this file as the register map backbone for DCE 12 display/audio programming.
- The fastest way to learn it is by block family: audio/Azalia, DCP, LB, DCFE, DMIF, SCL, BLND, CRTC, FMT.
- Repetition across instances is intentional; compare `DCP0_*` and `DCP1_*` to understand per-pipe symmetry.
- For actual behavior, look next for companion field-definition headers and call sites that write `mmDCP*`, `mmCRTC*`, and `mmAZF*` registers.
