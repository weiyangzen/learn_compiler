# Chunk Research: chunk_bf88bc5ee130_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 47454-49914

## Scope

This chunk is a generated AMD DCN 4.2.0 register bitfield header slice. It contains only preprocessor constants in the standard `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` forms. There are no functions, structs, enums, include directives, local variables, or executable C statements in this range.

The requested range contains 2140 `#define` statements: 1068 shift constants and 1072 mask constants. The mask/shift imbalance is explained by chunk boundaries: the first visible register, `DP4_DP_SEC_CNTL2`, starts after several earlier shift definitions, and the range ends at `DSCC3_DSCC_PPS_CONFIG9`, before the following DSC PPS fields.

Major visible register groups:

- Tail of DP4 secondary-packet controls: `DP4_DP_SEC_CNTL2` through `DP4_DP_DPHY_FAST_TRAINING_STATUS`.
- DSC top/control/interface/compressor definitions for DSC instances 0 through 2, including their companion performance monitor blocks `DC_PERFMON17`, `DC_PERFMON18`, and `DC_PERFMON19`.
- Start of DSC instance 3, including `DSC_TOP3`, `DSCCIF3`, and `DSCC3` through `DSCC3_DSCC_PPS_CONFIG9`.

## APIs And Exports

The exported API is a macro namespace used by AMDGPU DCN register helper code. This file supplies field masks and shifts only; companion offset headers provide MMIO register addresses.

Important exported surfaces in this chunk:

- DP4 secondary-data/GSP control:
  - `DP4_DP_SEC_CNTL2` exports send, pending, deadline-missed, send-any-line, and `DP_SEC_GSP11_PPS` fields for GSP secondary packets. The chunk begins at `DP_SEC_GSP2_SEND__SHIFT`, while masks also include `GSP1`, so the first `GSP1` shift definitions are outside this range.
  - `DP4_DP_SEC_CNTL3` through `DP4_DP_SEC_CNTL6` expose 16-bit line-number fields for GSP1 through GSP7 and double-buffer disable bits for GSP0 through GSP11.
  - `DP4_DP_SEC_CNTL7` exposes active and send-in-idle status/control bits for GSP0 through GSP7.
  - `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL` define per-GSP MSO enable, secondary-packet enable, line reference, send-in-idle, send, send-any-line, pending, active, deadline-missed, and line-number fields.
  - `DP4_DP_GSP_EN_DB_STATUS` exports double-buffer pending status bits for GSP0 through GSP11.
- DP4 link, metadata, power, and training controls:
  - `DP4_DP_DB_CNTL` defines DP double-buffer pending/taken/clear/lock/disable fields and vupdate double-buffer status/clear bits.
  - `DP4_DP_MSA_VBID_MISC` exposes MSA stereo-sync and VBID override fields plus a VBID6 line reference/line-number pair.
  - `DP4_DP_SEC_METADATA_TRANSMISSION` defines secondary metadata packet enable, line reference, MSO metadata packet enable, and packet line fields.
  - `DP4_DP_ALPM_CNTL` and `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5` expose ALPM/auxless ALPM sleep, standby, wakeup, FEC, hardware-mode, frame/line scheduling, interrupt mask/status/clear, and pending fields.
  - `DP4_DP_STREAM_SYMBOL_COUNT_*` and `DP4_DP_LINK_SYMBOL_COUNT_*` expose stream BS, link SR, and link-cycle counters plus enable/reset fields.
  - `DP4_DP_SYM8_ENC_VID_PANEL_REPLAY_CONTROL` exposes panel replay tunneling optimization and double-buffer controls.
  - `DP4_DP_DPHY_FAST_TRAINING` and `STATUS` expose fast-training capability/start/timing fields, stream-reset behavior, state, interrupt/status mask, and acknowledge fields.
- DSC top blocks for instances 0 through 3:
  - `DSC_TOP<N>_DSC_TOP_CONTROL` exports DSC clock enable, display/DSC clock root-gate disable, fine-grain clock-gating repeat disable, and dynamic clock-gate enable fields.
  - `DSC_TOP<N>_DSC_DEBUG_CONTROL`, `DSC_SPARE_DEBUG`, `DSC_TOP_TEST_DEBUG_INDEX`, and `DSC_TOP_TEST_DEBUG_DATA` expose debug enable, clock mux selection, full-width spare/debug data, debug index, and bus rotation fields.
- DSCCIF blocks for instances 0 through 3:
  - `DSCCIF<N>_DSCCIF_CONFIG0` exports input pixel format, bits-per-component, and double-buffer update pending fields.
- DSCC compressor blocks:
  - `DSCC0`, `DSCC1`, and `DSCC2` are complete in this range. They define compressor topology/configuration, interrupt control/status, PPS configuration 0 through 22, memory power control, distortion/error counters, output/rate-buffer fullness counters, test debug selectors/data, and display-clock debug access.
  - `DSCC3` is partial. It includes config/status, interrupt control/status, and PPS configuration 0 through 9.
  - Common DSCC fields include ICH reset, slices per line, alternate ICH encoding, vertical slice count, rate-control buffer model size, disable ICH, output-buffer thresholds, double-buffer update pending, rate-control model overflow interrupts, output-buffer overflow/underflow interrupts, and end-of-frame-not-reached reporting.
  - PPS fields cover DSC protocol parameters such as version, PPS identifier, line buffer depth, bits per component/pixel, VBR/simple/native format flags, chunk size, picture/slice geometry, initial transmit/decode delay, scale values/intervals, first/second-line BPG offsets, non-first/non-second-line offsets, slice BPG offset, initial/final offsets, flatness QP, RC model size, RC edge factor, quant increment limits, target offsets, buffer thresholds, and range-min/max QP and BPG offsets for complete instances.
- Performance monitor blocks:
  - `DC_PERFMON17`, `DC_PERFMON18`, and `DC_PERFMON19` export the same counter/perfmon field layout for DSC0, DSC1, and DSC2 address blocks.
  - Visible fields include event select, counted value select/type, increment mode, hardware control/stop selections, run-enable mode, counter-off selection, restart/interrupt enable, active status, counter state selectors for counters 0 through 7, perfmon state/report count, counter-off interrupt status/ack, clock enable, start/stop selectors, interrupt status/ack bits for counters 0 through 7, high/low counted values, and read selector fields.

## Control Flow

There is no executable control flow. The only ordering is generated declaration order: comments identify register or address blocks, shift macros generally appear before mask macros for each register, and repeated hardware instances are emitted in ascending instance order.

Runtime control flow is implied but not implemented here:

1. DisplayPort programming code combines DP4 offsets with these masks/shifts to configure secondary packets, metadata, ALPM, counters, panel replay controls, and fast training.
2. DSC setup code programs `DSC_TOP`, `DSCCIF`, and `DSCC` registers for the selected compressor instance, then monitors double-buffer pending/status and interrupt bits.
3. Interrupt paths can enable, observe, and clear DSCC overflow/underflow/end-of-frame and perfmon events using the occurrence, interrupt-enable, status, and clear/ack fields.
4. Performance-monitor code selects events/counters, starts or stops monitoring, reads high/low values, and acknowledges counter interrupts.

Any locking, polling, retry loops, write-one-to-clear behavior, ordering constraints, or register read/modify/write mechanics are outside this header.

## State And Data Semantics

The constants describe hardware-owned 32-bit MMIO fields, not C-owned mutable state.

Patterns visible in this chunk:

- Single-bit fields use masks such as `0x00000001L`, `0x00000010L`, `0x01000000L`, and `0x80000000L`.
- Packed control fields use nibble, byte, 10-bit, 12-bit, 16-bit, 18-bit, 20-bit, or 24-bit masks depending on the register field. Examples include 16-bit GSP line numbers, 16-bit picture/slice geometry, 10-bit bits-per-pixel or transmit-delay fields, 12-bit scale-decrement intervals, and 18-bit rate-control model sizes.
- Full-width debug, spare, and counter-data fields use `0xFFFFFFFFL`.
- Repeated indexed hardware state is encoded in macro prefixes: `GSP0` through `GSP11`, DSC/DSCC instances 0 through 3, and perfmon instances 17 through 19.
- Status/pending fields are common: `*_SEND_PENDING`, `*_SEND_ACTIVE`, `*_DEADLINE_MISSED`, `*_DB_PENDING`, `*_DOUBLE_BUFFER_REG_UPDATE_PENDING`, `DP_ALPM_*_PENDING`, `DPHY_FAST_TRAINING_COMPLETE_OCCURRED`, `DSCC_*_OCCURRED`, `PERFCOUNTER_ACTIVE`, and `PERFCOUNTER_INT*_STATUS`.
- Clear/ack fields are present but access semantics are not encoded in the macro names alone, for example `DP_DB_TAKEN_CLR`, `DP_VUPDATE_DB_TAKEN_CLR`, `DP_ALPM_WAKEUP_INTERRUPT_CLEAR`, `DPHY_FAST_TRAINING_COMPLETE_ACK`, DSCC `*_CLEAR*`, `PERFMON_CNTOFF_INT_ACK`, and `PERFCOUNTER_INT*_ACK`.

## Dependencies And Integration

This header sits under `drivers/gpu/drm/amd/include/asic_reg/dcn/` and follows AMDGPU generated-register conventions:

- `dcn_4_2_0_offset.h` supplies register addresses.
- `dcn_4_2_0_sh_mask.h` supplies field shifts and masks.
- AMD display code normally includes both and passes the constants to register accessor macros/tables.

Repository include sites for `dcn_4_2_0_sh_mask.h` and the paired offset header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`

The exact call sites for each macro are not visible inside this chunk. Consumers may also use generated register lists or cross-generation macro naming conventions rather than spelling every macro directly.

## Risks

- Generated mask/shift mistakes compile cleanly but can program or decode the wrong hardware bit, especially in dense PPS, ALPM, interrupt, and perfmon fields.
- The chunk begins mid-register at `DP4_DP_SEC_CNTL2`; `DP_SEC_GSP1_*__SHIFT` definitions and the register comment are outside this range even though corresponding masks are visible.
- The chunk ends at `DSCC3_DSCC_PPS_CONFIG9`; later `DSCC3` PPS fields and all `DSCC3` memory/debug/counter fields are outside this chunk.
- DSCC0 through DSCC2 are mechanically repeated, while DSCC3 is partial here. Merged research must avoid treating missing DSCC3 fields as absent from the ASIC.
- Many status fields likely have hardware-specific access rules: read-only, sticky, write-one-to-clear, double-buffered, frame-latched, or side-effecting. This header does not encode those rules.
- The `0x80000000L`, `0xE0000000L`, `0xF0000000L`, and `0xFFFFFFFFL` masks use an `L` suffix. Kernel code normally handles these as intended, but consumers should avoid signed arithmetic assumptions when composing masks.
- DSC PPS packing is protocol-sensitive. Incorrect width, shift, or order for geometry, BPP, BPG, QP, RC model, or range fields can produce display corruption rather than a simple software error.
- Perfmon control fields combine event selection, run controls, interrupt status/ack, and read selectors in compact registers. Incorrect read/ack ordering can lose samples or leave interrupts asserted.
- Debug/spare full-width registers are exported as ordinary masks; writes should be limited to validated debug or workaround flows.

## Unresolved Cross-Chunk References

- Lines before 47454 contain the start of `DP4_DP_SEC_CNTL2`, including its comment and the `DP_SEC_GSP1_*__SHIFT` definitions.
- Earlier DP4 registers and address-block context, including `DP4_DP_MSO_CNTL`, `DP4_DP_MSO_CNTL1`, `DP4_DP_STEER_FIFO_CNTL`, and preceding GSP/packet controls, are outside this chunk.
- Register addresses for all visible fields are not present here; they must be resolved from `dcn_4_2_0_offset.h`.
- Runtime users, register tables, helper macros, locking, and interrupt handlers are outside this chunk. Include sites identify likely DCN 4.2 consumers but not exact per-field use.
- `DSCC3_DSCC_PPS_CONFIG10` and later `DSCC3` PPS, memory power, error, fullness, debug, and any perfmon blocks continue after line 49914.
- The final merged report should reconcile the repeated DSC instance pattern across chunks so DSC0 through DSC3 are described as a family rather than as unrelated macro blocks.
