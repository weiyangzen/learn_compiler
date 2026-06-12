# Chunk Research: chunk_1936ca19825f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 4431-6601

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) used by AMD display and audio register access code.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or include-guard boundaries. It starts in the middle of the `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` field list, covers the rest of Azalia input endpoints 1 through 7, covers HDMI/DP-style audio descriptor fields, and then moves into DCCG clocking, DTO, gate-control, time-base, performance monitor, and OTG pixel-rate bitfields. It ends mid-register in `OTG1_PIXEL_RATE_CNTL`, after the `DPDTO1_ENABLE_STATUS_MASK` definition.

## APIs And Data Defined

- The public API surface is the set of `#define` macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode the starting bit position for a field. `*_MASK` macros encode the field mask as a 32-bit hexadecimal value with an `L` suffix.
- These macros are intended to be paired with matching register offset macros from `dcn_3_5_0_offset.h` and consumed by AMD display register helper macros that pack, mask, update, or decode MMIO register fields.
- The Azalia input endpoint block repeats a common register shape for endpoints 1-7. Endpoint 1 is partial because its first `AUDIO_WIDGET_CAPABILITIES` shifts are in the previous chunk; endpoints 2-7 are complete within this chunk.
- Audio descriptor macros cover `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each exposing `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and `SUPPORTED_FREQUENCIES_STEREO` fields.
- Immediate-command macros expose write fields for `AZENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_{DATA,INDEX}` and `AZINPUTENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_{DATA,INDEX}`.
- DCCG/display-clock macros cover PHY PLL pixel-clock resync controls, DP DTO DBUF enables, DSCCLK DTO phase/modulo parameters, DPREFCLK/REFCLK/SOCCLK/DISPCLK/SYMCLK clock-gating turn-on/off delays, DCCG gate-disable controls, stream/symbol/DTB clock source selection and enables, perfmon enable/run/mode fields, display sleep/time-base controls, and pixel-rate DTO controls.
- The chunk includes the start of per-OTG pixel-rate fields for `OTG0_PIXEL_RATE_CNTL`, `DP_DTO0_PHASE`, `DP_DTO0_MODULO`, `OTG0_PHYPLL_PIXEL_RATE_CNTL`, and the first part of `OTG1_PIXEL_RATE_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through call sites that select or update hardware fields.

Typical consuming flow:

1. DCN 3.5.0 display code includes this header and the matching offset header.
2. Register-table macros paste symbolic register and field names into `mm<REGISTER>`, `<REGISTER>__<FIELD>__SHIFT`, and `<REGISTER>__<FIELD>_MASK`.
3. Helpers build masked values, commonly by shifting a value by the `__SHIFT` amount and applying the `_MASK`.
4. MMIO helpers write or update the register field, causing hardware-side effects in audio endpoint configuration, unsolicited-response reporting, clock source selection, gate control, DTO programming, perf monitoring, or OTG pixel-rate control.

Because this is a generated bitfield contract, incorrect values do not create local C control-flow bugs; they route later read-modify-write operations to the wrong bit positions.

## State And Data Effects

- The chunk has no mutable program state and performs no I/O.
- Its constants describe hardware register layout. Consumers use them to mutate hardware state via MMIO.
- Audio endpoint state affected by consumers includes converter stream format, stream/channel ID routing, digital converter flags, supported formats/rates, pin widget capabilities, pin sensing, unsolicited response configuration, multichannel enable/mute/channel IDs, HBR enable/capability reporting, hot-plug audio enable, LPIB snapshots, input status, and audio infoframe fields.
- Audio descriptor state affected by consumers includes maximum channel count and supported sample-frequency bytes used for audio capability reporting.
- Clocking and DCCG state affected by consumers includes PHY PLL pixel-clock resync, deep-color DTO status/control fields, DP DTO DBUF enables, DSC clock DTO parameters, reference clock source selection, DCCG deep-sleep/GTC DTO values, symbol and DTB clock enables, root/local gate-disable bits, clock-gating timing delays, time-base divisors, and performance counter selection/enables.
- OTG/DTO state affected by consumers includes pixel-rate source selection, DTBCLK/DP DTO enables, DTO enable statuses, add/drop pixel controls, pipe DTO source selection, DIO FIFO error fields, DP DTO0 phase/modulo, and OTG0 PHY PLL pixel-rate source selection.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; it supplies register offsets and base indexes for the symbolic registers named here.
- Consumers are expected in AMD DCN 3.5 display, audio, clock, DCCG, and resource code through generated register tables and helper macros such as field-update/read helpers. This chunk alone does not identify every call site.
- Azalia/HDA audio behavior depends on the larger display-audio implementation and on hardware codec verb handling; this header only defines field locations.
- DCCG and OTG pixel-rate behavior depends on clock-manager and display-clock code that computes DTO phase/modulo values and selects valid clock sources.
- Register field meanings are tied to AMD's generated ASIC register database. The generator/source database is not present in this chunk.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers depend on the register and field names matching the generated table shape.
- Each `__SHIFT` value must correspond to its companion `_MASK`. A wrong shift or mask can silently corrupt adjacent fields during read-modify-write operations.
- Repeated Azalia endpoint blocks should remain structurally consistent across endpoints, except where the chunk boundary cuts endpoint 1. Copying a field from the wrong endpoint number would compile but program the wrong register table entry.
- Several masks intentionally cover multi-bit fields, such as channel IDs, channel allocation, configuration defaults, clock source selections, perfmon OTG selection, time-base divisors, and DIO error counts. A validator must not assume every mask is a single bit.
- Full-width masks such as `0xFFFFFFFFL` are intentional for raw data, LPIB, timer snapshot, DTO, and status readback fields.
- High-bit masks such as `0x80000000L` are used for fields like presence detect, infoframe valid, audio enabled, and DISPCLK change-forward-correction disable. Consumers must use unsigned-safe arithmetic when combining field values.
- DCCG gate-disable and clock-enable fields are hardware-control bits; inversion of enable/disable semantics is a risk at the call-site level even though the macro names are clear.
- The range begins and ends in the middle of logical register groups, so chunk-local completeness checks will falsely flag missing companions for endpoint 1's earlier shifts and `OTG1_PIXEL_RATE_CNTL`'s later masks.

## Unresolved Cross-Chunk References

- Lines before 4431 contain the earlier `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` shift definitions and possibly the preceding endpoint 0/1 context.
- Lines after 6601 contain the remaining `OTG1_PIXEL_RATE_CNTL` masks and likely additional OTG/DTO pixel-rate register fields.
- The matching register offsets, base indexes, and instance mappings are outside this chunk in `dcn_3_5_0_offset.h`.
- The generated register database that justifies field widths, reserved bits, and per-ASIC differences is not visible here.
- The implementation code that decides when to program Azalia endpoint fields, DCCG clocking fields, and OTG pixel-rate fields is outside this header slice.
