# Chunk Research: chunk_2f13364443b7_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 32553-34987

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register/address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct hardware accesses in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU display code through token-pasted register helper macros. In this repository, `dcn_3_1_2_sh_mask.h` is included by `display/dc/resource/dcn31/dcn31_resource.c`, `display/dc/irq/dcn31/irq_service_dcn31.c`, and `display/dmub/src/dmub_dcn31.c`.

This range contains 2,165 `#define` lines, 250 comment lines, and 20 blank lines. It starts inside `OTG3_OTG_DRR_CONTROL`, after the first shift definition for that register, and ends inside `DP1_DP_SEC_CNTL2`, before that register's final masks and later DP1 secondary-data controls.

## APIs And Register Blocks

### OTG3 tail

Lines 32553-32581 finish the visible tail of the OTG3 timing-generator block:

- `OTG3_OTG_DRR_CONTROL`: dynamic refresh rate average-frame and last-used vertical-total fields, though the `OTG_DRR_AVERAGE_FRAME__SHIFT` line is immediately before this chunk.
- `OTG3_OTG_M_CONST_DTO0` and `OTG3_OTG_M_CONST_DTO1`: full-width phase and modulo fields for the M constant DTO.
- `OTG3_OTG_REQUEST_CONTROL`: horizontal duplicate request mode field.
- `OTG3_OTG_DSC_START_POSITION`: DSC start X and line-number fields.
- `OTG3_OTG_PIPE_UPDATE_STATUS`: flip, DC register update, cursor update, and vupdate keepout status bits.
- `OTG3_OTG_SPARE_REGISTER`: full-width spare register field.

The start of the OTG3 DRR/update-control area is outside this chunk.

### OPTC misc

Lines 32584-32664 cover `dce_dc_optc_optc_misc_dispdec`:

- `DWB_SOURCE_SELECT`: source selectors for DWB0-DWB2.
- `GSL_SOURCE_SELECT`: GSL ready-source and timing-sync source selectors.
- `OPTC_CLOCK_CONTROL`: DISPCLK gating/clock-on and OPTC test clock select fields.
- `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, and `ODM_MEM_PWR_STATUS`: per-ODM memory power force/disable/status fields and unassigned/vblank power modes.
- `OPTC_MISC_SPARE_REGISTER`: small spare field.

These macros support display writeback, global-swap-lock readiness, OPTC clock control, and ODM memory power programming. `ODM_MEM_PWR_CTRL3` is visibly consumed by DCN31 resource/hwseq mask-shift tables.

### DC_PERFMON17

Lines 32668-32802 cover `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec` for performance monitor instance 17:

- `DC_PERFMON17_PERFCOUNTER_CNTL`, `CNTL2`, and `STATE`: event selection, counted-value type, increment/run/control modes, hardware stop/count-off selection, restart/interrupt/active bits, and per-counter state selectors.
- `DC_PERFMON17_PERFMON_CNTL` and `CNTL2`: perfmon state, repeat/count-off interrupt handling, counter selection, start/stop/clear mode controls, and interrupt mask/type fields.
- `DC_PERFMON17_PERFMON_CVALUE_INT_MISC`: per-counter value-reached status, clear, interrupt mask, and interrupt type fields for counters 0-7.
- `DC_PERFMON17_PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: low/high counter value and comparison value fields.

The macros expose perf counter configuration and status bits only; event meanings and sampling policy live in perfmon users outside this header.

### HPD0 through HPD4

Lines 32806-33040 define five repeated hot-plug-detect address blocks: `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`.

Each HPD instance provides the same register field API:

- `DC_HPD_INT_STATUS`: HPD interrupt status, sense, delayed sense, RX interrupt status, and connect/disconnect toggle filter timer values.
- `DC_HPD_INT_CONTROL`: interrupt acknowledge and enable bits for HPD and HPD RX.
- `DC_HPD_CONTROL`: HPD enable and connection status.
- `DC_HPD_FAST_TRAIN_CNTL`: fast-train enable, delay, and status.
- `DC_HPD_TOGGLE_FILT_CNTL`: connect/disconnect toggle timer controls.

The DCN31 IRQ service uses these names through `IRQ_REG_ENTRY(HPD, reg_num, ...)` and `SRI(DC_HPD_INT_STATUS, HPD, reg_num)` style token pasting, so the generated `HPD<n>_...__FIELD_MASK` symbols are part of interrupt registration.

### DP0

Lines 33046-33834 cover a complete visible `dce_dc_dio_dp0_dispdec` block. It defines field layouts for:

- Link and stream setup: `DP0_DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_COLORIMETRY`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_MSA_MISC`, `DP_VID_TIMING`, `DP_VID_N`, `DP_VID_M`, `DP_LINK_FRAMING_CNTL`, `DP_HBR2_EYE_PATTERN`, `DP_VID_MSA_VBID`, and `DP_VID_INTERRUPT_CNTL`.
- DP PHY control and diagnostics: `DP_DPHY_CNTL`, `DP_DPHY_TRAINING_PATTERN_SEL`, `DP_DPHY_SYM0` through `SYM2`, `DP_DPHY_8B10B_CNTL`, `DP_DPHY_PRBS_CNTL`, `DP_DPHY_SCRAM_CNTL`, `DP_DPHY_CRC_EN`, `DP_DPHY_CRC_CNTL`, `DP_DPHY_CRC_RESULT`, `DP_DPHY_CRC_MST_CNTL`, `DP_DPHY_CRC_MST_STATUS`, `DP_DPHY_FAST_TRAINING`, `DP_DPHY_FAST_TRAINING_STATUS`, `DP_DPHY_BS_SR_SWAP_CNTL`, and `DP_DPHY_HBR2_PATTERN_CONTROL`.
- Secondary-data and audio packet control: `DP_SEC_CNTL`, `DP_SEC_CNTL1` through `DP_SEC_CNTL7`, `DP_SEC_FRAMING1` through `FRAMING4`, `DP_SEC_AUD_N`, `DP_SEC_AUD_M`, readback registers, `DP_SEC_TIMESTAMP`, `DP_SEC_PACKET_CNTL`, `DP_SEC_METADATA_TRANSMISSION`, and GSP8-GSP11 controls/status.
- MST/MSA/MSO/DSC support: `DP_MSE_RATE_CNTL`, `DP_MSE_RATE_UPDATE`, `DP_MSE_SAT0` through `SAT2` and status registers, `DP_MSE_LINK_TIMING`, `DP_MSE_MISC_CNTL`, `DP_MSA_TIMING_PARAM1` through `PARAM4`, `DP_MSO_CNTL`, `DP_MSO_CNTL1`, `DP_DSC_CNTL`, `DP_DSC_BYTES_PER_PIXEL`, `DP_ALPM_CNTL`, `DP_DB_CNTL`, and `DP_MSA_VBID_MISC`.

These macros are used by link-encoder and stream-encoder abstractions to program DP link training, video timing, MSA, MST allocation, DSC, ALPM, secondary data packets, GSP packets, and packet double-buffer behavior.

### DIG0, HDMI, and TMDS

Lines 33835-34447 cover `dce_dc_dio_dig0_dispdec`, including:

- DIG front/back-end and diagnostics: `DIG0_DIG_FE_CNTL`, `DIG_OUTPUT_CRC_CNTL`, `DIG_OUTPUT_CRC_RESULT`, `DIG_CLOCK_PATTERN`, `DIG_TEST_PATTERN`, `DIG_RANDOM_PATTERN_SEED`, `DIG_FIFO_STATUS`, `DIG_BE_CNTL`, `DIG_BE_EN_CNTL`, `DIG_VERSION`, and `FORCE_DIG_DISABLE`.
- HDMI control/status and packet controls: `HDMI_METADATA_PACKET_CONTROL`, `HDMI_CONTROL`, `HDMI_STATUS`, `HDMI_AUDIO_PACKET_CONTROL`, `HDMI_ACR_PACKET_CONTROL`, `HDMI_VBI_PACKET_CONTROL`, `HDMI_INFOFRAME_CONTROL0`, `HDMI_INFOFRAME_CONTROL1`, `HDMI_GENERIC_PACKET_CONTROL0` through `CONTROL10`, `HDMI_DB_CONTROL`, ACR N/CTS values for 32/44/48 kHz families, and ACR sent-value status registers.
- Audio formatter and TMDS: `AFMT_CNTL`, `TMDS_CNTL`, `TMDS_CONTROL_CHAR`, `TMDS_CONTROL0_FEEDBACK`, `TMDS_STEREOSYNC_CTL_SEL`, sync character patterns, `TMDS_CTL_BITS`, `TMDS_DCBALANCER_CONTROL`, `TMDS_SYNC_DCBALANCE_CHAR`, and generated TMDS control-symbol registers.

Stream encoder headers in adjacent DCN generations map many of these fields with `SE_SF(...)`, especially `DIG0_HDMI_CONTROL` and HDMI packet controls. This chunk defines the DCN 3.1.2 bit positions and masks that make those generic stream-encoder fields concrete.

### DP1 start

Lines 34448-34987 begin `dce_dc_dio_dp1_dispdec`. The visible DP1 block mirrors the earlier DP0 layout through the start of `DP1_DP_SEC_CNTL2`:

- Complete visible link, stream, MSA, DPHY, CRC, fast-training, secondary-data base controls, MSE, MSA timing, MSO, and DSC registers through `DP1_DP_DSC_CNTL`.
- `DP1_DP_SEC_CNTL2` is partially visible. The chunk includes GSP1-GSP7 send, pending, deadline-missed, and any-line shifts; the `DP_SEC_GSP11_PPS` shift; and masks through `DP_SEC_GSP7_SEND_DEADLINE_MISSED_MASK`.

The final masks for `DP1_DP_SEC_CNTL2` and all following DP1 secondary-data line-number/status controls are outside this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header, pairs these shift/mask macros with matching register offset macros, and uses register helpers such as `REG_SET`, `REG_GET`, `SE_SF`, `LE_SF`, `HWS_SF`, and IRQ registration macros.

The implicit hardware flows represented by field names include:

- OTG/OPTC update and timing flow: DRR state, DSC start placement, pending pipe updates, global swap lock source selection, DWB source selection, and memory power transitions.
- Perfmon flow: select events, configure counters, start/stop/clear counters, arm interrupts, inspect active/state bits, and compare counted values against thresholds.
- HPD interrupt flow: sense HPD state, filter connect/disconnect toggles, acknowledge HPD or HPD RX interrupts, and enable fast train.
- DP link flow: configure link status/training, pixel format, video stream timing, M/N, MSA/VBID, PHY training patterns, scrambler/PRBS/CRC, fast training, MST allocation, MSO, DSC, ALPM, and secondary-data packet emission.
- HDMI/TMDS flow: configure DIG source/output mode, HDMI deep color/scrambling/packet timing, generic packets, ACR values, double-buffered packet updates, audio formatter enable, TMDS symbols, and FIFO/error status.

Ordering constraints, polling loops, write-one-to-clear semantics, self-clearing bits, and hardware side effects are not encoded in this generated header.

## State

This chunk defines immutable compile-time constants. The runtime state represented by the constants falls into several groups:

- Configuration state: clock gates, source selectors, memory power force/disable modes, interrupt enables, HPD filters, DP/HDMI stream enables, pixel format, MSA timing, PHY training, DSC/MSO/MST setup, packet enables, line numbers, and double-buffer selection.
- Live status state: HPD sense/status, fast-train status, perfmon active/counter states, FIFO status, HDMI status, DP link status, DPHY CRC/MST status, send-pending bits, deadline-missed bits, ALPM status, and GSP enable double-buffer status.
- Interrupt/ack state: HPD and HPD RX ack bits, perfmon value/count-off interrupt fields, DP video stream disable interrupt fields, fast-training completion/error acknowledgements, FIFO overflow/underflow acknowledgements, and generic packet deadline status.
- Data/value windows: perfmon high/low counter values, HDMI ACR values/readbacks, DP audio M/N values/readbacks, MSE slot allocation tables, CRC results, TMDS generated control values, and GSP payload byte fields.

The macros are untyped preprocessor constants, so consumers must pair each `*_SHIFT` and `*_MASK` with the correct register and ASIC generation.

## Dependencies

- Depends on matching DCN 3.1.2 register offset headers, especially `dcn/dcn_3_1_2_offset.h`, for register addresses and base indices.
- Depends on AMDGPU display register helper conventions that token-paste register names and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Depends on DCN31 resource, IRQ, DMUB, DIO/link encoder, stream encoder, HPD, and hwseq code to impose sequencing and interpret hardware semantics.
- Depends on generated hardware register specifications for DCN 3.1.2. The repeated HPD and DP channel patterns indicate this file should be regenerated from authoritative ASIC data rather than hand-edited.
- Depends on adjacent chunks for complete boundary registers: the first line is not the start of `OTG3_OTG_DRR_CONTROL`, and the final line is not the end of `DP1_DP_SEC_CNTL2`.

## Risks

- Partial boundary registers are easy to misinterpret. `OTG3_OTG_DRR_CONTROL__OTG_DRR_AVERAGE_FRAME__SHIFT` is just before this chunk, and `DP1_DP_SEC_CNTL2` continues just after this chunk.
- Repeated channel blocks create copy/generation risk. HPD0-HPD4 and DP0/DP1 are structurally similar, so a single bad mask can affect only one connector/link while compiling normally.
- Generated fields named `*_MASK` produce macro names ending in `_MASK_MASK`, such as interrupt-mask fields. Consumers must distinguish the generated suffix from the hardware field's semantic name.
- High-bit masks such as `0x80000000L`, full-width masks such as `0xFFFFFFFFL`, and high-nibble packet masks rely on unsigned-style register operations; signed arithmetic or ad hoc bit handling could introduce sign-extension or truncation bugs.
- Ack, clear, reset, send, and pending bits likely have hardware side effects that are invisible here. This header cannot enforce required write ordering, polling, or write-one-to-clear behavior.
- Packet timing fields are sensitive. Incorrect HDMI/DP secondary-data, GSP, ACR, MSA, MST, DSC, or MSO field values can manifest as intermittent display, audio, packet, or link-training failures rather than immediate build errors.
- Manual edits to this generated header are risky because related offset/default/mask headers and cross-generation channel tables must remain synchronized.

## Unresolved Cross-Chunk References

- The preceding OTG3 block starts before line 32553. In particular, `OTG3_OTG_DRR_CONTROL__OTG_DRR_AVERAGE_FRAME__SHIFT` is outside this chunk at line 32552, and earlier DRR trigger/window/update controls are also outside this range.
- Later `DP1_DP_SEC_CNTL2` definitions are outside this chunk: `DP_SEC_GSP7_SEND_ANY_LINE_MASK` and `DP_SEC_GSP11_PPS_MASK` follow immediately after line 34987.
- DP1 secondary-data line-number and double-buffer disable/status registers, including `DP1_DP_SEC_CNTL3` and later controls, continue after this chunk.
- DP instances beyond DP1, additional DIG/HPD instances, AUX blocks, VPG/AFMT blocks, and other DCN 3.1.2 register sections are outside this chunk.
- Exact runtime sequencing for HPD interrupts, DP link training, HDMI/TMDS packet programming, perfmon sampling, ODM memory power, and OTG update handling must be resolved in AMDGPU display source files that consume these generated macros.
