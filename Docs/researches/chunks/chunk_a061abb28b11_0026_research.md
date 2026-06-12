# Chunk Research: chunk_a061abb28b11_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 61628-62433

## Scope

This chunk is the final slice of the generated AMD DCN 3.0.2 register shift/mask header. It contains only preprocessor macro definitions and register-group comments for Azalia F0 codec input endpoint register fields. There are no C functions, structs, enums, storage declarations, branches, or loops.

The range starts in the tail of `AZF0INPUTENDPOINT4`, immediately after the earlier fields for `INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`. It then finishes endpoint 4 LPIB/status/infoframe definitions, defines complete repeated blocks for `addressBlock: azf0inputendpoint5_inputendpointind`, `addressBlock: azf0inputendpoint6_inputendpointind`, and `addressBlock: azf0inputendpoint7_inputendpointind`, and ends with the file-level closing `#endif`.

## APIs And Exported Surface

The exported surface is a set of C preprocessor constants used by AMD GPU/DCN code to compose and decode register values:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted mask for the same field.
- Comments such as `//AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` delimit logical hardware registers.

Endpoint 4 coverage is partial and includes the last visible pin-control groups: `LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `INPUT_STATUS_CONTROL`, and `INFOFRAME`.

Endpoint 5, endpoint 6, and endpoint 7 each expose the same generated register-field pattern:

- Input converter capability and format fields: audio widget capabilities, converter format channel/sample/rate fields, channel and stream IDs, digital converter flags, stream format capability, and supported size/rate capability fields.
- Input pin parameter fields: audio widget capabilities and pin capabilities such as impedance sense, jack detection, input/output capability, HDMI, DP, VREF control, and EAPD capability.
- Input pin control fields: unsolicited response, input pin sense, widget input enable, multichannel enable banks 0-3 and 4-7, HBR capability/enable, channel allocation, hot-plug control, forced unsolicited response payload, configuration default, LPIB snapshot controls, LPIB counters, input status, and HDMI/DP audio infoframe fields.

The final endpoint 7 macros before the header guard close are `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME__CHANNEL_COUNT`, `CHANNEL_ALLOCATION`, `INFOFRAME_BYTE_5`, and `INFOFRAME_VALID` shift/mask pairs.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is the only compile-time flow: any translation unit that includes this header receives these macro definitions after the preprocessor expands the file.

The generated ordering is regular: address-block comment, register comment, all `__SHIFT` macros for that register, then all `_MASK` macros for that register. This ordering is not semantically required by the preprocessor, but it is important for generated-header auditability and for matching masks to shifts during manual review.

## State And Data Model

The chunk models hardware register state as constants rather than C objects. The state being described is per-input-endpoint Azalia codec state for DCN 3.0.2 hardware.

Visible field classes include:

- Single-bit control/status fields such as `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `KEEPALIVE`, `INPUT_ACTIVITY`, unsolicited-response enable, multichannel enable/mute bits, HBR enable, clock-gating disable, audio enabled, LPIB snapshot lock, and infoframe valid.
- Small packed fields such as channel IDs, stream IDs, bits per sample, sample base divisor/multiple/rate, channel layout, widget type, configuration-default nibbles, and port connectivity.
- Byte or wider fields such as channel allocation, VREF control, unsolicited-response payload, supported audio rates and bits, cyclic buffer wrap count, and IEC/channel-status-like `CC`.
- Full 32-bit values for stream formats, LPIB, and LPIB timer snapshots.

Endpoint prefixing is the only namespace separation among identical layouts. For example, endpoint 5 and endpoint 7 define equivalent `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2` fields but under different `AZF0INPUTENDPOINT5_` and `AZF0INPUTENDPOINT7_` prefixes.

## Dependencies And Integration

This header chunk depends on the surrounding generated AMD ASIC register headers for actual register addresses and register access helpers. By itself it provides only field positions and masks. The companion address/register definitions are expected elsewhere in the same `asic_reg/dcn` generated header set.

Likely consumers are DCN display audio paths that program or inspect Azalia/HD-audio input endpoint hardware for HDMI/DP audio. The field names expose integration points for:

- Stream setup through converter format, channel ID, stream ID, and digital converter flags.
- Pin and sink capability reporting through audio widget, pin capability, HBR, HDMI, DP, and configuration-default fields.
- Runtime status/interrupt-style behavior through input activity, unsolicited response, presence detect, hot plug, LPIB snapshot, and infoframe validity fields.
- Multichannel routing through paired enable/mute/channel-ID banks for channels 0-7.

The `addressBlock: azf0inputendpoint*_inputendpointind` comments are the visible link between these shift/mask macros and generated address-block organization.

## Risks

The main risk is generated data correctness. A wrong mask or shift will compile cleanly and may cause downstream code to touch the wrong hardware bits. The repeated endpoint blocks make generation errors easy to miss because most lines differ only by endpoint number.

Chunk boundary risk exists at the start. Line 61628 is only the final `PORT_CONNECTIVITY_MASK` for endpoint 4 configuration defaults; the matching endpoint 4 shifts and earlier masks are in the previous chunk. Any merged analysis must avoid treating endpoint 4 as complete based on this slice alone.

Several masks use high-bit or all-bit `L`-suffixed constants, including `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Kernel code normally handles these through fixed-width register helpers, but signed `long` promotion or signed intermediate arithmetic in consumers would be risky.

There is no type safety tying a given shift to its matching mask or endpoint. Mixing endpoint prefixes or fields from adjacent logical registers remains a compile-time-valid caller bug.

## Unresolved Cross-Chunk References

- Previous chunk content is needed to reconstruct the full `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` group and all earlier endpoint 4 input converter/pin definitions.
- Earlier chunks are needed to determine how endpoint 0 through endpoint 4 layouts compare with the complete endpoint 5-7 layouts visible here.
- No next chunk is required for this file: line 62433 is the closing `#endif`, so endpoint 7 `INFOFRAME` is the final visible register group in `dcn_3_0_2_sh_mask.h`.
- Consumer code and companion address headers are outside this chunk, so actual read/write call sites, register offsets, and validation tests remain unresolved at chunk level.
