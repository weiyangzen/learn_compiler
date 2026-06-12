# Chunk Research: chunk_8e6c9954e893_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 52121-54490

## Scope Summary

This chunk is a data-only slice of the generated AMD DCN 3.2 register shift/mask header. It contains C preprocessor constants for Azalia/HDA display-audio endpoint register fields, mostly under `AZF0ENDPOINT3` through `AZF0ENDPOINT7`.

The visible range starts with the final mask of `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR11`, covers the rest of endpoint 3, complete repeated endpoint 4, endpoint 5, and endpoint 6 blocks, then covers endpoint 7 through part of `AZF0ENDPOINT7_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4`. It ends before the final mask for that override register and before the remaining endpoint 7 tail fields.

There are no functions, structs, enums, inline helpers, includes, executable statements, or include-guard boundaries in this range. The chunk exposes 2,050 `#define` constants: 1,025 `__SHIFT` macros and 1,025 `_MASK` macros.

## APIs And Data Defined

The public surface is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned register mask for that field.

Visible endpoint prefixes:

- `AZF0ENDPOINT3`: partial tail only, beginning with the last mask of audio descriptor 11 and then continuing through audio descriptors 12-13, multichannel, sink, hot-plug, channel-status override, LPIB, format, keepalive, and interrupt-status fields.
- `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, and `AZF0ENDPOINT6`: complete repeated output endpoint blocks in this range.
- `AZF0ENDPOINT7`: starts at its address block and continues through converter, pin, audio descriptor, multichannel, sink, hot-plug, configuration, and early channel-status override fields, but ends inside override 4.

Major register families covered:

- Converter capability/control fields: audio widget capabilities, converter format fields, stream/channel IDs, digital converter controls, supported stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max fields.
- Pin capability/control fields: pin widget capabilities, pin capabilities, unsolicited response controls, pin sense response, widget control, speaker/channel allocation, ACP data, and audio descriptor registers 0-13.
- Audio descriptor fields: `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2` repeated across descriptor entries.
- Multichannel fields: paired lane enable/mute/channel-id groups for `01`, `23`, `45`, `67`, odd-channel enable groups in `MULTICHANNEL_ENABLE2`, and the one-bit `MULTICHANNEL_MODE`.
- Sink and hot-plug fields: manufacturer/product IDs, sink description length, port IDs, description bytes 0-17, clock gating disable, clock-on state, audio enabled, and forced unsolicited-response payload/trigger fields.
- Configuration and IEC 60958 channel-status override fields: sequence/default association/misc/color/connection/default device/location/port connectivity, CS mode/source, clock accuracy, word length, sampling frequency, original sampling frequency, sampling frequency coefficient, MPEG surround info, and CGMS-A fields.
- Endpoint runtime/status fields for completed endpoint groups: association info, digital output active status, LPIB snapshot controls, LPIB value, LPIB timer snapshot, coding type, format changed, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status masks.

## Control Flow

There is no runtime control flow inside this chunk. It is declarative hardware-interface data consumed by C code that includes the generated header.

The effective consumer flow is indirect:

1. DCN 3.2 display/audio code includes `dcn_3_2_0_offset.h` and `dcn_3_2_0_sh_mask.h`.
2. Register helper macros or tables select an `AZF0ENDPOINT*` register offset and paste or reference the matching field `__SHIFT` and `_MASK` names.
3. Read-modify-write helpers use the mask to isolate or clear a field and the shift to position a new value.
4. The resulting MMIO/indexed-register operation programs or reads the selected Azalia endpoint field.

Incorrect values in this chunk can therefore affect audio setup, HDMI/DP audio descriptor programming, HBR enablement, channel allocation, hot-plug reporting, unsolicited responses, LPIB snapshotting, format-change detection, IEC 60958 channel status overrides, and endpoint interrupt handling, even though no executable code appears here.

## State Represented

The chunk itself owns no mutable software state. Its constants describe hardware register layout for DCN 3.2 Azalia output endpoints.

Visible hardware state categories include:

- Audio converter state: stream type, channel count, bits per sample, number of channels, channel/stream identifiers, digital enable/status bits, non-audio and encoded packet controls, and supported format/rate capabilities.
- Pin widget and sink state: pin capability flags, presence detection, ELD/sink descriptor bytes, port identifiers, speaker allocation, audio descriptors, and default configuration fields.
- Multichannel playback state: enable, mute, and channel-id fields for paired and odd multichannel lanes.
- HDMI/DP audio feature state: lipsync response, HBR capability/enablement, ACP data, wireless display identification, remote keepalive, and coding type.
- IEC 60958 channel-status override state: mode/source number, clock accuracy, word length, sampling frequencies, coefficient, MPEG surround info, and CGMS-A validity fields.
- Runtime monitoring and interrupt state: LPIB snapshot lock/wrap counts, LPIB and timer snapshots, format changed, audio enabled/disabled state, and audio enable/disable/format-change interrupt masks/types.

All masks are pre-shifted register masks. Consumers must not treat them as unshifted field-width values.

## Dependencies

- The matching register offset definitions are outside this chunk, primarily in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`.
- Known DCN 3.2 consumers include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`, all of which include this generated shift/mask header or the matching offset header.
- The register-access stack depends on generated base/address data, register-list macros, and AMD display MMIO/indexed-register helpers that combine offsets, masks, and shifts.
- Field semantics depend on the Azalia/HDA codec endpoint model and on the DCN 3.2 register database used to generate this header.
- Naming is part of the API. Token-pasting helpers and register tables can depend on exact endpoint numbers, register names, field names, and suffix spelling.

## Risks And Invariants

- Generated-register fidelity is the main invariant. A wrong shift, mask, endpoint prefix, or field name can compile successfully while making consumers access the wrong hardware bits.
- Shift/mask pairs must agree. For example, high-bit fields such as `AUDIO_ENABLED` at shift `0x1f` require masks such as `0x80000000L`; a mismatch would corrupt unrelated fields.
- Repeated endpoint blocks are intentionally similar. Endpoint 4, 5, and 6 should remain instance-consistent, while endpoint 3 and endpoint 7 are only partial in this range. Copy/paste-style manual edits are high risk.
- Sparse, single-bit, multi-bit, and full-register masks all appear intentionally. Validation should compare against the register specification rather than assuming uniform widths.
- The chunk boundary splits two register blocks. A chunk-only audit can miss the matching shift/mask partner immediately outside the requested range.
- Channel-status and interrupt/status fields may be side-effect sensitive when consumed by runtime code. Incorrect masks can break audio state reporting, interrupt acknowledgement, or unsolicited-response behavior.
- Because this header is generated hardware-interface data, manual normalization of names, deduplication of repeated blocks, or simplification of numeric constants would be unsafe unless regenerated from the authoritative source.

## Unresolved Cross-Chunk References

- Lines before 52121 contain the start of `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR11`, including its `MAX_CHANNELS` and `SUPPORTED_FREQUENCIES` shifts/masks and `DESCRIPTOR_BYTE_2` shift.
- Earlier chunks contain the beginning of endpoint 3 and likely endpoint 0-2 field layouts, which are needed to compare all output endpoints for consistency.
- Line 54491 contains the missing `AZF0ENDPOINT7_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4__IEC_60958_CS_CGMS_A_VALID_MASK`; subsequent lines contain endpoint 7 override 5-8, association info, digital output status, LPIB, coding type, format-changed, wireless-display, remote-keepalive, and interrupt-status fields.
- Register address macros for the fields in this chunk are outside this range in the matching offset header, so this chunk alone cannot prove address-to-field pairing.
- Actual runtime call sites and register table initializers are outside the generated header. This chunk identifies field APIs but not every code path that uses them.
