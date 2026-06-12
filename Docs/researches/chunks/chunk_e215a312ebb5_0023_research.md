# Chunk Research: chunk_e215a312ebb5_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 54394-56951

## Scope

This chunk is a generated AMD DCN 3.0.2 shift/mask header segment. It contains C preprocessor constants only: every register field has a `__SHIFT` macro and a matching `_MASK` macro, used by display driver register helpers to encode and extract bitfields. There are no functions, structs, or executable statements in this range.

The range begins in the middle of the VGA CRTC register block, at the final `CRT0A__CURSOR_DISABLE_MASK`, and then covers VGA graphics/attribute indexed registers plus a large run of Azalia/HD-audio endpoint, descriptor, sink-info, CRC, stream, and endpoint indexed register field definitions. It ends mid-definition of `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`; the remaining shift/mask fields for that register continue after line 56951.

## APIs And Macro Families

The only APIs exposed by this chunk are macro names consumed by AMD display code:

- VGA CRTC/graphics/attribute field macros: `CRT0B` through `CRT22`, `GRA00` through `GRA08`, and `ATTR00` through `ATTR14`. These describe legacy VGA cursor, display start, sync, pitch, graphics controller, palette, overscan, panning, and color-select fields.
- `AZALIA_F2_*` endpoint codec macros for converter control, pin control, audio widget capabilities, supported size/rates, stream formats, pin sense, configuration defaults, speaker/channel allocation, multichannel enables, lipsync, HBR, LPIB snapshots, coding type, format changed, keepalive, and IEC 60958 channel-status override bytes.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each defining max channels, supported frequencies, descriptor byte 2, and stereo-frequency support fields.
- Sink information macros for manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- CRC result macros for input CRC and output CRC channel results: `AZALIA_INPUT_CRC0/1_CHANNEL0..7` and `AZALIA_CRC0/1_CHANNEL0..7`.
- Input endpoint variants under `AZALIA_F2_CODEC_INPUT_*`, mirroring converter/pin capability and control fields for input audio paths, including input activity, channel-layout, infoframe, and channel-status fields.
- Root codec/function macros under `AZALIA_F2_CODEC_ROOT_*` and `AZALIA_F2_CODEC_FUNCTION_*`, including vendor/device ID, revision, subordinate node count, subsystem ID bytes, converter synchronization, reset, group type, supported rates/formats, and power states.
- Per-stream macros for `AZF0STREAM0` through `AZF0STREAM15`, each repeating FIFO size control, latency-counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- Endpoint-specific `AZF0ENDPOINT0_*` and visible `AZF0ENDPOINT1_*` F0 codec field macros. Endpoint 0 is complete in this chunk and includes audio enable/disable/format-change interrupt status fields; endpoint 1 starts at line 56562 and is cut off at the response configuration default shifts.

## Control Flow

There is no runtime control flow in this header segment. Its behavior is determined when other C files include `dcn_3_0_2_sh_mask.h` and expand helper macros such as `SF(reg, field, __SHIFT)`, `SF(reg, field, _MASK)`, or `FN(reg, field)` into initializer values or register access arguments.

The effective data flow is:

1. Resource and hardware modules include `dcn_3_0_2_offset.h` for register/index addresses and this file for bitfield shifts/masks.
2. Mask/shift lists instantiate ASIC-specific tables such as `struct dce_audio_shift` and `struct dce_audio_mask`.
3. Register helper code uses a field's shift and mask together to read, clear, set, or compare bitfields in memory-mapped or indexed display/audio registers.

The comments named `addressBlock:` are important grouping metadata. They separate indexed register address spaces such as `vga_vgagrphind`, `vga_vgaattrind`, `azendpoint_f2codecind`, `azendpoint_descriptorind`, `azendpoint_sinkinfoind`, `azf0controller_*crc*ind`, `azf0stream*_streamind`, and `azf0endpoint*_endpointind`.

## State And Data

The state represented here is hardware register layout, not mutable C state. Each macro encodes one bit position or bit range:

- Single-bit fields use masks such as `0x00000001L`, `0x00000010L`, or `0x80000000L`.
- Packed byte/nibble fields use masks such as `0x0000000FL`, `0x000000F0L`, `0x0000FF00L`, and `0xFF000000L`.
- Full-register payload fields use `0xFFFFFFFFL`, for example stream formats, LPIB values, latency counts, CRC channel results, port IDs, and association info.

Important repeated state layouts visible in this chunk:

- Audio converter format registers pack channel count, sample bit depth, sample-base divisor/multiple/rate, and stream type.
- Digital converter registers pack SPDIF/HDMI-like channel status fields (`DIGEN`, validity, pre-emphasis, copy, non-audio, professional, level, category code, keepalive).
- Configuration default registers pack HD-audio pin default fields: sequence, association, misc, color, connection type, default device, location, and port connectivity.
- Multichannel enable registers pack enable, mute, and channel ID fields for channel pairs `01`, `23`, `45`, `67`; endpoint 0 also has `MULTICHANNEL_ENABLE2` for odd channels `1`, `3`, `5`, `7`.
- Sink info registers pack ELD-like sink identity and description bytes.
- Stream-index blocks repeat identical latency/FIFO fields for 16 streams.
- Endpoint 0 and endpoint 1 repeat mostly identical F0 codec layouts, but the visible endpoint 1 `RESPONSE_PIN_SENSE` field in this chunk exposes only `IMPEDANCE_SENSE`, while earlier generic/endpoint 0 pin sense definitions include presence-detect fields.

## Dependencies

Visible dependencies and consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which includes this header beside `dcn_3_0_2_offset.h`.
- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`, which provides `mm*` and `ix*` register/index addresses matching these field names.
- AMD display register helper macros in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h`, `sources/linux/drivers/gpu/drm/amd/display/dc/dm_services.h`, and audio-specific helpers in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h`.
- Audio resource code that builds shift/mask tables from `SF(...)` lists, for example the `DCE120_AUD_COMMON_MASK_SH_LIST` pattern used by DCN resource files.
- Cross-generation sibling headers such as `dcn_3_0_0_sh_mask.h`, `dcn_3_0_1_sh_mask.h`, `dcn_3_0_3_sh_mask.h`, and later DCN/DCE versions with analogous VGA/Azalia macro names.

## Risks

- The chunk boundaries are unsafe for standalone reasoning. The first line is only a mask for a register whose shift and comment are in the previous chunk, and the final register is missing its masks and later shifts in the next chunk.
- These constants are hardware ABI data. A one-bit shift or mask error can silently corrupt audio format programming, pin configuration, interrupt status handling, or indexed register reads/writes.
- Repeated stream and endpoint blocks are easy to edit inconsistently. A typo in one `AZF0STREAMn` or `AZF0ENDPOINTn` macro may compile cleanly but affect only one stream/endpoint instance.
- `_MASK_MASK` names such as `AUDIO_ENABLED_MASK_MASK` and `AUDIO_DISABLED_MASK_MASK` look odd but follow generator naming for a hardware field named `*_MASK`; changing them for style would break macro consumers.
- Some fields have aliases or split forms, such as `STREAM_TYPE` and `STREAM_TYPE_R`, or full `RESPONSE_CONFIGURATION_DEFAULT` plus `_2/_3/_4` byte slices. Consumers may depend on either representation.
- Full-register masks (`0xFFFFFFFFL`) must remain unsigned-width-safe for the surrounding helper code. Type or suffix changes could alter sign/width behavior in expressions on some build configurations.
- Endpoint 1 is only partially visible here, so apparent asymmetries against endpoint 0 may be real hardware differences or may be resolved just outside this chunk.

## Unresolved Cross-Chunk References

- The `CRT0A` register definition starts before line 54394; this chunk sees only `CRT0A__CURSOR_DISABLE_MASK`.
- The address block before `vga_vgagrphind`, likely the VGA CRTC indexed block containing `CRT00` through `CRT0A`, is outside this chunk.
- `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` continues after line 56951 with `LOCATION`, `PORT_CONNECTIVITY`, and all masks, based on the visible pattern and sibling headers.
- Any endpoint 1 registers after response configuration default, such as multichannel mode, IEC 60958 overrides, LPIB/status, remote keepalive, and interrupt status equivalents, are outside this line range if present.
- The actual `mm*`/`ix*` register addresses, base-index routing, and indexed access mechanisms are in companion offset headers and DC register helper code, not in this chunk.
- The generator source for this ASIC register header is not present in the chunk, so field intent must be inferred from macro names and adjacent AMD display code.
