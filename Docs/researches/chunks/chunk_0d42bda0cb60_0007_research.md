# Chunk Research: chunk_0d42bda0cb60_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 15151-17568

## Scope

This chunk is a DCN 2.0.1 register field shift/mask header fragment. It contains preprocessor constants only; there are no functions, types, runtime branches, loops, or call sites. The exported API surface is the set of `#define` names consumed by AMDGPU DC register helpers to pack, mask, and decode MMIO register fields.

The slice starts in the middle of `OTG1_OTG_PIXEL_DATA_READBACK0`, continues through a large `OTG1` timing/status block, crosses several DIO address blocks, and ends inside `DIG0_TMDS_CTL2_3_GEN_CNTL` after defining shifts through `TMDS_CTL3_FB_SYNC_CONT`.

## APIs And Macro Families

- `OTG1_OTG_*` constants dominate the first part of the chunk. They describe OPP timing generator instance 1 fields for status readback, counters, stereo state, snapshots, interrupts, update locking, blank/black colors, vertical interrupt positions, CRC windows/data, static screen detection, 3D structure control, global sync lock, GSL, VUPDATE/VREADY/VSTARTUP, DRR, request control, and DSC start position.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, and `OPTC_CLOCK_CONTROL` appear under `dce_dc_optc_optc_misc_dispdec`. These expose source muxing and OPTC clock enable/gating/reset/status bits.
- `DC_I2C_*` and `DIO_*` appear under `dce_dc_dio_dout_i2c_dispdec`. They cover software/hardware I2C control, arbitration, interrupt state, DDC1/DDC2 speed and setup, transaction descriptors, data FIFOs, scratch registers, DIO memory power state/control, DIO clocks, HDMI RX status timer, and generic interrupt message/clear fields.
- `HPD0_DC_HPD_*` and `HPD1_DC_HPD_*` appear under their respective HPD address blocks. Each instance has interrupt status/control, HPD control, fast-train control, and toggle filter fields.
- `DP_AUX0_AUX_*` and `DP_AUX1_AUX_*` appear under DP AUX0/AUX1 address blocks. The two instances mirror each other: AUX control, SW control, arbitration, interrupt control, software and link-service status/data, DPHY TX/RX controls, and DPHY TX/RX status.
- `DIG0_*` appears under `dce_dc_dio_dig0_dispdec`. This includes front-end and back-end DIG controls, output CRC, clock/test/random pattern generation, FIFO status, HDMI packet/control/status fields, AFMT audio/infoframe/channel-status fields, DME control, and TMDS control fields.

Every register field generally has a pair:

- `REGISTER__FIELD__SHIFT` gives the bit offset.
- `REGISTER__FIELD_MASK` gives the bit mask as a long integer literal with `L` suffix.

## Control Flow

There is no executable control flow in this chunk. The effective compile-time flow is inclusion by C source or other headers, after which register helper macros can combine these constants with register address definitions from sibling headers. Runtime behavior is entirely in consumers that read/write MMIO registers using these symbols.

The visible ordering follows hardware address block order:

1. Continuation of `OTG1` field definitions.
2. OPTC misc display decode fields.
3. DIO I2C and shared DIO fields.
4. HPD0, then HPD1.
5. DP AUX0, then DP AUX1.
6. DIG0 display encoder fields, including HDMI/AFMT/TMDS.

## State Represented

- Timing generator state: vertical/horizontal blank/active/sync bits, current counters, frame counts, stereo eye/3D state, snapshot positions, interrupt enables/status/clear bits, update locks, global sync status, DRR average/last total, and DSC start position.
- Display output colors and CRC: blank/black color components, extended color bits, CRC enable/select/continuous mode, CRC window bounds, CRC result words, and CRC signature masks/control.
- Clock and power state: OTG and OPTC clock enable/gate/reset/busy fields, DIO clock gating, DIO memory power states and force/disable controls for I2C, DP, HDMI, AFMT, SYMCLK, and DPHY-related memories.
- Link sideband and hotplug state: HPD interrupt/status/filter fields, AUX transaction command/address/length/data fields, AUX arbitration, AUX interrupt enables/status, AUX timeout/retry/error/done status, and DPHY calibration/status fields.
- HDMI/audio packet state: HDMI deep color/packing/null/audio/ACR/VBI/infoframe/generic packet controls, ACR N/CTS values and status, AFMT audio packet control, audio infoframe fields, IEC 60958 channel status fields, audio CRC/ramp test fields, and AFMT FIFO/enable/change status.
- TMDS state: TMDS phase, control character enables, feedback select/delay, stereo sync selection, sync/DC-balance character patterns, control-bit output fields, DC balancer controls, and the beginning of control generator fields for TMDS CTL0-3.

## Dependencies

- This header fragment depends on the preprocessor only. It has no local includes in the inspected range and introduces no symbols requiring storage or linkage.
- Consumers need matching register address macros, likely from the corresponding `dcn_2_0_1_offset.h` or related generated ASIC register headers. These masks are not useful alone without the register offsets and the common read/modify/write helpers used by AMDGPU DC code.
- Naming is tightly coupled to generated AMD register naming conventions. Existing driver macros often construct field accessors from `reg`, `field`, `mask`, and `shift` symbol names, so spelling is part of the API.
- Instance-specific names (`OTG1`, `HPD0`, `HPD1`, `DP_AUX0`, `DP_AUX1`, `DIG0`) depend on sibling chunks for other hardware instances and for adjacent definitions that are split by this chunk boundary.

## Risks

- The chunk begins at line 15151 with only `OTG1_OTG_PIXEL_DATA_READBACK0__OTG_PIXEL_DATA_GREEN_Y_MASK`; the matching comment, blue field, and shift definitions for that register are in the previous chunk. Treating this chunk as standalone can make that register appear incomplete.
- The chunk ends at line 17568 partway through `DIG0_TMDS_CTL2_3_GEN_CNTL`. Masks for the visible shifts and later fields such as `TMDS_CTL3_PATTERN_OUT_EN` are expected in the next chunk. A merged report must reconcile this split register.
- All values are raw hardware ABI constants. Any edit to bit positions, masks, suffixes, or names can silently corrupt MMIO programming and break display bring-up, hotplug, AUX/I2C transactions, audio packets, or timing synchronization.
- Several status/control registers include clear/ack bits adjacent to status bits, such as OTG snapshot/range/GSL status, I2C interrupt status, HPD interrupt status, AUX status, HDMI/AFMT FIFO/change acknowledgements. Consumers must know which fields are write-one-to-clear or write-sensitive from hardware docs or driver usage; this header only exposes masks.
- The `DIG0_AFMT_VBI_PACKET_CONTROL` block has blank lines between related shift/mask definitions but no functional separation. Automated parsers that assume each comment block is contiguous nonblank macro text should handle this.
- Repeated instance blocks (`DP_AUX0`/`DP_AUX1`, `HPD0`/`HPD1`) are almost identical but must not be deduplicated mechanically in this generated header because symbol names encode hardware instance identity.

## Unresolved Cross-Chunk References

- Previous chunk: `OTG1_OTG_PIXEL_DATA_READBACK0` starts before line 15151. The report for this file should merge the partial green mask here with earlier shift/mask definitions for the same register.
- Previous chunks likely contain the start of the `OTG1` address block and earlier timing generator registers for OTG1, plus OTG0 or other instance families needed to compare instance consistency.
- Next chunk: `DIG0_TMDS_CTL2_3_GEN_CNTL` continues after line 17568. The visible shifts for CTL2/CTL3 require downstream masks and remaining fields to make the register definition complete.
- Next chunks likely continue the rest of `DIG0` TMDS/DIG definitions and may introduce additional DIG instances (`DIG1`, etc.) that mirror this block.
- Sibling offset/header files are needed to map these mask names to numeric register addresses and to determine which generated macros are included in field-list structures.
