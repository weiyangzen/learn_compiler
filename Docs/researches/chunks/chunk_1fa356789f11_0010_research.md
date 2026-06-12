# Chunk Research: chunk_1fa356789f11_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 22687-25270

## Scope

This chunk is a generated-style AMD DCN 3.2.1 ASIC register field header slice. It defines C preprocessor constants for register field bit positions and masks, using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, loops, branches, or executable statements in this line range. The API surface is the macro namespace consumed by AMDGPU display code when composing or decoding MMIO register values. The chunk starts in the middle of the ABM2 light-sensor/histogram section and ends at the first field of `OTG1_OTG_V_TOTAL_INT_STATUS`, so adjacent chunks are required for complete ABM2 and OTG1 coverage.

## APIs And Register Families

### ABM2 Tail

Lines 22687-22782 finish the visible tail of the `ABM2` adaptive backlight management block:

- Light-sensor readback and thresholds: `ABM2_DC_ABM1_LS_PIXEL_COUNT`, `LS_MIN_MAX_PIXEL_VALUE_THRES`, `LS_MIN_PIXEL_VALUE_COUNT`, and `LS_MAX_PIXEL_VALUE_COUNT`.
- Histogram and light-sensor sample-rate controls: `ABM2_DC_ABM1_HG_SAMPLE_RATE` and `LS_SAMPLE_RATE`, including count-enable, reset-frame-counter, frame-count, initial count, and `ABM1_HGLS_REG_LOCK`.
- Histogram bin configuration/readback: `HG_BIN_1_32_SHIFT_FLAG`, shift-index groups for bins 1-8, 9-16, 17-24, and 25-32, plus full-width `HG_RESULT_1` through `HG_RESULT_24`.
- Backlight master lock: `ABM2_DC_ABM1_BL_MASTER_LOCK`.

The first two lines are masks for `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA`, whose comment and shift fields are in the previous chunk.

### ABM3

Lines 22785-23115 define `addressBlock: dce_dc_opp_abm3_dispdec`. This block mirrors the ABM feature set for ABM instance 3:

- PWM/backlight level registers for ambient light, user level, target/current ABM level, final duty cycle, and minimum duty cycle.
- `ABM3_BL1_PWM_ABM_CNTL` for enabling ABM, ambient-level use, automatic current-level update, automatic duty-cycle calculation, and step size.
- `ABM3_BL1_PWM_BL_UPDATE_SAMPLE_RATE` and `ABM3_BL1_PWM_GRP2_REG_LOCK` for frame-based update cadence, register locking, pending state, frame-start update selection, readback of double-buffered values, and master-lock bypass.
- ABM processing controls: `ABM3_DC_ABM1_CNTL`, `IPCSC_COEFF_SEL`, adaptive contrast enhancement offset/slope registers `ACE_OFFSET_SLOPE_0` through `_4`, threshold registers `ACE_THRES_12` and `ACE_THRES_34`, and `ACE_CNTL_MISC`.
- HGLS read progress and missed-frame clear bits: `ABM3_DC_ABM1_HGLS_REG_READ_PROGRESS`.
- Histogram/light-sensor configuration and readback: `HG_MISC_CTRL`, `LS_SUM_OF_LUMA`, `LS_MIN_MAX_LUMA`, `LS_FILTERED_MIN_MAX_LUMA`, `LS_PIXEL_COUNT`, min/max pixel-value thresholds/counts, HG/LS sample-rate controls, bin shift flags/indexes, and `HG_RESULT_1` through `HG_RESULT_24`.
- Backlight master lock: `ABM3_DC_ABM1_BL_MASTER_LOCK`.

### OPP Per-Pipe Blocks 0-3

Lines 23118-23947 cover repeated OPP-side instances for pipes 0 through 3. The same families recur with prefixes `DPG0`/`FMT0`/`OPPBUF0`/`OPP_PIPE0`/`OPP_PIPE_CRC0` through instance 3:

- Display pattern generator (`DPGx`): enable/mode, ramp controls, active dimensions, RGB/YUV component colors, segment offset/width, and double-buffer pending status.
- Formatter (`FMTx`): per-component clamp ranges, dynamic expansion, pixel encoding, stereo and subsampling controls, bit-depth truncation/dither controls, random seeds, clamp data enable/format, side-by-side stereo, 4:2:0 map memory power control, and 4:2:2 extra-pixel controls.
- Output pixel processor buffer (`OPPBUFx`): active width, segmentation, overlap, pixel repetition, 3D parameters, padded pixels, and double-buffer pending state.
- OPP pipe control (`OPP_PIPEx`): pipe clock enable/on state and digital bypass.
- OPP pipe CRC (`OPP_PIPE_CRCx`): CRC enable/continuous/one-shot/stereo/interlace control, source and window selection, masks, and CRC result registers.

The repeated macro names encode independent hardware instances. Consumers must select the instance matching the active pipe rather than treating the fields as a single shared register.

### DSCRM And OPP Top

Lines 23950-23976 define DSC remap/forwarding controls and OPP top-level control:

- `DSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `DSCRM3_DSCRM_DSC_FORWARD_CONFIG` expose DSC forward output source select, forward enable, and output enable fields per instance.
- `OPP_TOP_CLK_CONTROL` exposes OPP clock gate disable/force-on fields and clock-on status.
- `OPP_ABM_CONTROL` exposes ABM output mux selection for ABM instances 0-3 and ABM mux enable.

### ODM0-ODM3

Lines 23979-24178 cover `addressBlock` groups `dce_dc_optc_odm0_dispdec` through `dce_dc_optc_odm3_dispdec`. Each ODM instance defines:

- Global input enable, mux selection, and 2-to-1 combine mode in `OPTC_INPUT_GLOBAL_CONTROL`.
- Data source selection and data enable.
- Data format, bytes-per-pixel, width control, input clock enable/on status, memory configuration, and spare register fields.

These are macro definitions for output data merger input setup and are typically paired with timing-generator/output-combining code elsewhere in the display driver.

### OTG0

Lines 24181-25201 define most of `addressBlock: dce_dc_optc_otg0_dispdec`, the timing generator instance 0 field map:

- Horizontal and vertical timing: totals, blank start/end, sync A start/end/control, H timing divider control, vertical min/max/mid totals, and `OTG_V_TOTAL_CONTROL`.
- Interrupt/status fields: `OTG_V_TOTAL_INT_STATUS`, `OTG_VSYNC_NOM_INT_STATUS`, vertical interrupt position/control registers 0-2, `OTG_INTERRUPT_CONTROL`, `OTG_GLOBAL_SYNC_STATUS`, and `OTG_DRR_TIMING_INT_STATUS`.
- Trigger and flow controls: `OTG_TRIGA_CNTL`, `TRIGA_MANUAL_TRIG`, `TRIGB_CNTL`, `TRIGB_MANUAL_TRIG`, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, manual force-vsync, `TRIG_MANUAL_CONTROL`, and `MANUAL_FLOW_CONTROL`.
- Core timing-generator state: `OTG_CONTROL`, interlace control/status, pixel data readback, status position/frame/vf/hv count registers, count control/reset, vertical sync control, stereo status/control, and snapshot status/control/position/frame.
- Update and double-buffering: `OTG_UPDATE_LOCK`, `OTG_DOUBLE_BUFFER_CONTROL`, `OTG_MASTER_EN`, `OTG_MASTER_UPDATE_MODE`, `OTG_MASTER_UPDATE_LOCK`, GSL controls/windowing, vupdate keepout, global control 0-4, and pipe update status.
- CRC and static-screen/3D state: `OTG_CRC_CNTL`, CRC0/CRC1 windows and result data, CRC2/CRC3 result data, CRC signature masks, static-screen control, and 3D structure control.
- Timing-related parameters: `OTG_GSL_VSYNC_GAP`, clock control, startup/update/ready params, DRR total reach/range/change/trigger/control, M constant DTO phase/modulo, request control, DSC start position, and spare register.

This is the densest control surface in the chunk and includes many fields with hardware side effects, status bits, interrupt clear bits, and pending indicators.

### OTG1 Beginning

Lines 25204-25270 start `addressBlock: dce_dc_optc_otg1_dispdec`:

- Complete field definitions are visible for `OTG1_OTG_H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, `H_TIMING_CNTL`, `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, and `V_TOTAL_CONTROL`.
- The chunk ends after `OTG1_OTG_V_TOTAL_INT_STATUS__OTG_SET_V_TOTAL_MIN_EVENT_OCCURRED__SHIFT`; the rest of that interrupt-status register and the remaining OTG1 field map are in the next chunk.

## Control Flow And State

There is no local runtime control flow. The implied consumer flow is:

1. Select a register address from companion DCN 3.2.1 offset/base-index headers.
2. Use this file's `*_MASK` and `*__SHIFT` macros to pack or extract a field.
3. Read, write, poll, or acknowledge hardware state through AMDGPU display MMIO helpers.

State represented by this chunk includes ABM/PWM levels and locks, histogram/light-sensor readback, formatter and dither configuration, pattern-generator state, OPP buffer segmentation, OPP pipe clock/bypass/CRC state, DSC forwarding, OPP top muxing, ODM input configuration, and OTG timing/update/interrupt/CRC/DRR/global-sync state.

Several fields encode synchronization or hardware-owned state rather than plain configuration: `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_DOUBLE_BUFFER_PENDING`, `*_CLOCK_ON`, interrupt `*_INT_STATUS`, event `*_CLEAR`/`*_ACK`, snapshot/status fields, and master-update/GSL lock state.

## Dependencies

- This header is included by DCN 3.2.1 resource code at `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`.
- It depends conceptually on companion generated register address and base-index headers; this chunk only defines shifts and masks, not MMIO addresses.
- Consumers generally combine these macros with display register helper macros and per-block register lists in the AMD display driver.
- The macro namespace is ASIC-specific. Reusing these field masks with non-DCN-3.2.1 offsets or a mismatched register list can silently target the wrong bits.

## Risks

- Generated-header correctness is critical: any bad shift/mask value can corrupt neighboring hardware fields.
- Many registers pack multiple unrelated fields; consumers need read-modify-write discipline unless a full-register write is intended.
- Lock, pending, clear, and acknowledge fields imply ordering requirements not represented by the macros themselves.
- Histogram/result, CRC/result, and pixel-data readback fields are hardware-produced state; polling or read sequencing must be derived from the relevant block logic.
- OTG update-lock, GSL, DRR, and vupdate keepout fields affect display timing. Incorrect programming can cause missed updates, hangs, or visible corruption.
- The chunk has partial boundaries at both ends, so per-file analysis must merge adjacent chunks before claiming complete ABM2 or OTG1 coverage.

## Unresolved Cross-Chunk References

- `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA` begins before line 22687; only its two mask definitions are visible here.
- Earlier ABM2 registers, including the rest of the ABM2 address block and preceding ACE/HGLS controls, are outside this range.
- `OTG1_OTG_V_TOTAL_INT_STATUS` starts at line 25269 but is incomplete; masks and later OTG1 registers continue in the next chunk.
- File-level include guards, generation metadata, address definitions, enum meanings for field values, and register access helper usage are outside this chunk.
