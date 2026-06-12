# Chunk Research: chunk_b0f3c4752010_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 47090-49670

## Scope

This chunk is part of an AMD DCN 3.2 generated register shift/mask header. It contains preprocessor `#define` constants only; there are no functions, structs, executable statements, allocation paths, locks, or runtime branches in the chunk itself. The exposed API surface is the macro namespace consumed by AMD display register access helpers, where each register field is represented by a `__SHIFT` and/or `_MASK` definition.

The chunk starts in the middle of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8` and ends in the middle of the `azinputendpoint_f2codecind` input-pin multichannel field sequence. Adjacent chunks are required to see the full enclosing generated header and the complete first/last register families.

## APIs And Macro Surface

The chunk exports register-field constants for these visible hardware blocks:

- HPO DP stream metadata for `DP_SYM32_ENC3`: `SDP_GSP_CONTROL8` through `SDP_GSP_CONTROL14`, `SDP_CONTROL`, `SDP_AUDIO_CONTROL0/1`, metadata-packet, video MSA/VBID/stream/panel-replay/CRC, memory power, and spare fields.
- HPO DP link/DPHY blocks for link encoder 0 and 1: `DP_LINK_ENC{0,1}_DP_LINK_ENC_CLOCK_CONTROL`, `DP_LINK_ENC{0,1}_DP_LINK_ENC_SPARE`, and two DPHY instances `DP_DPHY_SYM320` and `DP_DPHY_SYM321`.
- DPHY field groups for enable/reset/mode/lane count, status, SAT update, VC rate controls, SAT VC slot assignment/status, training-pattern configuration, PRBS seeds, square-pulse width, custom training symbols, error status, symbol override, and CRC configuration/status/count.
- RDPCS pipe field masks for `RDPCSPIPE0` through `RDPCSPIPE4`, specifically `RDPCSPIPE_PHY_CNTL6` fields such as `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`.
- HDA/Azalia controller command and DMA-ring definitions: CORB, RIRB, immediate command/response, DMA position base addresses, wall clock alias, and endpoint/root immediate-command windows.
- Eight Azalia output stream descriptor blocks, `AZSTREAM0` through `AZSTREAM7`, each defining stream control/status, link position, cyclic-buffer length, last valid index, FIFO size, format, BDL lower/upper addresses, and link-position aliases.
- Legacy VGA indexed register fields for sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00`-`CRT22` subset), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14` subset).
- Azalia codec output endpoint fields under `azendpoint_f2codecind`: converter format, channel/stream id, digital converter status/control, stripe, ramp, GTC embedding, widget capabilities, supported rates, stream formats, pin response/configuration, speaker/channel allocation, multichannel controls, lipsync, HBR, audio sink info, channel-status overrides, LPIB, coding/format-changed state, wireless display identification, remote keepalive, and pin capability parameters.
- Azalia descriptor/sink-info/CRC indexed blocks: `AUDIO_DESCRIPTOR0`-`13`, manufacturer/product/sink-description/port IDs, `SINK_DESCRIPTION0`-`17`, input CRC channel results, and output CRC channel results.
- Start of Azalia input endpoint fields under `azinputendpoint_f2codecind`: input converter format, channel/stream id, digital converter, input converter widget capabilities, supported rates/stream formats, input pin widget/unsolicited/pin-sense/configuration, channel allocation, and the beginning of multichannel enable fields.

The macro naming pattern is consistent: `<REGISTER>__<FIELD>__SHIFT` gives the bit offset, and `<REGISTER>__<FIELD>_MASK` gives the bit mask. Consumers normally combine these through AMD display register helper macros rather than referencing raw constants directly.

## Control Flow

There is no local control flow. The chunk participates in runtime control indirectly when included by DCN32 display source files and consumed by generated register helper tables.

Visible downstream usage in the repository shows DPHY and RDPCS fields from this macro family flowing into register access layers:

- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.h` uses `SE_SF(...)` field-table entries for `DP_DPHY_SYM320_DP_DPHY_SYM32_*` shift/mask constants.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` maps per-instance `DP_DPHY_SYM32_*` register addresses with `SRI_ARR(...)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.c` contains the operational pattern for these DPHY fields via `REG_UPDATE`, `REG_SET`, `REG_GET`, and `REG_WAIT` calls, including DPHY reset/enable, training pattern selection, SAT programming, VC-rate programming, and status waits.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.*` shows RDPCS `PHY_CNTL6` fields used for DP alternate-mode status/disable handling.

Within this header chunk, ordering is declarative rather than procedural: generated comment headers identify address blocks, followed by field definitions for each register.

## State Model

The state represented here is hardware register state, not C in-memory state. Important state categories visible in this chunk include:

- DP sideband/metadata transmission state: GSP continuous/one-shot enable, double-buffer pending, transmission pending/deadline missed, payload size, SOF reference, and line-number fields.
- DP audio and video packet state: SDP stream enable, audio packet enables, audio mute/status, VBID control, video stream enable, panel replay, CRC enable and CRC result/status fields.
- HPO DP DPHY state: DPHY enable/reset, precoder enable, mode, lane count, status, SAT/rate-update pending, VC slot and rate allocation, training-pattern generation, custom patterns, error counters/status, symbol override, and CRC controls.
- Azalia command/DMA state: CORB/RIRB read/write pointers, DMA base addresses, response interrupt count, command status, stream run/reset, stream number, interrupt enables, FIFO/error state, BDL address fields, and stream format.
- Legacy VGA register state: sequencer reset/clocking/map mask/memory mode, CRT timing registers, graphics controller mode/read/write-map fields, and attribute controller palette/control fields.
- Azalia codec endpoint state: converter stream format, channel/stream ID, digital converter flags, widget capabilities, pin sensing/configuration, speaker/channel allocation, multichannel enable/mute/channel-id, HBR capability/enable, sink information, LPIB snapshots, coding type, format-change flags, keepalive, and CRC result fields.

Because all values are compile-time constants, state correctness depends on the masks and shifts matching the hardware register specification and the companion address header for DCN 3.2.

## Dependencies

This file is guarded by `_dcn_3_2_0_SH_MASK_HEADER` and is included by DCN32-specific AMDGPU/display code such as:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`

The field constants depend conceptually on matching register-address definitions in the companion DCN 3.2 register header, plus the display core's macro-expansion helpers (`REG_SET`, `REG_UPDATE`, `REG_GET`, `SE_SF`, `SRI`, `SRI_ARR`, and related helpers). Those helpers are outside this chunk.

The generated fields also share names and layouts with adjacent ASIC-generation headers under `include/asic_reg/dcn/` and older `include/asic_reg/dce/` headers. That cross-generation repetition is useful for compatibility but raises the risk of accidentally using a field layout from the wrong ASIC generation.

## Risks

- The chunk begins at line 47090 after the opening fields for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8`; any analysis of that register is incomplete without the preceding lines.
- The chunk ends at line 49670 before the remaining input endpoint multichannel/HBR fields; any analysis of `azinputendpoint_f2codecind` is incomplete without the next chunk.
- These macros are raw hardware contracts. A one-bit error in a shift or mask can silently program the wrong hardware field through the register helpers.
- Many blocks are repeated by instance number (`DP_DPHY_SYM320/321`, `AZSTREAM0`-`7`, CRC channel 0-7, descriptor 0-13, sink description 0-17). Copy-generation mistakes are plausible and hard to detect by local C type checking.
- Several field names are generic across ASIC generations, especially VGA and Azalia names such as `SEQ00`, `AZSTREAM0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, and `AZALIA_F2_CODEC_PIN_CONTROL_HBR`. Including the wrong generation-specific header can still compile while producing wrong field masks.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on call sites treating register values as unsigned 32-bit data.
- This header has no semantic validation in the chunk. Correctness is normally validated indirectly by hardware bring-up, register-table generation, and runtime display/audio behavior.

## Unresolved Cross-Chunk References

- The complete definition of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8` starts before line 47090.
- The continuation after `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL2_ENABLE` begins after line 49670 and likely includes additional input multichannel and HBR-related fields.
- The companion address definitions for these masks are outside this chunk and must be read with the matching DCN 3.2 register header to verify full register access tables.
- Runtime behavior for DP DPHY programming is visible only through consumer files such as DCN31/DCN32 HPO link encoder sources; this chunk only defines the masks and shifts those consumers use.
- Header-level closing guards and any later generated blocks are outside this chunk.
