# Chunk Research: chunk_cb19a5ba1824_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 59967-62332

## Scope

This chunk is a generated bitfield mask/shift slice from the DCN 4.1.0 register field header. It covers Azalia/HDA function-0 endpoint-indirect register fields for display audio endpoints.

The range starts in the middle of the `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS` field block, then contains the tail of endpoint 2 audio status/control fields. It includes complete endpoint-indirect address blocks for `azf0endpoint3_endpointind`, `azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, and `azf0endpoint6_endpointind`, and it begins `azf0endpoint7_endpointind` through part of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API surface is 2,057 `#define` directives: 1,029 `__SHIFT` constants and 1,028 `_MASK` constants. The one-count mismatch is expected for this line range because the chunk ends before two endpoint 7 ACP data masks that appear on lines 62333-62334.

## APIs And Data Defined

- The public names are generated field macros of the form `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>__SHIFT` and `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the low bit position for a register field. `_MASK` macros define the bit mask used to extract, clear, or program that field.
- Endpoint 2 coverage is only the end of the endpoint block: audio enabled/disabled/format-changed interrupt status fields and endpoint fine-grain clock-gating repeater disable.
- Endpoints 3-6 each expose the same complete visible field set in this chunk. The repeated register families include converter widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats, supported size/rates, stripe control, ramp rate, pin widget capabilities, pin capabilities, unsolicited response controls, pin sense, widget output enable, channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel enable/control fields, lipsync/HBR responses, sink info 0-8, hot-plug control, forced unsolicited response, default pin configuration, channel status overrides 0-8, association info, digital output status, LPIB snapshot/LPIB timer, coding type, format-change status, wireless display identification, remote keepalive, audio enable status, audio interrupt statuses, and endpoint FGCG repeater disable.
- Endpoint 7 coverage begins a new repeated block. It includes converter fields, pin capability/control fields, channel speaker fields, and the beginning of ACP data. Audio descriptor and later endpoint 7 fields continue outside the requested range.
- Representative field groups include:
  - Audio format and stream programming: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, `STREAM_TYPE`, `CHANNEL_ID`, and `STREAM_ID`.
  - Digital/HDMI/DP audio behavior: `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`, `HDMI_CONNECTION`, `DP_CONNECTION`, and channel/speaker allocation fields.
  - Display audio metadata: ACP packet fields, audio descriptor fields, sink info bytes, channel status override bytes, coding type, format-change reason/response, wireless display identification, and remote keepalive.
  - Interrupt/status fields: audio enabled, disabled, and format-changed flags, masks, and type fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through preprocessor expansion by DCN 4.0.1 display code that includes `dcn_4_1_0_sh_mask.h` together with the matching offset header.

The typical consuming flow is:

1. A DCN 4.0.1 source file includes `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Register helper macros paste a register and field name into field constants such as `REG__FIELD_MASK` and `REG__FIELD__SHIFT`.
3. Helper code uses the mask and shift to extract, compare, or update MMIO field values.
4. The matching offset header and base-index macros determine which register address is read or written; this header determines which bits within that register are touched.

Incorrect constants in this chunk can therefore redirect field updates within otherwise correct MMIO register accesses. That can affect display audio setup, audio enable/disable interrupt handling, HDMI/DP audio metadata, stream format programming, channel allocation, and keepalive/format-change behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants become compile-time data used by register access helpers.
- State affected by consumers includes Azalia endpoint converter state, stream/channel routing, digital converter flags, pin capabilities and controls, HDMI/DP speaker/channel metadata, audio descriptors, sink information, multichannel enablement, LPIB snapshots, coding type, format-change status, remote keepalive, audio enable status, and endpoint audio interrupt status.
- The endpoint number embedded in each macro name is part of the hardware state contract. Endpoints 3-6 repeat the same field layout, but each prefix targets a distinct audio endpoint when paired with the corresponding offset definitions.
- The masks are 32-bit register-field constants with `L` suffixes. Consumers may cast or combine them with 32-bit register values; sign or width assumptions should remain consistent with existing generated headers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes this header and uses `__SHIFT`/`_MASK` lists to initialize DCN 4.0.1 register field tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c` includes this header and token-pastes `_MASK` names when building interrupt source information.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c` includes this header and builds DMUB field masks/shifts with `FD_MASK` and `FD_SHIFT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c` also include the matching DCN 4.1.0 offset and mask headers.
- The matching address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk only defines bit positions and masks, not register offsets.
- Field-access helpers come from the AMD display register helper infrastructure, including macros shaped like `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, `REG_UPDATE`, and token-pasted mask/shift list macros in the DC code.
- Neighbor DCN/DCE generated mask headers contain closely related Azalia endpoint definitions, but this file is the DCN 4.1.0 field contract used by the local DCN 4.0.1 code paths.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can compile cleanly while causing consumers to read or update the wrong bitfield.
- Shift/mask pairs must remain aligned. A mask with the right field width but the wrong shift, or vice versa, will corrupt neighboring bits in audio endpoint registers.
- Endpoint prefixes are semantically significant. Copying endpoint 3 field names or values into endpoint 4-7 definitions with an incorrect prefix would still look regular but would break token-pasting consumers or target the wrong endpoint table.
- Repetition across endpoints is expected. Validators should treat the endpoint 3-6 blocks as intentionally isomorphic rather than duplicate dead text.
- The chunk starts inside `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`; the `AUDIO_ENABLED_FLAG__SHIFT` line and register comment are immediately before this range. Chunk-local pair checks will see a partial endpoint 2 register block.
- The chunk ends inside `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`; `ACP_TYPE_DEPENDENT_BYTE0_MASK` and `ACP_TYPE_DEPENDENT_BYTE1_MASK` are immediately after this range. Chunk-local pair checks will see missing masks for the last two visible endpoint 7 ACP shifts.
- Manual edits are high risk because this is generated hardware-description material. Regeneration from the authoritative register database is safer than hand-editing individual values unless a hardware erratum or targeted patch explains the change.

## Unresolved Cross-Chunk References

- Lines before 59967 contain the beginning of the endpoint 2 block, including earlier endpoint 2 converter/pin fields and the first line of `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`.
- Lines after 62332 contain the rest of endpoint 7 ACP data, endpoint 7 audio descriptors, later endpoint 7 controls/status fields, and the remainder of the generated header.
- Register offsets and endpoint-indirect address values are outside this chunk in `dcn_4_1_0_offset.h`; this chunk cannot resolve absolute MMIO addresses by itself.
- The runtime call sites that decide when to program audio endpoint fields are outside this chunk, primarily in DC resource/audio/link/IRQ/DMUB paths.
- The generator source or hardware register database that explains the endpoint count, ordering, reserved gaps, and any DCN 4.1.0-specific differences is not visible in this requested range.
