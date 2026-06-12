# Chunk Research: chunk_274aa82f684b_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`  
Line range: 34599-36983

## Scope Notes

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains only C preprocessor constants for memory-mapped display hardware registers: no functions, structs, enums, initializers, branches, or executable statements.

The requested range starts with the final mask for `DIG3_HDMI_GENERIC_PACKET_CONTROL0`, covers the rest of the `DIG3` HDMI/TMDS tail visible here, covers the `dce_dc_dio_dp3_dispdec` DisplayPort block, covers DCIO link/panel/backlight/GPIO control groups, and ends inside the `DC_GPIO_RXEN` mask list. Within the range there are 2180 `#define` lines: 1099 shift macros and 1081 mask macros. The imbalance is due to boundary cuts at the start and end of the requested line range.

## APIs And Register Field Constants

The exported API surface is the generated macro namespace for DCN 3.0.1 register fields. Consumers pair these constants with register address macros from `dcn_3_0_1_offset.h` and AMDGPU/DC register access helpers.

All normal field definitions follow the generated convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset used to encode or decode a field value.
- `REGISTER__FIELD_MASK` gives the already-positioned mask for that field inside the 32-bit register.

Major visible macro groups:

- `DIG3` HDMI and TMDS tail:
  - The chunk begins with `DIG3_HDMI_GENERIC_PACKET_CONTROL0__HDMI_GENERIC7_UPDATE_LOCK_DISABLE_MASK`, whose matching register comment and shifts are before this range.
  - `DIG3_HDMI_GENERIC_PACKET_CONTROL6` defines send, continuous-send, line-reference, and update-lock-disable controls for HDMI generic packets 8 through 14.
  - `DIG3_HDMI_GENERIC_PACKET_CONTROL5` defines immediate-send and immediate-send-pending fields for generic packets 0 through 14.
  - `DIG3_HDMI_GC` covers AVMUTE, continuous AVMUTE, default phase, packing phase, and packing phase override.
  - `DIG3_HDMI_GENERIC_PACKET_CONTROL1` through `CONTROL4`, plus `CONTROL7` through `CONTROL10`, provide per-packet line numbers and enable-double-buffer-pending mirrors.
  - `DIG3_HDMI_DB_CONTROL`, HDMI ACR value/status registers, `DIG3_AFMT_CNTL`, backend enable, lane enable, force-disable, and TMDS control/sync/DC-balancer fields complete the visible DIG3 tail.
- `DP3` DisplayPort block under `dce_dc_dio_dp3_dispdec`:
  - Link and stream setup fields appear in `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_MSA_COLORIMETRY`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_MSA_MISC`, and video timing/M/N registers.
  - DPHY and training fields appear in `DP3_DP_DPHY_INTERNAL_CTRL`, `DP3_DP_DPHY_CNTL`, training-pattern selection, symbol pattern registers, 8b/10b, PRBS, scrambler, CRC, MST CRC, fast-training, bit-swap, and HBR2 pattern control registers.
  - Secondary data/audio fields appear in `DP3_DP_SEC_CNTL`, `SEC_CNTL1` through `SEC_CNTL7`, `SEC_FRAMING1` through `SEC_FRAMING4`, audio N/M and readback registers, timestamp, packet count, and metadata transmission registers.
  - MST/MSO/DSC-related fields appear in MSE rate/update/SAT/link timing/status registers, `DP3_DP_MSO_CNTL`, `DP3_DP_MSO_CNTL1`, `DP3_DP_DSC_CNTL`, and `DP3_DP_DSC_BYTES_PER_PIXEL`.
  - ALPM and generic secondary packet groups appear in `DP3_DP_ALPM_CNTL`, `DP3_DP_GSP8_CNTL` through `GSP11_CNTL`, and `DP3_DP_GSP_EN_DB_STATUS`.
- DCIO display I/O block under `dce_dc_dcio_dcio_dispdec`:
  - `DC_GENERICA` and `DC_GENERICB` provide generic GPIO A/B data, mask, enable, and Y/output fields.
  - `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, and `DCIO_SOFT_RESET` describe clock, reference clock, write-command delay, pinstrap, and soft-reset controls.
  - `UNIPHYA` through `UNIPHYD` link and channel crossbar controls define link enable/mode, lane selection, muxing, and per-channel crossbar routing fields.
  - `PANEL_PWRSEQ0` and `PANEL_PWRSEQ1` groups define panel power sequencing controls, state, reference divider, delay registers, and lock status.
  - `BL_PWM0` and `BL_PWM1` groups define backlight PWM control, PWM period, group lock, and lock/update state.
  - `DCIO_GSL_GENLK_PAD_CNTL` and `DCIO_GSL_SWAPLOCK_PAD_CNTL` expose genlock and swaplock pad controls.
- DCIO chip/GPIO block under `dce_dc_dcio_dcio_chip_dispdec`:
  - `DC_GPIO_GENERIC_*` groups define masks, A/input readback, enable, and Y/output for generic GPIO pins and panel-related pins.
  - `DC_GPIO_DDC1` through `DC_GPIO_DDC4`, plus `DC_GPIO_DDCVGA`, define DDC clock/data mask, A, enable, and Y fields.
  - `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_PWRSEQ0_*`, and `DC_GPIO_PWRSEQ1_*` provide mask/A/enable/Y fields for genlock, hot-plug detect, and power-sequence pins.
  - `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_TX12_EN`, and `DC_GPIO_AUX_CTRL_0` through `AUX_CTRL_2` define drive strength, AUX/HPD/DDC analog control, spike filter, slew, bias, comparator, and transmit-enable fields.
  - The chunk ends inside `DC_GPIO_RXEN`, after the shifts and first six masks for generic GPIO receive-enable fields.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants at preprocessing and compilation time only.

The implied external control flow is:

1. Select a register address macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`, such as `mmDIG3_HDMI_GENERIC_PACKET_CONTROL6`, `mmDP3_DP_LINK_CNTL`, `mmUNIPHYA_LINK_CNTL`, `mmPANEL_PWRSEQ0_CNTL`, `mmDC_GPIO_GENERIC_MASK`, or `mmDC_GPIO_RXEN`.
2. Use AMDGPU/DC register helpers to read, write, poll, or read-modify-write the 32-bit MMIO register.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate status fields or encode command/configuration fields.
4. Rely on driver-side sequencing for packet scheduling, HDMI/AFMT updates, DP link training, secondary packet transmission, MST/MSO/DSC setup, panel power sequencing, backlight PWM updates, GPIO muxing, HPD/DDC/AUX configuration, and reset ordering.

The constants do not encode ordering requirements, access permissions, reset values, timeout policies, write-one-to-clear behavior, or legal enum values.

## State And Data Model

This chunk creates no C storage and mutates no software state. It describes hardware register state.

Important state shapes visible in the range:

- HDMI generic packet state is split across send, continuous-send, line-reference, line-number, immediate-send, pending, update-lock, and double-buffer-pending fields.
- HDMI general-control and ACR fields represent AVMUTE, packing/default phase, audio clock regeneration values, and ACR status readback.
- TMDS state includes backend enable, lane enables, control characters, sync patterns, control-bit generation, DC balancing, stereo sync selection, and force-disable bits.
- DP3 link state includes lane/link controls, stream enable/status, pixel format, MSA/VBID/misc fields, video timing/M/N values, FIFO/TU status, training-pattern controls, FEC/CRC/scrambler/PRBS controls, and fast-training status.
- DP3 secondary packet state includes audio packet timing, M/N readbacks, timestamp, packet send/update/active/pending bits, metadata transmission, generic secondary packet controls, and double-buffer status.
- MST/MSO/DSC state is represented by MSE SAT source/slot allocations, MSE rate/update/status registers, MSO stream controls, DSC enable/mode/slice/bytes-per-pixel fields, and metadata transport controls.
- DCIO state covers generic data pins, clock/reference controls, PHY link routing, channel crossbars, pinstraps, soft resets, genlock/swaplock pad controls, panel power sequencing, and backlight PWM generation.
- GPIO state is represented through the common mask/A/EN/Y register model: mask selects software ownership or override behavior, A reads pin input, EN controls output enable, and Y drives output values.
- AUX, DDC, and HPD analog/IO state includes pad strength, PHY AUX controls, spike filter enables/selects, fall slew, bias/current/resistance selection, comparator selection, TX enable, and RX enable.

Because masks are already shifted into register position, callers should use `__SHIFT` to pack field payloads and `*_MASK` to clear or isolate the positioned bits.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_0_1_sh_mask.h` for the file-level include guard, license, earlier generated definitions, and adjacent register groups split by the requested line range.

The direct register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`. Visible paired offsets include:

- `mmDIG3_HDMI_GENERIC_PACKET_CONTROL6` at `0x239b`, base index `2`.
- `mmDP3_DP_LINK_CNTL` at `0x2408`, base index `2`.
- `mmUNIPHYA_LINK_CNTL` at `0x286d`, base index `2`.
- `mmPANEL_PWRSEQ0_CNTL` at `0x2883`, base index `2`.
- `mmDC_GPIO_GENERIC_MASK` at `0x28c8`, base index `2`.
- `mmDC_GPIO_RXEN` at `0x2919`, base index `2`.

Repository include sites for this generated DCN 3.0.1 header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`

Operational semantics are supplied by the AMDGPU display stack and hardware specification, not by this header. Expected consumers use these constants with register helper macros and generated register lists for stream encoders, link encoders, GPIO, panel, DMUB, resource, and display power/link management paths.

## Risks And Edge Cases

- The line range is not self-contained at either boundary. It starts with a lone `DIG3_HDMI_GENERIC_PACKET_CONTROL0` mask whose comment, shifts, and earlier masks are before line 34599, and it ends before the remaining `DC_GPIO_RXEN` masks after line 36983.
- `*_MASK` constants are already positioned. Treating them as unshifted width masks, or shifting them again, will target incorrect bits.
- Many fields are status, pending, ACK, interrupt, reset, lock, or hardware handshaking bits rather than ordinary configuration bits. Blind read-modify-write updates can disturb latched state or clear/trigger hardware events.
- Packet controls for HDMI generic packets, DP secondary packets, metadata, and DSC-related transmission depend on video timing and double-buffer update state that is not documented in this header.
- DP3 link training, FEC, scrambler, CRC, PRBS, fast-training, MST/MSO, DSC, and ALPM fields are dense. Incorrect masks can compile cleanly while breaking link bring-up, stream timing, audio/metadata transport, or multi-stream allocation.
- GPIO mask/A/EN/Y fields are repeated across generic, DDC, HPD, genlock, and power-sequence pins. Prefix or instance mixups are compile-time invisible but can drive or sample the wrong physical pin.
- AUX/DDC/HPD analog-control fields expose slew, spike filtering, bias, resistance/current selection, comparator selection, RX, and TX controls. Bad values can cause connector detection, DDC, AUX, or HPD reliability problems.
- Panel power sequence, backlight PWM, group lock, and soft reset fields may have ordering and timing constraints. This mask header does not state those constraints.
- Constants use C long literals with an `L` suffix even though the hardware fields are 32-bit. Callers should preserve the driver register-helper width model.
- This file appears generated from hardware register metadata. Manual edits or deduplication across repeated register families carry high regression risk unless checked against the authoritative generated source.

## Unresolved Cross-Chunk References

- The complete `DIG3_HDMI_GENERIC_PACKET_CONTROL0` register group starts before line 34599. This chunk contains only the final `HDMI_GENERIC7_UPDATE_LOCK_DISABLE_MASK`.
- Earlier `DIG3` HDMI/AFMT groups before `DIG3_HDMI_GENERIC_PACKET_CONTROL6` are outside this chunk and are needed to understand generic packet indices 0 through 7 and preceding DIG3 packet payload registers.
- Later `DC_GPIO_RXEN` masks after line 36983 are outside this chunk. The visible shifts cover generic, sync, genlock, swaplock, HPD, BLON, DIGON, and ENA_BL receive-enable fields, but only generic A through F masks are present here.
- Register addresses and base indices live in `dcn_3_0_1_offset.h`, not in this shift/mask chunk.
- The file's include guard, license, and earlier/later DCN 3.0.1 generated register definitions are outside this requested slice.
- Actual behavior lives in AMDGPU/DC users of these macros, including DMUB DCN 3.0.1 code, DCN 3.0.1 resource construction, stream encoder/link encoder setup, DP link training, HDMI/DP packet programming, GPIO/HPD/DDC/AUX handling, panel power sequencing, backlight programming, and reset/power-management flows.
