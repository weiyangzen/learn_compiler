# Chunk Research: chunk_4f4d6d56f6f9_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 29731-32100

## Scope

This chunk is a middle slice of the generated DCN 3.0.3 shift/mask header. It contains C preprocessor constants for HDA/Azalia Function 0 endpoint indexed registers, specifically late endpoint 1 fields, complete endpoint 2 through endpoint 4 field blocks, and the beginning of endpoint 5.

The range is data-only header content. It defines no functions, structs, enums, inline helpers, or executable statements. The visible content is 2,050 `#define` lines plus generated comment markers naming each indexed register group. The chunk begins mid-register at endpoint 1 `AUDIO_DESCRIPTOR7` masks and ends mid-register at endpoint 5 `PIN_CONTROL_CODEC_CS_OVERRIDE_0`, so it is not a standalone logical register section.

## APIs And Data Defined

- The public API surface is generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros pair with indexed-register names from the matching offset header, such as `ixAZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`, and are consumed by token-pasting register-field helpers.
- All visible register prefixes are Azalia F0 endpoint instances: partial `AZF0ENDPOINT1`, complete `AZF0ENDPOINT2`, complete `AZF0ENDPOINT3`, complete `AZF0ENDPOINT4`, and partial `AZF0ENDPOINT5`.
- Repeated converter fields define audio-widget capability, converter format, channel/stream id, digital converter control, supported stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter deltas.
- Repeated pin fields define pin audio-widget capability, pin capabilities, unsolicited response, pin sense, widget control, channel/speaker allocation, audio descriptor slots 0-13, multichannel enable registers, lipsync, HBR, sink info, hot-plug control, forced unsolicited responses, configuration default, channel-status overrides, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/interrupt status.
- Common repeated field layouts include:
  - Audio descriptors: `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2`.
  - Multichannel enable: per-channel-pair enable, mute, and channel id fields for `01`, `23`, `45`, and `67`.
  - Multichannel enable 2: odd-channel enable, mute, and channel id fields for channels `1`, `3`, `5`, and `7`.
  - Sink info: manufacturer/product ids, sink description length, port ids, and packed description bytes.
  - IEC 60958 channel-status override registers: mode/source number, clock accuracy, word length, sampling-frequency fields, channel numbers, and override-enable bits.
  - Endpoint interrupt status: flag, mask, and type fields for audio enabled, audio disabled, and audio format changed events.

## Control Flow

There is no runtime control flow in this chunk. The constants affect control flow only indirectly when included by DCN 3.0.3 display code and expanded by field-access macros.

The typical consuming flow is:

1. A DCN 3.0.3 source file includes `dcn_3_0_3_offset.h` and this `dcn_3_0_3_sh_mask.h`.
2. Register helper macros paste a register token and field token into names like `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL__AUDIO_ENABLED_MASK`.
3. The matching `ixAZF0ENDPOINT*` indexed register id from the offset header selects the Azalia codec endpoint register, while this header supplies the bit position and bit mask.
4. MMIO or indexed-register helpers use those constants to read, update, or decode endpoint audio state.

Because this range is generated macro data, branch behavior, locking, ordering, and error handling are in consumers outside the chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe bit layout for hardware-visible state in Azalia codec endpoint registers.
- Consumer writes may affect HDMI/DP audio endpoint behavior: stream format selection, channel mapping, mute/enable state, HBR capability/enable, lipsync values, pin configuration defaults, ELD/sink-description data, IEC 60958 channel-status override values, hot-plug audio enable, unsolicited responses, LPIB snapshots, and format-change acknowledgement.
- Consumer reads may decode audio presence, pin sense, output-active status, audio enable state, and audio enable/disable/format-change interrupt flags.
- Endpoint 2-4 layouts are strongly repeated and appear intended to be instance-identical except for the endpoint number in the macro prefix. Endpoint 1 and endpoint 5 are only partially visible in this chunk.

## Dependencies

- Direct includes of this header are visible in:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c`
- The paired register-id/offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`, which supplies `ixAZF0ENDPOINT*_...` indexed register constants and `mmAZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_INDEX/DATA` access registers.
- The macros rely on AMD display register helper conventions such as field-mask and field-shift token pasting (`FD_MASK`, `FD_SHIFT`, `REG_FIELD`, `REG_GET`, `REG_UPDATE`, and related generated register-table macros).
- Semantic dependencies come from the HDA/Azalia and HDMI/DP audio register model: fields such as `HBR_ENABLE`, `PIN_SENSE`, `LPIB`, IEC 60958 channel status, and sink-description data are interpreted according to that hardware contract.
- This file is generated for DCN 3.0.3; nearby generated headers for other DCN/DCE versions have similar blocks, but numeric masks and available fields must be treated as ASIC-specific.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can cause consumers to update the wrong hardware bit without causing a compile error.
- Each `__SHIFT` value must match its corresponding `_MASK` bit range. Many fields are packed into byte or nibble lanes, so off-by-four or off-by-eight errors are plausible copy/regeneration hazards.
- Endpoint instance prefixes must remain exact. Accidentally copying an endpoint 2 macro name into endpoint 3 or endpoint 4 would compile only if the expected macro is still present, but any register table using token pasting would target the wrong field definition or fail to compile.
- Repeated endpoint blocks are intentionally near-identical. Diff tools should treat the endpoint number as the expected changing component, but still verify that endpoint 2-4 field sets remain synchronized.
- The chunk boundaries split logical register definitions. Endpoint 1 `AUDIO_DESCRIPTOR7` shift definitions are outside this range while its masks are inside; endpoint 5 `PIN_CONTROL_CODEC_CS_OVERRIDE_0` starts inside this range and continues after line 32100.
- Several mask names include a field named `MASK`, producing identifiers like `AUDIO_ENABLED_MASK_MASK`. This is intentional generated naming for a hardware field named `AUDIO_ENABLED_MASK`; cleanup scripts must not simplify it.
- The `L` suffix on mask constants is part of the generated C macro style. Removing it could change type behavior in some preprocessor expressions on unusual build targets.

## Unresolved Cross-Chunk References

- Lines before 29731 contain the start of endpoint 1 and the `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR7` shift definitions; this chunk only sees that register's three mask macros.
- Lines after 32100 contain the rest of `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0`, followed by endpoint 5 channel-status override registers and later endpoint 5 pin/audio status fields.
- The matching `ixAZF0ENDPOINT*` indexed register constants and endpoint index/data MMIO registers are outside this chunk in `dcn_3_0_3_offset.h`.
- Actual read/write paths for these fields are outside this generated header. This chunk alone cannot determine which endpoint fields are programmed by DCN 3.0.3 resource setup, IRQ handling, DMUB code, or audio-specific helpers.
- The hardware-generation source that produced this header is not present in the chunk, so field availability, reserved bits, and endpoint-count rationale must be verified against generated-register sources or adjacent chunks.
