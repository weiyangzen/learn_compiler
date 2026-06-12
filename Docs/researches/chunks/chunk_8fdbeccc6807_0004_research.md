# Chunk Research: chunk_8fdbeccc6807_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 7221-9707

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header slice. It does not define executable functions, data objects, structs, or inline helpers. Its API surface is preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these macros with register addresses from companion `*_offset.h` headers and register access helpers elsewhere in the AMDGPU DC display stack. The macros encode bit positions and bit masks for HDA/Azalia audio codec endpoints, legacy VGA display control, DCCG clock-generation controls, DFS display clock divider controls, and the opening fields of DC perfmon0 counter control.

## APIs and Macro Families

### Tail of `AZF0INPUTENDPOINT7` input-pin codec fields

Lines 7221-7399 continue the seventh F0 Azalia input endpoint. Visible registers cover input pin audio widget capabilities, pin capabilities, unsolicited response control, input pin sense, widget input enable, multichannel enables for channels 0-7, HBR capability/enable, channel allocation, hot-plug audio enable state, forced unsolicited response payloads, default configuration response fields, LPIB snapshot/timer state, input activity/status interrupts, and audio infoframe fields.

Important fields include `AUDIO_CHANNEL_CAPABILITIES`, `INPUT_AMPLIFIER_PRESENT`, `UNSOLICITED_RESPONSE_CAPABILITY`, `DIGITAL`, `POWER_CONTROL`, `TYPE`, `HDMI`, `DP`, `TAG`, `ENABLE`, `PRESENCE_DETECT`, `IN_ENABLE`, `MULTICHANNEL*_ENABLE`, `MULTICHANNEL*_MUTE`, `MULTICHANNEL*_CHANNEL_ID`, `HBR_CAPABLE`, `HBR_ENABLE`, `AUDIO_ENABLED`, `PORT_CONNECTIVITY`, `LPIB`, `INPUT_ACTIVITY`, `CHANNEL_LAYOUT`, and `INFOFRAME_VALID`.

The chunk begins after related `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_CONVERTER_*` fields in the previous chunk, so the full endpoint context is cross-chunk.

### `azendpoint_descriptorind` audio descriptor fields

Lines 7434-7562 define `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`. Each descriptor exposes speaker allocation, audio format code, channel count, sample rates, byte-3 payload, maximum bit rate, and bits-per-sample style fields. These are compact, repeated descriptor macros likely used to publish EDID/audio capability payloads through Azalia codec verbs.

### VGA/MMHUBBUB display decode fields

Lines 7563-7913 cover legacy VGA memory and display control. The first address block is indexed `dce_dc_mmhubbub_vga_dispdec[72..76]` and includes `VGA_MEM_WRITE_PAGE_ADDR` and `VGA_MEM_READ_PAGE_ADDR`. The following unindexed block defines:

- render/sequencer reset controls: `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`
- mode and memory surface controls: `VGA_MODE_CONTROL`, `VGA_SURFACE_PITCH_SELECT`, `VGA_MEMORY_BASE_ADDRESS`, `VGA_DISPBUF*_SURFACE_ADDR`, `VGA_MEMORY_BASE_ADDRESS_HIGH`
- HDP/cache/test/QoS controls: `VGA_HDP_CONTROL`, `VGA_CACHE_CONTROL`, `VGA_TEST_CONTROL`, `VGA_QOS_CTRL`
- per-display VGA controls: `D1VGA_CONTROL` through `D6VGA_CONTROL`
- status/interrupt registers: `VGA_STATUS`, `VGA_INTERRUPT_CONTROL`, `VGA_STATUS_CLEAR`, `VGA_INTERRUPT_STATUS`
- classic VGA indexed/data registers: `CRTC8_IDX`, `CRTC8_DATA`, `SEQ8_IDX`, `SEQ8_DATA`, `GRPH8_IDX`, `GRPH8_DATA`, `ATTR*`, `DAC_*`, `GEN*`
- source muxing: `VGA_SOURCE_SELECT`

These macros expose state bits for VGA access status, display switching, auto-triggering, sequencer reset blanking, per-CRTC VGA enable/timing selection, memory disable/soft reset, cache invalidation, and surface addressing.

### HDA immediate command interfaces

Lines 7915-7929 define output and input immediate-command data/index fields for `AZENDPOINT0` and `AZINPUTENDPOINT0`. These are broad write fields: data is 32 bits and index is 17 bits. They form a low-level command transport surface for Azalia endpoint register access rather than semantic codec fields.

### DCCG display clock-generation fields

Lines 7933-8932 are the largest visible API region. They define DCCG/DISPDEC clocking controls:

- PHY pixel-clock resync: `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL`
- DP/DTB DTO enable and parameter registers: `DP_DTO_DBUF_EN`, `DP_DTO[0-3]_PHASE`, `DP_DTO[0-3]_MODULO`, `DTBCLK_DTO*_PHASE`, `DTBCLK_DTO*_MODULO`, `DTBCLK_DTO_DBUF_EN`
- DSC/DPP clock DTO params: `DSCCLK[0-3]_DTO_PARAM`, `DPPCLK[0-3]_DTO_PARAM`, `DSCCLK_DTO_CTRL`, `DPPCLK_DTO_CTRL`
- CGTT and gate disable controls: `DPREFCLK_CGTT_BLK_CTRL_REG`, `DISPCLK_CGTT_BLK_CTRL_REG`, `SOCCLK_CGTT_BLK_CTRL_REG`, `SYMCLK_CGTT_BLK_CTRL_REG`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`, `DCCG_GATE_DISABLE_CNTL3`, `DCCG_GATE_DISABLE_CNTL4`, `DCCG_GATE_DISABLE_CNTL5`
- display and DPP frequency transition controls: `DISPCLK_FREQ_CHANGE_CNTL`, `MILLISECOND_TIME_BASE_DIV`, `MICROSECOND_TIME_BASE_DIV`
- OTG pixel-rate controls: `OTG[0-3]_PIXEL_RATE_CNTL`, `OTG[0-3]_PHYPLL_PIXEL_RATE_CNTL`, `OTG_PIXEL_RATE_DIV`
- symbol/HDMI/PHY clock controls: `SYMCLK[A-E]_CLOCK_ENABLE`, `FORCE_SYMCLK_DISABLE`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `HDMISTREAMCLK0_DTO_PARAM`, `PHY[A-E]SYMCLK_CLOCK_CNTL`
- audio DTO controls: `DCCG_AUDIO_DTO_SOURCE`, `DCCG_AUDIO_DTO[0-1]_PHASE`, `DCCG_AUDIO_DTO[0-1]_MODULE`, `DCCG_AUDIO_DTBCLK_DTO_PHASE`, `DCCG_AUDIO_DTBCLK_DTO_MODULO`
- vsync counter/latch controls: `DCCG_VSYNC_OTG[0-5]_LATCH_VALUE`, `DCCG_VSYNC_CNT_CTRL`, `DCCG_VSYNC_CNT_INT_CTRL`
- misc: `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`, `DCCG_GLOBAL_FGCG_REP_CNTL`, `DC_MEM_GLOBAL_PWR_REQ_CNTL`, `DCCG_CAC_STATUS`, `DCCG_CAC_STATUS2`, `DCCG_SOFT_RESET`, `DMCUBCLK_CNTL`, `DCE_VERSION`, `DCCG_GTC_*`

The naming shows repeated lane/channel patterns. For example, OTG0-OTG3 pixel-rate controls share the same fields with numeric suffixes: pixel-rate source, DTBCLK DTO enable/status, DP DTO enable/status, add/drop pixel, pipe DTO source select, DIO FIFO error, and DIO error count.

### DFS display clock divider

Lines 8936-8958 define `DENTIST_DISPCLK_CNTL` in `dce_dc_dccg_dccg_dfs_dispdec`. It exposes DISPCLK/DPPCLK divider fields and handshaking bits: write divider, read divider, change mode, change toggle, done toggle, and change-done status. This is the only visible DFS register in this chunk.

### Azalia F2 root, output endpoint, and input endpoint fields

Lines 8960-9698 define Azalia F2 codec-indirect registers:

- Root/function-level codec parameters: vendor/device ID, revision ID, subordinate node count, power state set/actual, subsystem ID bytes, converter synchronization, reset, group type, supported size/rates, stream formats, and power-state capability flags.
- Output converter controls: converter format fields, channel/stream ID, digital converter flags (`DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`), stripe control/capability, ramp rate, GTC embedding, audio widget capabilities, supported size/rates, and stream formats.
- Output pin controls: connection list, widget output enable, unsolicited response, pin sense, configuration default fields and byte-sliced variants, speaker allocation, channel allocation, down-mix info, audio descriptor and descriptor data, multichannel enables, lipsync, HBR, sink info index/data, multichannel mode, channel-status override bytes, association info, output status, LPIB snapshot/timer, coding type, format change status, wireless display identification, remote keepalive, pin widget capabilities, pin capabilities, and connection-list length.
- Input converter and input pin controls: input converter format/channel-stream/digital-converter fields, input converter widget capabilities/rates/formats, input pin widget enable, unsolicited response, pin sense, configuration default fields and byte-sliced variants, channel allocation, separate multichannel enables 0-7, HBR, LPIB snapshot/timer, input status, infoframe, channel status low/high, input pin widget capabilities, and input pin capabilities.

These macros have companion value enums in `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h` for many `AZALIA_F2_CODEC_*` fields, so semantic values are not fully represented in this mask header.

### Opening of DC perfmon0 fields

Lines 9700-9707 start `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and define only the first six `DC_PERFMON0_PERFCOUNTER_CNTL` shift macros visible in this chunk: event select, cvalue select, increment mode, hardware control select, run-enable mode, and count-off-start-disable. The corresponding remaining shifts and masks continue after line 9707 and are unresolved in this chunk.

## Control Flow

There is no runtime control flow in this slice. The effective control flow is compile-time symbol selection:

1. Driver source includes the DCN 3.1.4 generated register headers.
2. Code selects a register address macro from offset headers and a field macro from this shift/mask header.
3. Register helper macros/functions shift values by `__SHIFT`, mask them with `_MASK`, and issue MMIO or indirect-register operations.

The visible register fields imply runtime flows outside this header:

- Azalia codec verb handling and HDMI/DP audio setup read or write the codec, converter, pin, ELD/descriptor, HBR, channel status, LPIB, infoframe, and unsolicited response fields.
- DCCG code programs display/audio DTO phase and modulo registers, gates and ungates clock roots, observes frequency-change done bits, and selects OTG/PHY/DP/DTB clock sources.
- VGA compatibility paths configure memory apertures, CRTC/VGA muxing, render controls, reset blanking, and interrupt/status bits.
- Perfmon setup uses the `DC_PERFMON0_PERFCOUNTER_CNTL` fields started at the chunk boundary.

## State

This header itself stores no mutable state. It defines bit layouts for hardware state held in DCN registers.

State represented by the macros includes:

- Audio codec state: codec power, reset, IDs, converter stream formats, channel stream IDs, channel status, keepalive, GTC embedding, HBR, multichannel mapping, LPIB counters, presence detect, speaker/channel allocation, audio descriptors, input activity, and infoframe validity.
- VGA state: memory page selection, surface addresses, VGA mode selection, per-display VGA enable/rotate/timing selection, sequencer reset behavior, status and interrupt latches, cache/HDP/reset controls, and source selection.
- Clock state: DISPCLK/DPPCLK/DSCCLK/DP/DTB/audio DTO phase/modulo, gate-disable bits, CGTT turn-on/off delays, soft reset bits, frequency-change handshakes, OTG pixel-rate source/adjustment/error fields, PHY/SYM/HDMI clock source and enable bits, vsync latch/counter values, time-base divisors, GTC DTO values, and DMCUB clock source.
- Perfmon state: counter event/control fields at the end boundary, with masks and additional fields continuing in the next chunk.

## Dependencies

Visible dependencies are compile-time and hardware-contract oriented:

- This file depends on exact DCN 3.1.4 register specifications. Any mismatch changes how AMDGPU programs hardware fields.
- The macros are used with register address definitions, usually from generated `dcn_3_1_4_offset.h` and related ASIC register headers in the same include tree.
- Runtime code typically consumes the masks through AMDGPU/DC register helper macros such as field update/read helpers, not directly as standalone logic.
- `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h` contains semantic enum values for many `AZALIA_F2_CODEC_*` fields visible here.
- Adjacent ASIC versions, such as other `dcn_*_sh_mask.h` files, contain analogous macro families; changes need version-specific care.

## Risks

- Because the file is generated and consumed by macro name, renaming, deleting, or manually reformatting macros can break compile-time register access.
- Incorrect masks or shifts can silently program the wrong hardware bits. High-risk areas include clock gating/DTO controls, soft reset bits, VGA memory control, and Azalia HBR/channel-status fields because they affect display timing, audio stream validity, or legacy display access.
- Several repeated numeric patterns are easy to confuse manually: OTG0-OTG3, DPPCLK0-DPPCLK3, DSCCLK0-DSCCLK3, DTBCLK_DTO0-DTBCLK_DTO3, multichannel 0-7, and PHY/SYM clock lanes A-E/G.
- There are near-duplicate channel-pair and single-channel multichannel register layouts in the Azalia F2 pin section; a consumer must distinguish paired registers like `MULTICHANNEL01_ENABLE` from single-channel registers like `MULTICHANNEL1_ENABLE`.
- The line range cuts through logical register groups at both ends. A chunk-local review cannot verify completeness of the `AZF0INPUTENDPOINT7` input converter context before line 7221 or the `DC_PERFMON0_PERFCOUNTER_CNTL` masks after line 9707.

## Unresolved Cross-Chunk References

- Lines before 7221 contain the preceding `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_CONVERTER_*` definitions. The chunk starts at input pin widget capabilities, so the full endpoint 7 converter-to-pin relationship must be resolved from the previous chunk.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` appears at line 7391 and its complete field set is visible, but it belongs to a larger repeated endpoint family likely defined for endpoints 0-6 in earlier chunks.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` are visible here, but their address definitions and any descriptor-indexing scheme are outside this shift/mask slice.
- VGA register addresses and any ASIC-specific address-array mapping for `dce_dc_mmhubbub_vga_dispdec[72..76]` are outside this chunk.
- DCCG register address macros and runtime programming sequences are not in this header; they must be correlated with offset headers and DC clock manager code.
- The `DENTIST_DISPCLK_CNTL` divider field meanings need companion enum or clock code context to interpret legal divider encodings.
- `DC_PERFMON0_PERFCOUNTER_CNTL` is incomplete at the end of the chunk. Its remaining shifts, all masks, and following perfmon counter registers continue after line 9707.
