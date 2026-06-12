# Chunk Research: chunk_2fe43ca667d6_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 33221-35439

## Scope

This chunk is part of AMD DCN 3.5.1's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, storage definitions, runtime branches, or direct register accesses in this range.

The practical API surface is the macro namespace consumed by AMDGPU display code and register helper macros. The range begins inside the `AFMT4_AFMT_AUDIO_INFO1` mask list, covers most of the fourth display/audio/link instance families (`AFMT4`, `DME4`, `DIG4`, `DP4`), then moves into shared DCIO, UNIPHY, DC GPIO, HPD, DDC, power sequencing, pad-strength, and AUX-pad control fields. It ends inside `DC_GPIO_AUX_CTRL_2`.

## APIs And Register Macro Surface

The chunk exposes field constants for the audio formatter instance 4:

- `AFMT4_AFMT_AUDIO_INFO1`: tail masks for HDMI audio infoframe fields `LSV`, `DM_INH`, and `LFEPBL`; corresponding shifts are before this chunk.
- `AFMT4_AFMT_60958_0`, `_1`, and `_2`: IEC 60958 channel-status fields such as category/source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, valid L/R bits, and channels 2-7.
- `AFMT4_AFMT_AUDIO_CRC_CONTROL` and `AFMT4_AFMT_AUDIO_CRC_RESULT`: CRC enable/continuous/source/channel/count, done, and CRC result fields.
- `AFMT4_AFMT_RAMP_CONTROL0` through `3`: audio ramp max/min/increment/decrement counts, data sign, and test-channel disable fields.
- `AFMT4_AFMT_STATUS`, `AFMT4_AFMT_AUDIO_PACKET_CONTROL`, `AFMT4_AFMT_INFOFRAME_CONTROL0`, `AFMT4_AFMT_AUDIO_SRC_CONTROL`, and `AFMT4_AFMT_MEM_PWR`: audio enable/HBR/FIFO/change status, sample-send and acknowledgement controls, audio infoframe source/update, audio source selection, and AFMT memory power controls.

The metadata engine and digital encoder frontend/backend surface appears as:

- `DME4_DME_CONTROL` and `DME4_DME_MEMORY_CONTROL`: metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, and DME memory power force/disable/state/default low-power fields.
- `DIG4_DIG_FE_CNTL`, output CRC, clock/test/random pattern, FIFO control, version, AFMT control, and backend control macros.
- `DIG4_HDMI_*`: HDMI metadata packet, HDMI control/status, audio packet, ACR packet/status, VBI packet, infoframe control, generic packet controls 0-10, gamut/generic content (`GC`), data-island/debug (`DB`) controls, and fixed ACR N values for 32/44.1/48 kHz families.
- `DIG4_TMDS_*`: TMDS control, control-character patterns, feedback, stereo sync, sync character patterns, DC-balance controls, control-bit generators for lanes 0-3, and generated control counts.

The DisplayPort instance 4 surface includes link/video/DPHY/secondary-data/MST/MSO/ALPM definitions:

- Link and stream setup: `DP4_DP_LINK_CNTL`, `DP4_DP_PIXEL_FORMAT`, `DP4_DP_MSA_COLORIMETRY`, `DP4_DP_CONFIG`, `DP4_DP_VID_STREAM_CNTL`, `DP4_DP_STEER_FIFO`, `DP4_DP_MSA_MISC`, timing parameters, VBID/MSA-VBID, and video interrupt fields.
- DPHY controls: internal control, timing, training pattern, symbol fields, 8b/10b, PRBS, scrambling, CRC enable/control/result/MST status, fast training, BS/SR swap, HBR2 pattern, and HBR2 eye pattern fields.
- Secondary-data packet controls: `DP4_DP_SEC_CNTL`, `SEC_CNTL1` through `SEC_CNTL7`, secondary framing 1-4, audio M/N and readback fields, timestamp, packet control, and metadata transmission fields.
- MST/MSE/MSO controls: rate control/update, SAT0-2 configuration and status, SAT update, link timing, miscellaneous controls, MSO control registers, DSC control, and DB control.
- Low-power and replay-like fields: `DP4_DP_ALPM_CNTL`, `DP4_DP_GSP8_CNTL` through `GSP11_CNTL`, `DP4_DP_GSP_EN_DB_STATUS`, and `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`.

The shared DCIO/PHY/GPIO portion exposes:

- Generic DC and DCIO controls: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, write-command delay, pin straps, spare, intercept state, pattern generator, BL PWM frame-start display selection, genlock/swaplock pad controls, and `DCIO_SOFT_RESET`.
- UNIPHY link/channel routing: `UNIPHYA_LINK_CNTL`, `UNIPHYA_CHANNEL_XBAR_CNTL`, equivalent B/C link and xbar controls, and D/E channel xbar controls.
- DC GPIO groups: `DC_GPIO_GENERIC_*`, `DC_GPIO_DDC1_*` through `DDC5_*`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_GENLK_*`, and `DC_GPIO_HPD_*` mask/A/EN/Y registers for GPIO mask, output/input, output enable, and observed pin state.
- Panel/power/pad controls: `DC_GPIO_PWRSEQ0_EN`, `DC_GPIO_PWRSEQ1_EN`, `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `DC_GPIO_TX12_EN`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_0`, `DC_GPIO_AUX_CTRL_1`, and the beginning of `DC_GPIO_AUX_CTRL_2`.

## Control Flow

There is no executable control flow in the chunk. Compile-time consumers combine these constants with register offsets and helper macros to encode register read/modify/write operations, polling loops, interrupt masks, and field extraction.

The field names reveal the hardware sequencing controlled elsewhere:

- AFMT and HDMI audio code programs IEC 60958 channel status, audio infoframes, packet send/update controls, CRC/test-ramp controls, and acknowledges FIFO overflow or audio-enable changes.
- DME metadata programming selects a HUBP requestor, enables the metadata engine, manages double-buffer pending/taken state, and clears missed-transmission status.
- DIG/HDMI/TMDS paths configure encoder source selection, test patterns, FIFO thresholds, HDMI packet scheduling, ACR/audio/VBI/infoframe packets, data-island timing, and TMDS control characters.
- DP4 programming sets link/framing/video stream parameters, trains or tests the DPHY, controls scrambling/CRC, emits secondary-data/audio/MST packets, configures MSO/DSC, and manages ALPM/AUX-less low-power state.
- DCIO/GPIO users gate clocks, reset display blocks, route UNIPHY channels, drive or sample DDC/HPD/genlock/generic pins, configure pad strength/slew/spike filters, and select AUX/HPD pad behavior.

Actual ordering, locking, delays, polling conditions, and error recovery live in AMDGPU display implementation files outside this generated header.

## State

The chunk defines state as hardware register bit positions and masks. Important state classes include:

- Audio/AFMT state: IEC 60958 channel-status payload bits, audio packet send/test/update controls, CRC done/result, FIFO overflow, audio enable, AZ HBR enable, audio enable-change status, source selection, and memory power state.
- Metadata state: DME engine enablement, stream type, requestor ID, double-buffer pending/taken bits, missed-transmission state, and DME memory power state.
- Encoder/HDMI/TMDS state: source selection, bypass/stereo sync, CRC results, pattern generator settings, FIFO controls, HDMI packet schedules, generic packet enables/updates, ACR status, data-island counters, and TMDS symbol/control/DC-balance fields.
- DP link state: link enable/framing, pixel format, MSA/VBID/timing fields, DPHY training/scrambling/CRC/test states, fast-training status, secondary-data/audio/MST/MSO/DSC controls, GSP double-buffer status, and ALPM/AUX-less low-power state.
- DCIO and GPIO state: clock gates, soft reset bits, pin straps, intercept status, pattern generation, UNIPHY routing, generic/DDC/HPD/genlock output/input/output-enable/mask bits, power-sequencer routing, pad drive strength, AUX RX selection, slew/spike-filter/bias/resistance/comparator controls, and the initial HPD AUX-control fields.

## Dependencies

This header fragment depends only on the surrounding include guard and C preprocessor, but the constants are meaningful only with matching DCN 3.5.1 register address definitions and AMD display register helpers.

Key external dependencies include:

- The corresponding DCN 3.5.1 offset/address header for register addresses matching these mask/shift names.
- AMDGPU DC register access helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Higher-level register tables for DCN 3.5.1 resource, link encoder, audio, GPIO, AUX/DDC, HDMI, DP, and DMUB/DCN code paths.
- Hardware register specifications or generated register database inputs for semantic details not present in the macro names.

The repeated `AFMT4`, `DME4`, `DIG4`, and `DP4` prefixes imply instance-specific consumers for display link/encoder instance 4. The GPIO/DDC/HPD macros are shared DCIO symbols and depend on lane/pin numbering conventions used elsewhere.

## Risks

- This is generated-style register data. A wrong mask or shift compiles cleanly but can silently write the wrong hardware bit, fail to clear an interrupt, or corrupt adjacent field state.
- The chunk starts in the middle of `AFMT4_AFMT_AUDIO_INFO1`; standalone analysis misses the earlier fields and shifts for that register.
- The chunk ends in the middle of `DC_GPIO_AUX_CTRL_2`; HPD AUX-control masks after `DC_GPIO_HPD56_SPIKERCEN__SHIFT` are not visible here.
- Field names ending in `_MASK_MASK` can appear in this file where the hardware field itself is named `..._MASK`; string tooling must distinguish generated mask suffixes from field names.
- Many register groups have repeated per-lane or per-packet numbering. Off-by-one mapping between DIG/DP/AFMT instance 4 and physical connectors, DDC lines, HPD lines, or UNIPHY channels is a hardware-integration risk outside this header.
- Some fields are status or write-one-to-clear acknowledgements by naming convention, for example overflow/change/missed-transmission/interrupt-style fields. Consumers need the hardware semantics; mask names alone do not encode access type.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and `0xC0000000L`. Consumers should follow existing AMD register helper conventions rather than introduce signedness-sensitive arithmetic.

## Unresolved Cross-Chunk References

- Lines before 33221 contain the beginning of `AFMT4_AFMT_AUDIO_INFO1`, including shifts and earlier masks for audio infoframe fields not visible in this chunk.
- Lines after 35439 contain the remainder of `DC_GPIO_AUX_CTRL_2`, including masks for the HPD12/34/56 slew and spike-filter fields and any subsequent DC GPIO/AUX control registers.
- Register offsets, access permissions, reset values, and read/write/clear semantics are outside this `*_sh_mask.h` chunk and must be resolved from the matching offset header, register tables, and AMD display implementation code.
- Runtime consumers of these macros are not visible in this chunk; sequencing and synchronization described above are inferred from generated field names and AMD DC register-header conventions.
