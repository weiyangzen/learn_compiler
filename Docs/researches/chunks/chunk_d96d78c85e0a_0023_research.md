# Chunk Research: chunk_d96d78c85e0a_0023

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 55008-57539

## Scope

This chunk is part of a generated AMD DCE 12.0 register shift/mask header. It contains preprocessor APIs only: `#define` constants for bit shifts and bit masks, grouped by register comments and address block comments. There are no C functions, structs, enums, executable statements, or include directives in this range.

The range contains 2052 `#define` lines, approximately 1027 `__SHIFT` definitions and 1071 `_MASK` definitions. The count differs because some field names themselves end in `MASK`, producing generated macro names such as `...__FIELD_MASK_MASK`, and because the chunk begins and ends at non-address-block boundaries.

## API Surface

The exposed API is the set of generated constants consumed by register access helpers elsewhere in the AMD GPU display/audio driver stack. Each register section follows the pattern:

- `REGISTER__FIELD__SHIFT`: low-bit position for the field.
- `REGISTER__FIELD_MASK`: raw bit mask for the field.

Major groups in this line range:

- `DSI1_DISP_DSI_*` tail registers at lines 55008-55319: timeout status, PHY clock timing, EOT packet control, generic escape trigger, MIPI BIST setup/status, DSI error and interrupt masks, DSI clock control/status, FIFO state, command FIFO, TE freeze control, lane status, perf latency selectors, hsync length/readback counters, and command memory power control.
- `DPRX_SD0_DPRX_SD_*` at lines 55320-55580 and `DPRX_SD1_DPRX_SD_*` at lines 55581-55841: two repeated DisplayPort receiver stream-decode register groups covering enable/reset/clock bits, MSA payload words, VBID/current line/timer state, MST slot assignment, pixel format, MSA/status interrupts, line-number interrupts, main/secondary deframing errors, VCPF phase, majority vote, pixel/audio/SDP FIFO errors, SDP steering/control/data, measured totals, BS counter, and MSE ACT handled state.
- `DC_PERFMON10_*` at lines 55842-55981: performance counter selection, run/stop/restart/interrupt controls, state slots for counters 0-7, monitor control, counted values, and high/low readback words.
- `COMP_EN_CTL`, `COMP_EN_DFX`, and `ZCAL_FUSES` at lines 55982-56037: z-calibration, impedance/termination calibration, DFX/autocal/fuse fields.
- Empty address-block markers at lines 56038-56046 for VGA memory read/write page address and `dce_dc_dispdec[948..986]`; this chunk defines no shift/mask macros for those markers.
- `dce_dc_azdec` controller registers at lines 56047-56153: HDA CORB/RIRB pointers, sizes, DMA enables/status, immediate command/response interfaces, DMA position buffer base address, and wall-clock alias.
- `AZSTREAM0..7_OUTPUT_STREAM_DESCRIPTOR_*` at lines 56154-56649: HDA output stream descriptor control/status, current link position, cyclic buffer length, last valid index, FIFO size, format, BDL lower/upper base addresses, and link-position alias for streams 0 through 7.
- `AZF0STREAM0..15_AZALIA_*` at lines 56650-57001: indexed stream FIFO size limits, latency counter reset, worst-case latency, cumulative latency, and cumulative request count.
- `AZF0ENDPOINT0_AZALIA_F0_*` at lines 57002-57539: start of endpoint0 codec converter and pin-node register fields, including audio widget capabilities, converter format/channel/stream ID/digital converter controls, supported formats/rates, stripe and GTC embedding controls, pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, audio descriptors, multichannel enable/mode, sink info strings, hot-plug/audio-enabled state, configuration default, IEC 60958 channel-status overrides, LPIB snapshot fields, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.

## Control Flow

There is no direct software control flow in this header chunk. The useful control-flow information is implicit in hardware protocol fields:

- DSI interrupt and timeout registers use status/ack/mask triples. Several status and ack fields intentionally share the same shift and mask, for example DSI command-mode DMA done, DSI error, SW BTA done, command FIFO done, and calibration done.
- DSI MIPI BIST fields expose a typical setup/start/status flow: configure frame/block/LSFR fields, assert `MIPI_BIST_START`, then observe busy/done and clear done.
- DSI command/FIFO controls split data payload (`CMDFIFO_DATA`) from enable/level control and DENG FIFO start/enable/clock state.
- DPRX stream-decode blocks expose enable/reset/clock bits, followed by status/ack/mask event fields for received MSA, video-stream-status toggles, line-number interrupts, and SDP receipt.
- Azalia HDA registers model normal command/response ring flow: CORB/RIRB pointers and sizes, DMA enable bits, status bits, immediate command busy/result-valid bits, and stream descriptor run/reset/error/interrupt bits.
- Endpoint0 codec fields model HDA verb-visible state rather than code flow: converter format, stream/channel selection, pin response data, unsolicited response enable/force, format-change response fields, and audio enabled/disabled/format-changed interrupt triplets.

## State

The chunk defines hardware state surfaces, not software storage:

- DSI1 state includes timeout latched bits, error interrupt masks, interrupt status/ack/mask bits, clock active/on flags, DENG/command FIFO levels and errors, TE freeze state, lane stop/ULPS state, hsync length bounds, readback counters, and command memory power state.
- DPRX SD0/SD1 state includes stream enable/status, decoded MSA/VBID/current line/frame, display timer snapshot/mode, MST slot configuration and active slot state, pixel encoding/component depth, deframing and FIFO error latches, SDP/audio payload FIFOs, measured timing totals, and MSE ACT handling.
- Perfmon10 state includes event selections, counter activity, counter interrupt status/ack, monitor state, counted values, and selected high/low readback values.
- ZCAL state includes calibration enable/done, override/fuse validity, calibration codes, and analog/debug selection fields.
- Azalia controller and stream state includes HDA ring buffer pointers, DMA buffer base addresses, immediate command status/data, stream run/reset/errors/FIFO readiness, audio stream formats, BDL addresses, per-stream FIFO sizing, and latency counters.
- Endpoint0 codec/pin state includes HDA capability parameter fields, pin detect/configuration state, channel allocation and audio descriptors, sink description bytes, hot-plug/audio enabled status, channel-status overrides, LPIB snapshots, and endpoint audio interrupt flags/masks/types.

## Dependencies

- These macros depend on companion address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, for example `mmDSI1_DISP_DSI_INTERRUPT_CTRL`, `mmDPRX_SD0_DPRX_SD_CONTROL`, `mmDPRX_SD1_DPRX_SD_CONTROL`, `mmAZSTREAM0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, and `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED`.
- The generated constants are normally used with AMD register helper macros that combine a register address with a `__SHIFT` and `_MASK` pair to compose/read/write fields. This chunk does not define those helper macros.
- The DSI1 section depends on DSI1 register/address-block context from earlier lines; this range starts in the middle of the DSI1 block.
- The `AZF0ENDPOINT0_*` endpoint register block continues past line 57539 and depends on later lines for complete endpoint0 and subsequent endpoint definitions.
- Similar macro families exist in other generated ASIC headers (`dcn_*_sh_mask.h` / `*_offset.h`), so names in this DCE header can collide if multiple ASIC-family headers are included in the same translation unit without the intended guard/isolation.

## Risks

- This is generated hardware ABI data. Any manual edit to a shift or mask can silently corrupt register programming, interrupt handling, audio routing, or display link behavior.
- Field names ending in `MASK` produce double-suffixed macros such as `...__RDBK_DATA_ECC_ERR_MASK_MASK`; consumers must distinguish a field named `*_MASK` from the generated bitmask suffix.
- Several status/clear or status/ack fields intentionally share the same bit. Naive code that treats every macro as an independent field can double-write or clear latched status unexpectedly.
- Many full-width masks are `0xFFFFFFFFL`; signedness and integer width assumptions can matter if consumers cast or combine these constants outside the established kernel register-helper patterns.
- Some Azalia/CORB/RIRB masks are 8-bit or 16-bit style constants such as `0x00FFL`, `0x01L`, and `0xFFFFL`, unlike the more common 32-bit display masks. Generic tooling should not assume every mask occupies a 32-bit hexadecimal width.
- The chunk includes many repeated blocks (`DPRX_SD0/1`, `AZSTREAM0..7`, `AZF0STREAM0..15`). Mechanical edits or parsers must preserve the numeric instance in both register names and address mappings.
- Empty address-block markers for VGA memory page address areas may look like missing data, but no shift/mask definitions are present in this chunk for those markers.
- The chunk ends inside `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`; only two `__SHIFT` macros are visible here. The type shift and masks are in the next chunk, so this register is incomplete in this isolated range.

## Unresolved Cross-Chunk References

- Previous chunk: DSI1 address-block start and earlier DSI1 registers, including lane/PHY/timer context immediately before `DSI1_DISP_DSI_TIMEOUT_STATUS`, are outside this range.
- Next chunk: completion of `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS` is required to obtain its `AUDIO_FORMAT_CHANGED_TYPE` shift and all masks.
- Next chunk: `azf0endpoint1_endpointind` begins immediately after endpoint0, based on the following lines outside this range; comparisons between endpoint0 and endpoint1 require the next chunk.
- Per-file merged research should reconcile this chunk with `dce_12_0_offset.h` address macros and with adjacent generated chunks to ensure every register has both address and shift/mask coverage.
