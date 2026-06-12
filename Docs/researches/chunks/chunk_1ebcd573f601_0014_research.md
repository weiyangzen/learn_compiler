# Chunk Research: chunk_1ebcd573f601_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 32648-35030

## Scope

This chunk is a generated AMD DCN 3.1.5 register field shift/mask header slice. It contains preprocessor definitions and register/address-block comments only. There are no C functions, structs, executable statements, branches, loops, locks, or direct MMIO operations in this range.

The exported API shape is the generated macro namespace used by AMDGPU Display Core register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk starts inside `DP1_DP_SEC_FRAMING1`: only the two `_MASK` macros for that register are visible here, while its `__SHIFT` definitions and register heading are before line 32648. The chunk ends inside `DIG2_HDMI_GENERIC_PACKET_CONTROL4`: only the two `__SHIFT` macros for generic packet lines 6 and 7 are visible here, while the corresponding masks and following DIG2 HDMI/TMDS fields are after line 35030.

## APIs And Macro Families

- DP1 secondary-data and MST tail fields: `DP1_DP_SEC_FRAMING1-4`, audio N/M and readback registers, timestamp mode, ASP packet coding/priority/version override, MSE rate/update/SAT slot allocation tables and status, MSE link timing/miscellaneous controls, DPHY BS/SR swap and HBR2 pattern control, MSA timing parameters, MSO controls, DSC mode/slice width, secondary packet GSP send/line/double-buffer controls, DP double-buffer control, MSA/VBID overrides, metadata packet transmission, DSC bytes-per-pixel, ALPM sleep/standby controls, GSP8-GSP11 controls, and GSP enable double-buffer pending status.
- `dce_dc_dio_dig1_dispdec` DIG1 digital/HDMI/TMDS fields: front-end source/stereo/start/bypass/pixel/Dolby Vision/TMDS format fields; output CRC control/result; clock/test/random pattern generation; FIFO status and calibration controls; HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls; HDMI double-buffer control; ACR CTS/N programming and readback for 32/44/48 kHz families; AFMT clock control; digital back-end enable/mode/HPD/source fields; TMDS sync/control character/pattern/DC-balance/control-bit generation; DIG version; and force-disable.
- `dce_dc_dio_dp2_dispdec` DP2 fields: link status/training, pixel format, MSA colorimetry/config/misc, video stream enable/status, steer FIFO and overflow handling, DPHY internal control, video M/N timing and values, link framing, HBR2 eye pattern, VBID/MSA location, video-disable interrupts, DPHY FEC/scrambler/bypass/skew/test controls, training pattern, DPHY symbol registers, 8b10b/PRBS/scrambler/CRC/fast-training controls and statuses, full secondary-data packet controls, MST MSE/MSO/DSC/metadata/ALPM/GSP controls, and DP double-buffer/update status fields.
- `dce_dc_dio_dig2_dispdec` DIG2 beginning fields: front-end controls, CRC/test-pattern/FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe controls, generic packet send/continuous/line-reference/update-lock controls for packets 0-14, immediate-send and pending bits for packets 0-14, general-control AVMUTE/packing phase bits, and the start of generic packet line-number controls 0-7.

## Control Flow And Programming Model

There is no executable control flow in the header. Runtime behavior is implied by the field names and implemented by AMD display driver code that combines these masks/shifts with companion register offsets.

The visible programming model is register-field packing and polling. Callers write configuration fields by shifting values into the masked bit ranges, often through generated `SF(...)`/register-table helpers, and read status fields by masking and shifting MMIO values.

Several hardware sequences are implied:

- Secondary-data packet programming uses enable/send/continuous/line-reference/line-number fields, then observes `SEND_PENDING`, `SEND_ACTIVE`, `SEND_DEADLINE_MISSED`, collision, and double-buffer pending/status bits.
- MST/DP MSE programming uses rate X/Y fields, SAT slot allocation tables for sources 0-5, update-pending bits, SAT status readback, link timing, and MSE misc timestamp/blank/zero-encoder fields.
- DP2 link/video programming uses link-training status, stream enable/status, M/N generation, link framing, DPHY training/scrambling/FEC/CRC, and interrupt ack/mask/status fields.
- HDMI programming uses control/status registers, metadata packets, ACR packet controls plus CTS/N values, VBI/infoframe/generic packet send controls, immediate-send pending bits, AVMUTE/general-control fields, and HDMI double-buffer locks/taken/pending status.
- DIG front/back-end programming selects source and pixel path, enables DIG start/backend, configures CRC/test/FIFO behavior, and may use TMDS pattern/control/DC-balance generation for HDMI/DVI style output.

## State Represented

The macros are compile-time constants and do not mutate software state. They describe hardware state fields, including:

- DP1 tail state for secondary packet timing, audio clock values, MST slot allocation, MSO/DSC setup, DP double-buffer state, metadata transmission, ALPM link sleep/standby, and extended GSP packet state.
- DIG1 state for digital front-end routing, Dolby Vision metadata status, output CRC capture, test patterns, FIFO level/error/calibration state, HDMI packet generation/error state, ACR values, AFMT audio clock state, digital back-end/HPD/mode state, TMDS sync/control/DC-balance generation, version, and force-disable.
- DP2 state for link training/status, stream enablement, FIFO/overflow interrupts, DPHY FEC/scrambler/training/CRC/PRBS/fast-training state, DP secondary packet state, MST slot allocation, DSC/MSO metadata, ALPM, and GSP double-buffer pending state.
- DIG2 partial state for the same front-end/FIFO/HDMI packet/control/status families as DIG1, plus the first generic packet line-number fields.

## Dependencies And Consumers

This chunk depends on the C preprocessor and the generated AMD register-header naming convention. It must be paired with matching DCN 3.1.5 offset/base-index definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`, to identify the MMIO addresses for these field layouts.

The practical consumers are AMDGPU Display Core code and generated register tables that expect exact register and field names. These consumers supply access ordering, read-modify-write behavior, polling loops, interrupt handling, enum values for multi-bit fields, and hardware-specific sequencing. None of those semantics are encoded directly in this header slice.

## Risks And Invariants

- The chunk is not self-contained at either boundary. `DP1_DP_SEC_FRAMING1` starts before this range, and `DIG2_HDMI_GENERIC_PACKET_CONTROL4` continues after this range.
- Repeated instance families must stay aligned unless the hardware specification intentionally differs. DP1 and DP2 share many secondary/MSE/MSO/GSP layouts, and DIG1/DIG2 share many HDMI/TMDS layouts.
- Status, pending, clear, ack, mask, and enable fields are adjacent in many registers. Callers must preserve unrelated bits and honor write-one-to-clear or hardware-latched semantics from driver code or hardware docs.
- Multi-bit field widths alone do not define valid enum values, units, reset values, or legal programming order. This is important for timing positions, packet line numbers, link training, DPHY controls, DSC slice/bytes-per-pixel fields, source selects, color formats, and ACR values.
- Any generated shift/mask mismatch can silently program the wrong MMIO bits, causing display routing failures, packet timing errors, lost HDMI/DP secondary data, bad audio clock recovery, link-training failures, CRC misreads, or display hangs.
- Immediate-send, double-buffer, pending, and active fields should not be treated as ordinary static configuration fields; they reflect hardware progress and may require polling or ack handling outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 32648 contain the beginning of `DP1_DP_SEC_FRAMING1` and earlier DP1 register families, including DP1 link/video/DPHY and initial secondary packet control fields.
- Lines after 35030 contain the masks for `DIG2_HDMI_GENERIC_PACKET_CONTROL4`, later DIG2 generic packet line controls, DIG2 HDMI DB/ACR/AFMT/backend/TMDS fields, and likely the rest of the DIG2 block.
- Companion offset/base-index headers are required to bind these shift/mask macros to real registers.
- Driver source outside this header is required to resolve enum meanings, update-lock sequencing, interrupt clear behavior, packet scheduling rules, HDMI ACR value calculation, DP link-training order, and DPHY/ALPM power-state constraints.
- The generator input or hardware register specification is not visible in this line range, so numeric correctness of the masks and shifts cannot be independently proven from this chunk alone.
