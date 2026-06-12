# Chunk Research: chunk_c4db9fd5b230_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 4418-6589

## Scope

This chunk is a data-only slice of the generated DCN 3.5.1 register shift/mask header. It contains `#define` constants for AMD display audio Azalia input endpoint indexed registers and DCCG clock/pixel-rate registers. It has no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries.

The requested range contains 2,172 visible macro definitions: 1,083 `__SHIFT` macros and 1,089 `_MASK` macros. The mismatch is expected because the range starts in the middle of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, after several shift definitions and early masks from that register were defined in the previous chunk.

The chunk begins at line 4418 with the remaining masks for input endpoint 1 converter audio-widget capabilities and ends at line 6589 with `DP_DTO1_MODULO__DP_DTO1_MODULO_MASK`. The next line begins `OTG1_PHYPLL_PIXEL_RATE_CNTL`, so the OTG1 pixel clock/DTO family is split across the chunk boundary.

## APIs And Data Defined

The public API is a generated macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted register mask, usually with an `L` integer suffix.
- Register and field names are part of the compile-time interface consumed by AMD display register helper macros through token pasting.

Major Azalia/HDA display-audio input endpoint groups:

- `AZF0INPUTENDPOINT1`: line 4418 starts inside converter `AUDIO_WIDGET_CAPABILITIES` masks, then covers converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget input enable, multichannel enable groups 0-7, HBR, channel allocation, hot-plug control, forced unsolicited response, default configuration, LPIB snapshot/value/timer, input status/control, and input infoframe fields.
- `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7`: complete repeated input endpoint blocks with the same converter and input-pin register layout as endpoint 1.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`: repeated audio descriptor field masks for descriptor bytes used by HDMI/DP audio capability reporting.
- `AZENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_DATA` and `_INDEX`, plus `AZINPUTENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA` and `_INDEX`: full-width immediate command/index data fields for endpoint command interfaces.

Important repeated endpoint fields include:

- Converter format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, and `STREAM_TYPE`.
- Converter digital fields: `DIGEN`, validity/configuration/professional/copy/non-audio flags, channel-status `CC`, and `KEEPALIVE`.
- Pin capability fields: impedance sense, jack detection, headphone/output/input capability, HDMI/DP indicators, VREF control, and EAPD capability.
- Pin control fields: unsolicited response tag/enable, input pin sense, input widget enable, channel allocation, HBR capability/enable, hot-plug audio state, default configuration nibbles/fields, and infoframe channel/count/validity fields.
- Multichannel fields: two packed registers expose channels 0-3 and 4-7 with per-lane enable, mute, and four-bit channel ID subfields.

Major DCCG and display-clock groups:

- PHY and stream clock controls: `PHYPLLA_PIXCLK_RESYNC_CNTL` through `PHYPLLE_PIXCLK_RESYNC_CNTL`, `DPSTREAMCLK_CNTL`, `SYMCLK32_SE_CNTL`, `SYMCLK32_LE_CNTL`, and `DTBCLK_P_CNTL`.
- DTO and divider controls: `DP_DTO_DBUF_EN`, `DSCCLK0_DTO_PARAM` through `DSCCLK3_DTO_PARAM`, `DCCG_DS_DTO_INCR`, `DCCG_DS_DTO_MODULO`, `DCCG_GTC_DTO_INCR`, `DCCG_GTC_DTO_MODULO`, `DP_DTO0_PHASE`, `DP_DTO0_MODULO`, `DP_DTO1_PHASE`, `DP_DTO1_MODULO`, and `OTG_PIXEL_RATE_DIV`.
- Clock gating and CGTT controls: `DPREFCLK_CGTT_BLK_CTRL_REG`, `REFCLK_CGTT_BLK_CTRL_REG`, `DISPCLK_CGTT_BLK_CTRL_REG`, `SOCCLK_CGTT_BLK_CTRL_REG`, `SYMCLK_CGTT_BLK_CTRL_REG`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`, `DCCG_GATE_DISABLE_CNTL4`, and `DCCG_GATE_DISABLE_CNTL5`.
- Status, timing, and performance controls: `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`, `DCCG_DS_CNTL`, `DCCG_DS_HW_CAL_INTERVAL`, `DPREFCLK_CNTL`, `DCCG_GTC_CNTL`, `DCCG_GTC_CURRENT`, `MILLISECOND_TIME_BASE_DIV`, `MICROSECOND_TIME_BASE_DIV`, `DISPCLK_FREQ_CHANGE_CNTL`, `DC_MEM_GLOBAL_PWR_REQ_CNTL`, `DCCG_CAC_STATUS`, and `DCCG_DISP_CNTL_REG`.
- OTG pixel-rate controls: `OTG0_PIXEL_RATE_CNTL`, `OTG0_PHYPLL_PIXEL_RATE_CNTL`, `OTG1_PIXEL_RATE_CNTL`, and the opening DTO phase/modulo pair for OTG1/DP DTO1.

## Control Flow

There is no direct runtime control flow in this chunk. It provides compile-time constants used by runtime code that reads and writes hardware registers.

The typical consuming flow is:

1. DCN 3.5.1 display code includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h` file.
2. Register helper macros combine an offset macro such as `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` or `regOTG0_PIXEL_RATE_CNTL` with matching field `__SHIFT` and `_MASK` macros from this file.
3. Runtime code performs indexed-register or MMIO reads/writes using those generated constants.
4. Hardware state changes or is decoded for display audio input endpoint setup, audio stream/channel mapping, infoframe reporting, hot-plug/unsolicited response behavior, LPIB snapshots, display clock gating, DTO programming, pixel-rate selection, and performance monitoring.

Incorrect constants in this chunk can therefore redirect runtime behavior without changing any C control-flow syntax. A wrong mask or shift may make a consumer branch on the wrong status bit, program the wrong clock gate, encode the wrong audio stream format, or poll the wrong enable/status field.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- The Azalia input endpoint macros describe hardware-visible state for DCN display-audio input converter and input pin widgets.
- Consumer writes can affect converter format, stream ID, channel ID, digital converter flags, input pin enablement, multichannel lane enable/mute/channel assignment, HBR enablement, hot-plug audio enablement, forced unsolicited response payloads, default configuration, LPIB snapshot locking, and input status unsolicited-response enables.
- Consumer reads can observe audio widget/pin capabilities, supported stream formats and size/rates, pin sense and presence detect, channel allocation, HBR capability, hot-plug audio state, LPIB values, input activity, channel layout, infoframe bytes, and infoframe validity.
- The DCCG macros describe hardware state for display clock generation, gating, clock turn-on/turn-off delays, DTO phase/modulo values, stream clock source selection, pixel-rate source selection, FIFO/error/status bits, global timer counters, and performance monitor enable/selection fields.
- Several fields are full-register values with masks such as `0xFFFFFFFFL`; many others are sparse single-bit flags or packed nibbles/bytes. Masks are already positioned and should not be treated as unshifted widths.

## Dependencies

- The closest companion header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`, which supplies the matching indexed-register offsets and MMIO register offsets. Examples visible there include `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `regDPSTREAMCLK_CNTL`, `regDCCG_GATE_DISABLE_CNTL5`, `regOTG0_PIXEL_RATE_CNTL`, `regOTG1_PIXEL_RATE_CNTL`, and `regDP_DTO1_MODULO`.
- Direct include consumers found in this tree are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`.
- Consumers depend on AMD display register access helpers that paste register and field tokens into exact `*_MASK` and `*__SHIFT` identifiers. The macro names are therefore an API, not just documentation.
- The Azalia endpoint field semantics depend on the HDA/display-audio indexed register model. The DCCG field semantics depend on the DCN display clock generator and OTG pixel-rate hardware.
- Similar field families exist in neighboring ASIC generation headers, but this file is the DCN 3.5.1-specific generated contract.

## Risks And Invariants

- Exact generated-register fidelity is the primary invariant. Numeric errors compile cleanly but can silently corrupt hardware programming.
- Shift/mask pairs must agree. For example, high-bit fields at shift `0x1f` must use masks such as `0x80000000L`, and packed multichannel ID nibbles must stay aligned to bits 4, 12, 20, and 28.
- Endpoint instance prefixes must remain consistent. A copied `AZF0INPUTENDPOINT6` macro in an endpoint 7 block would direct token-pasted consumers to the wrong hardware endpoint.
- The repeated input endpoint layout is intentionally duplicated. Apparent repetition is not dead code; each endpoint prefix selects a distinct indexed endpoint instance.
- DCCG gate-disable fields are active control bits. Confusing enable/status fields with gate-disable fields can invert intended clock behavior in consumers.
- DTO and pixel-rate fields are timing-sensitive. Wrong `PHASE`, `MODULO`, source-select, add/drop pixel, or enable-status masks can produce display timing or audio/video synchronization failures.
- Status and control fields may have hardware side effects not encoded in the macro name, such as lock, force, status, run, reset, and error-detection bits. This header only gives bit layout, not legal write ordering or clear semantics.
- Manual edits are high risk unless regenerated from the authoritative register database and cross-checked against the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 4418 contain the shift definitions and early masks for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`. This chunk only contains that register's final six masks.
- The earlier file region contains the include guard, license, top-level Azalia controller fields, output endpoint blocks, input endpoint 0, and the start of input endpoint 1.
- Lines after 6589 continue the OTG1 pixel-rate family with `OTG1_PHYPLL_PIXEL_RATE_CNTL`, then likely continue into later OTG pixel-rate/DTO definitions and the rest of the generated DCN 3.5.1 shift/mask file.
- Absolute register addresses, indexed endpoint index/data register addresses, and base-index metadata are outside this chunk in `dcn_3_5_1_offset.h`.
- Runtime policy for when these audio endpoint and DCCG fields are read or written is outside this generated header in DCN 3.5.1 display, IRQ, DMUB, and resource code.
