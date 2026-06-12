# Chunk Research: chunk_b97a3bf874b1_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 34954-37365

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register/address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct hardware accesses in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU display code through token-pasted register helper macros. Consumers pair each `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro with matching register offsets from adjacent ASIC register headers and with display register helper tables.

This range contains 2,165 `#define` lines, 215 comment lines, and 32 blank lines. It starts inside `DIG4_HDMI_CONTROL`, after most of that register's field definitions, and ends inside `DP_AUX0_AUX_CONTROL`, before the remaining AUX0 control masks and following AUX registers.

## APIs And Register Blocks

### DIG4 HDMI Tail

Lines 34954-35258 continue the `dce_dc_dio_dig4_dispdec` HDMI/DIG register macros. The first three visible lines are the tail masks for `DIG4_HDMI_CONTROL`, covering unscrambled control-line number, deep-color enable, and deep-color depth.

The following DIG4 HDMI packet and status registers are complete within this chunk:

- `DIG4_HDMI_STATUS`: AVMUTE, audio packet error, VBI packet error, and aggregate HDMI error interrupt status.
- `DIG4_HDMI_AUDIO_PACKET_CONTROL`: HDMI audio delay enable field.
- `DIG4_HDMI_ACR_PACKET_CONTROL`: ACR send/continuous/select/source/auto-send/N-multiple/audio-priority fields.
- `DIG4_HDMI_VBI_PACKET_CONTROL`: null, general-control, ISRC, and ACP packet send/continuous controls plus ISRC/ACP line fields.
- `DIG4_HDMI_INFOFRAME_CONTROL0` and `CONTROL1`: audio and MPEG infoframe send/continuous controls and line fields.
- `DIG4_HDMI_GENERIC_PACKET_CONTROL0`, `CONTROL5`, and `CONTROL6`: send/continuous/line-reference/update-lock fields for generic packets 0-14 and immediate-send/pending bits.
- `DIG4_HDMI_GENERIC_PACKET_CONTROL1` through `CONTROL4` and `CONTROL7` through `CONTROL10`: line-number fields for generic packets and enable double-buffer pending bits.
- `DIG4_HDMI_GC`: general-control AVMUTE, default phase, packing phase, and override fields.
- `DIG4_HDMI_DB_CONTROL`: HDMI and vupdate double-buffer pending/taken/clear/lock/disable fields.
- `DIG4_HDMI_ACR_32_*`, `ACR_44_*`, `ACR_48_*`, and `ACR_STATUS_*`: N/CTS programmed and status values for HDMI audio clock regeneration.

These macros are the bit-level API for DIG4 HDMI packet scheduling, infoframe updates, audio clock regeneration, double-buffering, and status/error handling.

### DIG4 Audio Formatter And TMDS

Lines 35259-35451 finish the non-DP DIG4 stream-encoder fields:

- `DIG4_AFMT_CNTL`: audio formatter clock enable and clock-on status.
- `DIG4_DIG_BE_CNTL` and `DIG4_DIG_BE_EN_CNTL`: DIG back-end dual-link, swapping, front-end source selection, mode, HPD select, enable, and symbol-clock-on fields.
- `DIG4_TMDS_*`: TMDS sync phase, control-character output enables, feedback selection/delay, stereo-sync select, sync character patterns, CTL bits, DC balancer controls, sync DC-balance characters, and generated CTL0-CTL3 control-symbol fields.
- `DIG4_DIG_VERSION` and `DIG4_FORCE_DIG_DISABLE`: DIG type and forced-disable field.

These definitions support HDMI/TMDS encoder setup and diagnostics for DIG instance 4. They expose only field positions and masks; higher-level stream encoder code decides when and how to program them.

### AFMT0 Through AFMT4

Lines 35455-36519 define repeated audio formatter address blocks for DIG0 through DIG4:

- `AFMT<n>_AFMT_VBI_PACKET_CONTROL`: HDMI audio packet-per-line and send-max-packets fields.
- `AFMT<n>_AFMT_AUDIO_PACKET_CONTROL2`: audio layout override/select, channel-enable bitmap, DP audio stream ID, HBR override, and IEC 60958 OSF override.
- `AFMT<n>_AFMT_AUDIO_INFO0` and `AUDIO_INFO1`: audio infoframe checksum, channel count, coding type, checksum offset, extension coding type, channel allocation, level shift value, downmix inhibit, and LFE playback level.
- `AFMT<n>_AFMT_60958_0`, `_1`, and `_2`: IEC 60958 channel-status bits, mode, category/source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, validity bits, and per-channel numbers.
- `AFMT<n>_AFMT_AUDIO_CRC_CONTROL` and `AUDIO_CRC_RESULT`: audio CRC enable/continuous/source/channel/count and result/done fields.
- `AFMT<n>_AFMT_RAMP_CONTROL0` through `RAMP_CONTROL3`: audio ramp maximum/minimum/increment/decrement counts, sign, and test channel disable bitmap.
- `AFMT<n>_AFMT_STATUS`: audio enable, AZ HBR enable, FIFO overflow, and AZ audio enable-change status.
- `AFMT<n>_AFMT_AUDIO_PACKET_CONTROL`: audio sample send, double-buffer enable, FIFO reset-on-disable, test mode, FIFO overflow acknowledge, channel swap, 60958 update, AZ enable-change acknowledge, and blank test data behavior.
- `AFMT<n>_AFMT_INFOFRAME_CONTROL0`, `AUDIO_SRC_CONTROL`, and `MEM_PWR`: audio infoframe source/update, audio source select, and AFMT memory power fields.

The repeated instances are structurally identical, with the instance number embedded in every generated macro. Empty `AFMT<n>_AFMT_INTERRUPT_STATUS` comments appear without visible field defines in this chunk.

### DME0 Through DME4

Lines 36522-37105 interleave metadata engine blocks with VPG blocks for DIG instances 0 through 4. Each `DME<n>` block contains:

- `DME<n>_DME_CONTROL`: metadata HUBP requestor ID, metadata engine enable, stream type, double-buffer pending/taken/clear/disable fields, metadata transmission missed status, and missed-clear field.
- `DME<n>_DME_MEMORY_CONTROL`: DME memory power force, disable, state, and default low-power-state fields.

These macros provide the field-level API for dynamic metadata engines associated with each DIG path. The field names imply packet/metadata double-buffer state and missed-transmission handling, but the programming sequence is defined in consuming display code.

### VPG0 Through VPG4

Lines 36545-37341 define repeated VPG blocks for DIG0 through DIG4:

- `VPG<n>_VPG_GENERIC_PACKET_ACCESS_CTRL`: generic packet data index.
- `VPG<n>_VPG_GENERIC_PACKET_DATA`: four byte lanes for generic packet payload data.
- `VPG<n>_VPG_GSP_FRAME_UPDATE_CTRL`: frame-update trigger bits and pending bits for generic packets 0-14.
- `VPG<n>_VPG_GSP_IMMEDIATE_UPDATE_CTRL`: immediate-update trigger bits and pending bits for generic packets 0-14.
- `VPG<n>_VPG_GENERIC_STATUS`: generic packet lock status, conflict occurred, and conflict clear.
- `VPG<n>_VPG_MEM_PWR`: VPG/GSP memory light-sleep disable, forced light-sleep, and memory power-state fields.
- `VPG<n>_VPG_ISRC1_2_ACCESS_CTRL` and `DATA`: indexed ISRC data access and four data bytes.
- `VPG<n>_VPG_MPEG_INFO0` and `MPEG_INFO1`: MPEG infoframe checksum, payload bytes, MF, FR, and update fields.

The VPG groups expose the generic stream packet programming model for multiple display pipes. The repeated frame-update and immediate-update fields show that hardware can queue per-packet updates and expose pending status in the same register.

### DP AUX0 Start

Lines 37344-37365 begin `dcn_dc_dio_dp_aux0_dispdec` and only partially cover `DP_AUX0_AUX_CONTROL`. Visible fields include AUX enable, reset, reset-done, LS read enable, LS update disable, HPD disconnect ignore, mode-detect enable, HPD select, impedance-calibration request enable, test mode, deglitch enable, and two spare high bits. Masks are visible only through `AUX_MODE_DET_EN_MASK`; the remaining `AUX_HPD_SEL`, impedance, test, deglitch, and spare masks continue outside this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by display code that includes this header, combines these macros with register offsets, and uses helper macros/functions such as `REG_SET`, `REG_GET`, stream-encoder field-table macros, IRQ helpers, and low-level MMIO accessors.

The implicit hardware flows represented by the field names include:

- HDMI packet flow on DIG4: enable or continuously send audio, ACR, VBI, infoframe, general-control, and generic packets; choose target lines; inspect send-pending and error bits; and use double-buffer pending/taken state.
- HDMI/TMDS encoder flow on DIG4: select DIG source/mode/HPD, enable the back end, configure TMDS control symbols and DC balancing, and optionally force the DIG disabled.
- Audio formatting flow on AFMT0-AFMT4: configure layout/channel mapping, IEC 60958 channel status, audio infoframes, CRC/test-ramp generation, FIFO/error acknowledgements, audio source selection, and memory power.
- Metadata and generic packet flow on DME/VPG0-VPG4: enable metadata engines, handle metadata double-buffer state, detect missed metadata transmission, write indexed generic packet/ISRC/MPEG payload data, and trigger frame or immediate packet updates.
- AUX flow at the boundary: start configuring DP AUX0 enable/reset/HPD/deglitch behavior before the rest of the AUX control fields and subsequent AUX transaction/status registers.

Ordering constraints, polling loops, write-one-to-clear behavior, self-clearing trigger bits, and required waits are not encoded in the header.

## State

This chunk defines immutable compile-time constants. The runtime state represented by those constants falls into these groups:

- Configuration state: packet send modes, line numbers, update-lock disables, ACR source/N-multiple, DIG source/mode/enable, TMDS pattern/control configuration, AFMT layout/channel/source selection, DME metadata stream type, VPG packet data index, frame/immediate update requests, memory power modes, and AUX reset/enable/deglitch options.
- Live status state: HDMI AVMUTE and packet error status, double-buffer pending/taken flags, DIG symbol-clock-on status, AFMT audio enable/HBR/FIFO/AZ change status, audio CRC result/done, DME metadata missed and DB state, VPG generic conflict/lock state, VPG update pending state, VPG memory power state, and AUX reset-done.
- Interrupt/ack or clear state: HDMI error acknowledge/mask is partly outside the chunk start, AFMT FIFO overflow and AZ enable-change acknowledgements are visible, DME metadata DB taken clear and missed clear fields are visible, VPG conflict clear is visible, and AUX reset control/status is partially visible.
- Data/value windows: HDMI ACR N/CTS programmed and status values, AFMT audio infoframe and IEC 60958 data, AFMT CRC/ramp values, VPG generic packet bytes, VPG ISRC bytes, and VPG MPEG infoframe bytes.

The macros are untyped numeric constants, so consumers must use the correct register instance and ASIC generation. The compiler cannot detect most pairings of a valid field macro with the wrong offset or wrong display pipe.

## Dependencies

- Depends on matching DCN 3.2.0 register offset headers, especially the companion offset file for `dcn_3_2_0_sh_mask.h`, for register addresses and per-instance bases.
- Depends on AMDGPU display register helper conventions that token-paste register names and field names into generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
- Depends on DCN 3.2 display stream encoder, audio formatter, metadata, VPG, AUX, link, resource, and DMUB code to impose sequencing and interpret hardware semantics.
- Depends on generated AMD ASIC register specifications. The repeated AFMT, DME, and VPG instance patterns indicate this file should be regenerated from authoritative hardware data rather than edited manually.
- Depends on adjacent chunks for complete boundary registers: `DIG4_HDMI_CONTROL` starts before this chunk, and `DP_AUX0_AUX_CONTROL` continues after it.

## Risks

- Partial boundary registers are easy to misread. The chunk starts with only the tail masks of `DIG4_HDMI_CONTROL` and ends before the full `DP_AUX0_AUX_CONTROL` mask set is visible.
- Repeated instance blocks create copy/generation risk. AFMT0-AFMT4, DME0-DME4, and VPG0-VPG4 are structurally similar, so one bad generated value could affect only one display pipe while compiling cleanly.
- Generated field names can produce awkward macro names ending in `_MASK_MASK` in nearby register groups when the hardware field itself is named `*_MASK`; consumers must distinguish semantic field names from the generated mask suffix.
- High-bit masks such as `0x80000000L` and byte-lane masks such as `0xFF000000L` rely on unsigned-style register operations. Ad hoc signed arithmetic can introduce sign-extension or truncation defects.
- Ack, clear, reset, update, send, and pending fields likely have side effects or hardware timing requirements not visible in this header. Misordered writes can cause intermittent packet, audio, metadata, or AUX failures without compile-time errors.
- Packet line-number and double-buffer fields are timing-sensitive. Incorrect generic packet, audio infoframe, ACR, VPG, or metadata programming can manifest as display/audio interoperability issues rather than immediate failures.
- Manual edits to this generated header risk desynchronizing shift/mask values from offset/default headers and from cross-generation display resource tables.

## Unresolved Cross-Chunk References

- `DIG4_HDMI_CONTROL` begins before line 34954. The visible chunk contains only three tail mask definitions; the corresponding shifts and earlier masks are in the previous chunk.
- Earlier DIG4 registers, including DIG test pattern, FIFO, HDMI metadata packet control, and the start of HDMI control, are outside this range.
- `DP_AUX0_AUX_CONTROL` continues after line 37365. The masks for `AUX_HPD_SEL`, `AUX_IMPCAL_REQ_EN`, `AUX_TEST_MODE`, `AUX_DEGLITCH_EN`, `SPARE_0`, and `SPARE_1`, plus subsequent AUX0 software-control, arbitration, interrupt, status, data, and timing registers, are in the next chunk.
- DP AUX instances beyond AUX0 and later address blocks in this very large generated header are outside this range.
- Exact runtime sequencing for HDMI/TMDS programming, AFMT audio setup, DME metadata transfer, VPG packet updates, memory power transitions, and AUX reset/transaction handling must be resolved in AMDGPU display source files that consume these generated macros.
