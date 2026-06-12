# Chunk Research: chunk_51c8900304a5_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 37397-39797

## Scope

This chunk is a middle slice of the generated AMD DCN 3.6.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, conditionals, includes, or executable statements are visible in the requested range.

The range starts inside `DIG3_HDMI_METADATA_PACKET_CONTROL`, covers the rest of the DIG3 HDMI/TMDS backend field definitions, the complete `dce_dc_dio_dp4_dispdec` DP4 display-port field block, the start and most of the `dce_dc_dio_dig4_dispdec` DIG4 HDMI/TMDS field block, the full visible AFMT0 audio-format block, and the beginning of the AFMT1 audio-format block. It ends inside `AFMT1_AFMT_RAMP_CONTROL2`, whose mask is on the following line outside this chunk.

The visible slice has 2,169 `#define` entries: 1,084 `__SHIFT` constants and 1,085 `_MASK` constants. The one extra mask is explained by the chunk starting after two `DIG3_HDMI_METADATA_PACKET_CONTROL` shift definitions that belong to the same register.

## APIs And Macro Families

The API surface is the standard generated AMD register-field convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask literal for the same field.

Major visible groups:

- Lines 37397-37942: DIG3 display encoder backend fields, including HDMI metadata/control/status, audio packet delay, ACR packet control and ACR N/CTS values for 32/44/48 kHz families, VBI/infoframe/generic packet controls, data-block control, AFMT enable, backend clock/control enables, TMDS control characters, feedback, stereo sync, sync character patterns, DC balancer controls, generated CTL fields, and `DIG3_DIG_VERSION`.
- Lines 37943-38873: DP4 display-port fields under `dce_dc_dio_dp4_dispdec`, including link control, pixel format, MSA colorimetry/misc/timing, stream control, steering FIFO, DP PHY internals, training patterns, symbols, 8b10b/scrambler/PRBS/CRC/fast training state, secondary-data packet controls, audio N/M and readbacks, MST/MSE slot-allocation tables and status, MSO controls, DSC control, GSP packet controls 8-11, ALPM and AUX-less ALPM controls, metadata transmission, stream/link symbol counters, and debug spare fields.
- Lines 38874-39522: DIG4 frontend/backend and HDMI/TMDS fields. This mirrors the DIG3 HDMI/TMDS backend groups and additionally includes DIG4 frontend control, frontend clock control, output CRC control/result, clock/test/random patterns, and FIFO controls before the HDMI metadata/control groups.
- Lines 39523-39694: AFMT0 audio-format fields for ACP packets, VBI packet behavior, audio layout/channel/stream/HBR overrides, HDMI audio infoframe fields, IEC 60958 channel-status fields, audio CRC control/result, test ramp controls, AFMT status, audio packet control, infoframe update/source, audio source selection, and memory power.
- Lines 39695-39797: beginning of AFMT1 audio-format fields, covering ACP, VBI packet behavior, audio packet control2, audio infoframe fields, IEC 60958 fields 0 and 1, audio CRC control, ramp control0/1, and the shift for ramp control2.

## Control Flow

There is no runtime control flow in this chunk. Consumers use these constants through compile-time macro expansion and token-pasting.

The typical consuming path is:

1. DCN 3.6.0 code includes `dcn_3_6_0_offset.h` for register addresses and this `dcn_3_6_0_sh_mask.h` for field positions.
2. Register-list or field-list macros paste register and field names into `__SHIFT` and `_MASK` macro names.
3. Register helpers combine offset, mask, shift, and a value to read, write, or read-modify-write MMIO fields.
4. Hardware state changes in DIG3/DIG4 HDMI/TMDS, DP4 link/stream/secondary-data, or AFMT audio blocks according to the selected register.

Ordering, locking, polling, interrupt acknowledgement, packet scheduling, training sequencing, and firmware interactions are not represented here; those live in the display driver consumers.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. It defines compile-time data that constrains later hardware register accesses.

State represented by the visible field names includes:

- HDMI packet generation state for DIG3 and DIG4: metadata packet enable/line/missed status, Dolby Vision enable/missed status, AVMUTE, audio/VBI packet error status, ACR send/continuous/source/auto-send/N-multiple controls, generic packet send/continuous/line/update-lock controls for packet slots 0-31, data-block enable and double-buffer controls, and infoframe scheduling lines.
- TMDS and backend encoder state: deep-color settings, scrambler control, pixel/color format bits, TMDS character patterns, DC balance controls, stereo sync selection, backend clock/control enables, and generated control-bit patterns.
- DP4 link and stream state: pixel format, MSA fields, VBID, PHY training and CRC generation, scrambling/8b10b/PRBS controls, secondary data/audio packet generation, MST/MSE slot allocation, MSO/DSC controls, ALPM timing and AUX-less ALPM parameters, generic SDP controls, metadata transmission, and stream/link symbol counting.
- AFMT audio state for instances 0 and 1: ACP packet payload fields, audio layout and channel enable maps, DP audio stream ID, HBR and IEC 60958 overrides, HDMI audio infoframe fields, CRC generation/results, test ramp generation, FIFO overflow and audio-enable-change acknowledgement, audio source selection, and AFMT memory power state.

Many definitions are single-bit flags, but the chunk also contains dense multi-bit fields such as line numbers, channel masks, stream IDs, timestamps, MSE slot-allocation tables, ALPM counters, IEC 60958 channel-status nibbles, CRC counts/results, and generic-packet horizontal/vertical active fields. Masks are already shifted, so callers must use helper APIs that expect the AMD `_MASK` convention rather than raw field widths.

## Dependencies

- Direct repository includes found for this exact header are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk defines field masks and shifts only.
- Consumers depend on AMD display register-helper conventions such as token-pasted field names and offset/mask/shift tables. The header is not self-sufficient for MMIO access without the offset header and the register helper layer.
- Related generated ASIC headers, such as DCN 3.5.x and later DCN 4.x shift/mask headers, may contain homologous register families, but this file is the DCN 3.6.0-specific contract.

## Risks And Invariants

- Generated-register fidelity is the key invariant. A changed bit value, suffix, instance number, or field spelling can compile cleanly while causing wrong MMIO programming.
- Shift/mask pairs must stay aligned. This chunk has one more mask than shift because it starts mid-register at `DIG3_HDMI_METADATA_PACKET_CONTROL`; validators should include adjacent lines for whole-register checks.
- Token-pasting consumers require exact names. Renaming a macro without changing its value can still break compile-time field lookup.
- Repeated DIG3/DIG4 groups and repeated AFMT0/AFMT1 groups are visually similar but instance-specific. Review should avoid assuming two groups are interchangeable without checking both prefix and target offset table.
- DP4 definitions include many protocol-timing and packet-control fields. Incorrect masks in training, CRC, secondary-packet, MST/MSE, MSO, DSC, or ALPM fields could create display link failures that appear far from the macro definition.
- Some fields likely represent sticky status, write-one-to-clear acknowledgement, readback, or hardware-generated status, but the mask header does not encode access semantics. Those rules must come from register documentation or consuming driver code.
- The `L` suffix and hexadecimal formatting are part of the generated style and should be preserved to avoid churn in this large generated header.

## Unresolved Cross-Chunk References

- `DIG3_HDMI_METADATA_PACKET_CONTROL__HDMI_METADATA_PACKET_ENABLE__SHIFT` and `...LINE_REFERENCE__SHIFT` are on lines 37395-37396 before this chunk; this chunk starts with the remaining shifts and masks for that register.
- `AFMT1_AFMT_RAMP_CONTROL2__AFMT_RAMP_INC_COUNT_MASK` is on line 39798 after this chunk, so the final visible `AFMT1_AFMT_RAMP_CONTROL2` shift is incomplete inside the requested range.
- AFMT1 continues after this chunk with `AFMT1_AFMT_RAMP_CONTROL3`, `AFMT1_AFMT_60958_2`, CRC result/status, audio packet control, infoframe control, audio source control, memory power, and likely later AFMT instances.
- File-level include guard, earlier register families, later register families, and the closing `#endif` are outside this slice.
- Register addresses, base indices, and instance mapping are outside this chunk in `dcn_3_6_0_offset.h`.
- Runtime programming order and access semantics for HDMI, DP, TMDS, AFMT, ALPM, MST/MSE, DSC, and IRQ/status fields require the consuming DCN 3.6.0 driver code or hardware register specification.
