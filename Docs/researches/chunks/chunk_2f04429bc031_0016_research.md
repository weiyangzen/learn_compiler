# Chunk Research: chunk_2f04429bc031_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 36984-39499

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or executable control flow. The public surface is the set of `#define` names that encode bit shifts and bit masks for DC GPIO, AUX/I2C pads, DCIO UNIPHY reserved registers, DSC encoder instances, DSC/DWB perfmon blocks, DWB frame capture/output control, and the beginning of DWB color processing/gamut remap registers.

The chunk contains 2101 `#define` lines. Each register field generally appears as a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The macros are compile-time API constants consumed by AMDGPU DC register access helpers and generated register tables. They are expected to be combined with register address macros defined elsewhere, commonly in companion `*_offset.h` or generated register list headers.

## API Surface

### DC GPIO and AUX/I2C pad controls

The chunk starts in the middle of `DC_GPIO_RXEN`, exposing only the tail masks for receive-enable bits:

- Generic GPIO G receive enable.
- HSYNC/VSYNC receive enable.
- Genlock clock/VSYNC receive enable.
- Swaplock A/B receive enable.
- HPD1-HPD6 receive enable.
- Backlight/digital/enable-backlight lanes for BL0 and BL1.

It then defines complete shift/mask groups for:

- `DC_GPIO_PULLUPEN`: pull-up enables for generic GPIO A-G, HSYNC/VSYNC, HPD1-HPD6, and BLON/DIGON/ENA_BL lanes.
- `DC_GPIO_AUX_CTRL_3`: AUX1-AUX6 termination disable/enable control naming (`AUX*_NEN_RTERM`), DP/DN swap, and 2-bit hysteresis tuning fields.
- `DC_GPIO_AUX_CTRL_4`: 4-bit `AUX*_AUX_CTRL` fields for AUX1-AUX6.
- `DC_GPIO_AUX_CTRL_5`: AUX1-AUX6 voltage output drive tuning, DDC pad I2C mode bits, DDC I2C 1.2V enable bits, and DDC pad I2C control bits.
- `AUXI2C_PAD_ALL_PWR_OK`: per-PHY power-good bits for AUX/I2C PHY1-PHY6.

### DCIO UNIPHY reserved control fields

Three address blocks are represented:

- `dce_dc_dcio_dcio_uniphy1_dispdec`
- `dce_dc_dcio_dcio_uniphy2_dispdec`
- `dce_dc_dcio_dcio_uniphy3_dispdec`

For each UNIPHY instance, the chunk defines `DCIO_UNIPHY{1,2,3}_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED47`. Each register has a single field covering all 32 bits:

- `UNIPHY_MACRO_CNTL_RESERVED<n>__SHIFT` is `0x0`.
- `UNIPHY_MACRO_CNTL_RESERVED<n>_MASK` is `0xFFFFFFFFL`.

These are raw reserved macro-control fields. The names expose register positions but do not document legal values.

### DSC0, DSC1, and DSC2 display stream compression blocks

The chunk contains repeated DSC register definitions for instances 0, 1, and 2. Each instance includes:

- `DSC_TOP<n>_DSC_TOP_CONTROL`: DSC clock enable and display/DSC clock gating disable fields.
- `DSC_TOP<n>_DSC_DEBUG_CONTROL`: debug enable and test clock mux select fields.
- `DSCCIF<n>_DSCCIF_CONFIG0`: underflow recovery, underflow interrupt enable/status, input pixel format, bits per component, and double-buffer update pending fields.
- `DSCCIF<n>_DSCCIF_CONFIG1`: picture width and height.
- `DSCC<n>_DSCC_CONFIG0`: ICH reset mode, slices per line, alternate ICH encoding, and vertical slice count. Instance 0 includes an extra `ALTERNATE_ICH_ENCODING_EN` field compared with the visible instance 1 and 2 groups.
- `DSCC<n>_DSCC_CONFIG1`: rate-control buffer model size.
- `DSCC<n>_DSCC_STATUS`: double-buffer update pending status.
- `DSCC<n>_DSCC_INTERRUPT_CONTROL_STATUS`: overflow/underflow status bits and interrupt-enable bits for rate buffers 0-3 and rate-control buffer models 0-3.
- `DSCC<n>_DSCC_PPS_CONFIG0` through `DSCC<n>_DSCC_PPS_CONFIG22`: DSC picture parameter set fields, including version, PPS identifier, line buffer depth, bits per component/pixel, VBR/simple/native modes, chunk size, picture/slice sizes, initial delays, BPG offsets, RC model size, flatness QP range, RC buffer thresholds, and range min/max QP plus BPG offsets for ranges 0-14.
- `DSCC<n>_DSCC_MEM_POWER_CONTROL`: default memory low-power state, memory power force/disable/state, and native 4:2:2 memory power fields.
- Error/statistics registers: squared error lower/upper for R/Y, G/Cb, B/Cr; max absolute error fields; rate buffer max fullness levels; rate-control buffer max fullness levels.
- `DSCC<n>_DSCC_TEST_DEBUG_BUS_ROTATE`: debug bus rotate fields for four debug buses.

### DSC perfmon blocks

The chunk defines perfmon blocks for DSC instances:

- `DC_PERFMON17_*` for DSC0.
- `DC_PERFMON18_*` for DSC1.
- `DC_PERFMON19_*` for DSC2.

Each block provides the same set of counter and monitor controls:

- `PERFCOUNTER_CNTL`: event select, counted-value select, increment mode, hardware-control select, run enable mode, count-off start disable, restart enable, interrupt enable, off-mask, active status, and counter select.
- `PERFCOUNTER_CNTL2`: counted value type, hardware stop selectors, count-off selector, and counter-control selector.
- `PERFCOUNTER_STATE`: packed state and state selector bits for counters 0-7.
- `PERFMON_CNTL`: monitor state, report count, count-off AND/OR selection, count-off interrupt enable/status/ack.
- `PERFMON_CNTL2`: count-off interrupt type, clock enable, run-enable start selector, and run-enable stop selector.
- `PERFMON_CVALUE_INT_MISC`: counter interrupt status/ack bits for counters 0-7 plus high counter-value bits.
- `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: counter value readback fields and read selector.

### DWB writeback, frame capture, CRC, overflow, and perfmon

The `dce_dc_wb0_dispdec_dwb_top_dispdec` block defines DWB0 top-level controls:

- `DWB_ENABLE_CLK_CTRL`: DWB enable, display clock gate disables, and test clock selection.
- `DWB_MEM_PWR_CTRL`: output FIFO and OGAM LUT memory power force/disable/state fields.
- `FC_MODE_CTRL`: frame capture enable/rate, crop enable, stereo eye selection/polarity, new-content marker, and current frame capture enable status.
- `FC_FLOW_CTRL`: first-pixel delay count.
- `FC_WINDOW_START`, `FC_WINDOW_SIZE`, `FC_SOURCE_SIZE`: X/Y origin, capture dimensions, and source dimensions.
- `DWB_UPDATE_CTRL`: update lock and update pending bits.
- `DWB_CRC_CTRL`, `DWB_CRC_MASK_R_G`, `DWB_CRC_MASK_B_A`, `DWB_CRC_VAL_R_G`, `DWB_CRC_VAL_B_A`: CRC enable/control, channel masks, and channel signatures.
- `DWB_OUT_CTRL`: output format, denorm mode, and output clamp max/min fields.
- `DWB_MMHUBBUB_BACKPRESSURE_CNT_EN` and `DWB_MMHUBBUB_BACKPRESSURE_CNT`: backpressure counter enable and max backpressure count.
- `DWB_HOST_READ_CONTROL`: host read rate control.
- `DWB_OVERFLOW_STATUS`: overflow flag, ack, mask, interrupt status, and interrupt type.
- `DWB_OVERFLOW_COUNTER`: overflow type and output X/Y count fields.
- `DWB_SOFT_RESET`: soft reset bit.
- `DWB_DEBUG_CTRL`: debug enable and debug select.

The `DC_PERFMON20_*` block mirrors the perfmon pattern above for the DWB0 writeback block.

### DWB color processing start

The chunk begins the `dce_dc_wb0_dispdec_dwbcp_dispdec` block:

- `DWB_HDR_MULT_COEF`: 19-bit HDR multiplier coefficient.
- `DWB_GAMUT_REMAP_MODE`: active gamut remap mode plus current mode readback.
- `DWB_GAMUT_REMAP_COEF_FORMAT`: coefficient format.
- `DWB_GAMUT_REMAPA_C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`: paired 16-bit coefficient fields.
- `DWB_GAMUT_REMAPA_C31_C32`: only the shift definitions for `C31` and `C32` are visible before the chunk ends.

## Control Flow

There is no runtime control flow. The only ordering is the generated declaration order:

1. Tail of a DC GPIO receive-enable register.
2. GPIO pull-up and AUX/DDC pad control fields.
3. UNIPHY1-UNIPHY3 reserved full-register fields.
4. DSC0, DSC1, and DSC2 compression/control/status/PPS fields.
5. Perfmon17-Perfmon19 for the DSC instances.
6. DWB0 top-level frame capture/output/CRC/overflow controls.
7. Perfmon20 for DWB0.
8. Start of DWB color processing and gamut remap coefficient fields.

Consumers provide the actual sequencing by reading/writing hardware registers with these masks. For example, driver code may lock updates through `DWB_UPDATE_CTRL`, configure frame capture window/source fields, enable CRC/output, and then poll status/interrupt fields. This chunk itself only provides constants for those operations.

## State and Data Model

The state modeled here is hardware register state. Most fields are narrow bitfields packed into 32-bit registers. Recurring patterns include:

- Single-bit enables/status/ack bits: clock enable, interrupt enable, overflow flags, update lock/pending, soft reset, debug enable.
- Paired 16-bit fields: dimensions, coefficient pairs, CRC masks/signatures, max absolute error pairs.
- Full 32-bit diagnostic/statistical fields: squared error lower/upper registers and UNIPHY reserved fields.
- Multi-counter packed state: perfmon state packs eight counter states and selectors into a single register.
- DSC PPS data: values map closely to Display Stream Compression PPS content and rate-control tables.

Some field names imply write-one-to-ack or latched-status semantics, such as `*_ACK`, `*_STATUS`, `*_INT_STATUS`, and `*_OVERFLOW_OCCURRED`. The header does not encode those semantics beyond the field locations.

## Dependencies

This chunk depends on the broader generated AMD DCN register ecosystem:

- Register address macros are not present here and must come from companion generated headers.
- Access helpers/macros in AMDGPU DC code use these constants to compose masked register writes and reads.
- The field names align with hardware blocks: DC GPIO/DCIO, DSC/DSCC/DSCCIF, DC perfmon, and DWB/DWBCP.
- Legal values, reset values, side effects, and read/write permissions are not present in this mask header; those must be sourced from hardware specifications or higher-level driver code.

There are no includes or C dependencies inside this line range because it is a pure macro body segment of a larger header.

## Risks and Edge Cases

- The chunk begins mid-register: `DC_GPIO_RXEN` shift definitions and earlier masks are outside this range. A merged report must connect these tail masks to the preceding chunk.
- The chunk ends mid-register: `DWB_GAMUT_REMAPA_C31_C32` masks are absent from this range and should be resolved from the following chunk.
- Reserved UNIPHY macros expose writable-looking full-width masks, but their names indicate reserved macro-control registers. Driver use should be treated as hardware-specific and potentially risky without documented values.
- Similar DSC blocks are repeated with instance-specific prefixes. Mechanical edits or consumers that assume all instances have identical visible fields should account for differences such as `DSCC0_DSCC_CONFIG0` having an `ALTERNATE_ICH_ENCODING_EN` field in this chunk while the visible `DSCC1/2` groups do not.
- Interrupt/status fields share registers with interrupt-enable and ack bits. Incorrect masked writes could accidentally acknowledge, mask, or enable interrupts.
- Several fields use full-width `0xFFFFFFFFL` masks or high-bit masks such as `0x80000000L`/`0xE0000000L`; consumers must use unsigned-safe register operations to avoid signed literal surprises in downstream code.
- This generated header provides no validation for DSC PPS parameter ranges beyond bit width. Higher-level code must ensure values are hardware-valid and DSC-compliant.

## Unresolved Cross-Chunk References

- Preceding chunk: complete `DC_GPIO_RXEN` context, including the register comment, all `*_SHIFT` definitions, and masks before `DC_GPIO_GENERICG_RXEN_MASK`.
- Following chunk: completion of `DWB_GAMUT_REMAPA_C31_C32`, including masks for `DWB_GAMUT_REMAPA_C31` and `DWB_GAMUT_REMAPA_C32`, and likely the remaining gamut remap A/B coefficient registers.
- Companion headers: register offsets and block-instance address mappings required to know the actual MMIO addresses for every macro group in this chunk.
- Driver users: higher-level AMDGPU DC code that determines legal programming order, locking, polling, and side-effect handling for GPIO/AUX, DSC, perfmon, and DWB registers.
