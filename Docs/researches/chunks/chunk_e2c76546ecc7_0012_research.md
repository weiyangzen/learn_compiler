# Chunk Research: chunk_e2c76546ecc7_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 27525-29892

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header slice. It contains only preprocessor `#define` constants and address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in the requested range.

The slice starts in the DIO global register section immediately after the last `DIO_CLK_CNTL` mask, then covers:

- DIO global power, stereo sync, reset, memory power status, clock gating, HDMI RX status timer, PSP interrupt, and generic interrupt fields.
- HPD0 through HPD5 hot-plug-detect register fields.
- DC_PERFMON19 performance counter and performance monitor fields.
- DP_AUX0 through DP_AUX4 complete AUX channel field sets.
- DP_AUX5 field sets through the start of `DP_AUX5_AUX_GTC_SYNC_STATUS`; the chunk ends after the first three shift definitions for that register, before its remaining shift and mask definitions.

## APIs And Exports

This chunk exports C preprocessor symbols for hardware register field positions and masks. The public surface is macro-only and follows the generated naming form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

No symbols have linkage, storage duration, type checking, or namespace scoping beyond normal preprocessor behavior. Consumers include AMD display code that builds register-field tables with macros such as `AUX_SF(...)` and `LE_SF(...)`; for example, DCN AUX and link-encoder headers refer to `DP_AUX0_AUX_CONTROL`, `DP_AUX0_AUX_SW_STATUS`, `DP_AUX0_AUX_SW_DATA`, `DP_AUX0_AUX_INTERRUPT_CONTROL`, and `HPD0_DC_HPD_CONTROL` field names that are defined in this slice.

## Register Groups

The DIO global section defines bit fields for coarse block management:

- `DIO_POWER_MANAGEMENT_CNTL`: reset assertion and all-busy-off status/control bits.
- `DIO_STEREOSYNC_SEL`: generic stereo sync source selection fields.
- `DIO_SOFT_RESET` and `DIG_SOFT_RESET`: reset bits for DACA/audio/SPDIF/DB clock/DVO and DIG A-G front-end/back-end blocks.
- `DIO_MEM_PWR_STATUS1`: AFMT0-AFMT5 memory power state bits.
- `DIO_CLK_CNTL2` and `DIO_CLK_CNTL3`: DIO test clock selection plus SOCCLK/SYMCLK clock gate disable bits for AFMT and TMDS paths.
- HDMI RX status timer, PSP interrupt status/clear, and generic interrupt message/clear fields.

The HPD sections are repeated for `HPD0` through `HPD5`. Each HPD instance defines identical field layout for:

- `DC_HPD_INT_STATUS`: interrupt status, live/delayed sense, RX interrupt status, and connect/disconnect filter timer values.
- `DC_HPD_INT_CONTROL`: interrupt ack, polarity, enable, RX ack, and RX enable.
- `DC_HPD_CONTROL`: connection timer, RX interrupt timer, and HPD enable.
- `DC_HPD_FAST_TRAIN_CNTL`: fast-training connect delays and enable bits.
- `DC_HPD_TOGGLE_FILT_CNTL`: connect/disconnect interrupt filter delays.

The `DC_PERFMON19` section defines a single DIO display performance monitor block. It covers counter event selection, counted-value selection, increment/run/restart/interrupt controls, eight counter state fields, performance monitor state and repeat count, counter-off interrupt status/ack bits, clock/run-enable selection, and low/high counter value fields.

The DP AUX sections are repeated for `DP_AUX0` through `DP_AUX5`, with `DP_AUX5` incomplete at the line-range boundary. Each complete AUX instance covers:

- `AUX_CONTROL`: enable, reset, reset-done, LS read/update, HPD-disconnect handling, mode detection, HPD select, impedance calibration request, test/deglitch, and spare bits.
- `AUX_SW_CONTROL`: software transaction trigger, LS read trigger, start delay, and write byte count.
- `AUX_ARB_CONTROL`: arbitration priority, register access status, queued-go controls, software/DMCU request and done bits. Some request and pending aliases intentionally share the same shift and mask.
- `AUX_INTERRUPT_CONTROL`: SW done, LS done, GTC sync lock done, and GTC sync error interrupt/ack/mask bits.
- `AUX_SW_STATUS`, `AUX_LS_STATUS`, and `AUX_GTC_SYNC_STATUS`: done/request flags, timeout state, timeout/overflow/HPD-disconnect and protocol receive error indicators, reply byte count, and channel-specific status bits such as arbitration status, CP IRQ, LS updated/ack, GTC NACK, and GTC master request.
- `AUX_SW_DATA` and `AUX_LS_DATA`: byte data, index, read/write, and autoincrement controls.
- AUX DPHY TX/RX reference, control, and status fields for timing, receive windows, precharge, phase detection, timeout, thresholds, and measured half-symbol periods.
- `AUX_GTC_SYNC_ERROR_CONTROL` and `AUX_GTC_SYNC_CONTROLLER_STATUS`: thresholds, lock acquisition timeout/retry controls, lock/error status, ack bits, and controller state.

## Control Flow

There is no local control flow. Runtime behavior is created by consumers that use these constants to pack and unpack MMIO register fields:

1. A caller selects a DCN/DCE register address and field metadata table.
2. The relevant `__SHIFT` and `_MASK` constants are compiled into register-field descriptors or used directly in bit operations.
3. Driver code reads or writes an MMIO register, masks the target bits, shifts values into or out of the field, and then polls or acknowledges status when required.

The most visible downstream flows implied by this chunk are HPD interrupt handling, AUX software transactions, AUX arbitration between software and DMCU, link-service status reads, GTC sync lock/error interrupt handling, DIO reset/clock/power management, and DC performance counter programming.

## State

This chunk itself stores no runtime state. It describes hardware-backed state that lives in DCN MMIO registers.

Important state modeled by the macros includes:

- Sticky or transient interrupt status and acknowledge bits for HPD, AUX, GTC sync, PSP, generic DIO interrupts, and performance counters.
- Enable/reset fields that change whether hardware blocks are active, held in reset, or clock gated.
- Timer, delay, threshold, byte count, index, and reply-count fields that determine transaction timing and data interpretation.
- Read-only or status-like fields such as `AUX_RESET_DONE`, HPD sense, AUX done/request, DPHY active/state, LS updated, and performance monitor active/counter state.
- Aliased AUX arbitration fields where "use request" and "pending request" share identical masks, so access direction and hardware semantics must come from the register specification and consuming code rather than the macro names alone.

## Dependencies

Direct dependencies are the paired address header and generated register tables that supply the corresponding register address macros. The shift/mask header is not sufficient by itself; consumers need the `mm...` register addresses and the display register accessor framework.

Driver dependencies visible from nearby AMD display code include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h`, whose AUX field-list macros consume the DP_AUX0 field names from this slice.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h`, whose link encoder field lists consume DP_AUX0 and HPD0 field names from this slice.
- IRQ service code that references HPD interrupt status/control definitions, although some HPD masks are also locally duplicated there.

Hardware dependencies include DCN 1.0 DIO, HPD, DC_PERFMON, and DP AUX register layout compatibility. These constants are only correct for ASIC/register blocks matching this generated header.

## Risks

- **Generated-header integrity:** A wrong shift or mask silently corrupts MMIO field operations and can manifest as bad HPD detection, broken AUX/I2C-over-AUX transactions, failed link training, incorrect interrupt acknowledgement, or misleading performance counters.
- **Boundary incompleteness:** The chunk ends inside `DP_AUX5_AUX_GTC_SYNC_STATUS`. Research or regeneration must include the next chunk to document the remaining DP_AUX5 status fields and masks.
- **Instance repetition drift:** HPD0-HPD5 and AUX0-AUX5 mostly repeat the same field layout with different prefixes. A single divergent generated macro would be easy to miss in manual review and could break only one connector/AUX channel.
- **Ack/status semantics:** Many fields are status, ack, mask, or enable bits. The macros do not encode whether a field is read-only, write-one-to-clear, write-one-to-ack, sticky, or self-clearing; incorrect consumers can lose interrupts or poll stale state.
- **Alias ambiguity:** AUX arbitration request and pending-request names share the same bit position and mask. Generic code that treats every macro name as an independent field can double-count or misunderstand these aliases.
- **Preprocessor namespace collision:** All definitions are unscoped global macros. Including multiple ASIC generations with incompatible names in one translation unit would require careful include ordering and guard discipline.
- **Literal width assumptions:** Masks use `L` suffixes, including high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Consumers should use unsigned 32-bit register operations to avoid signed-long surprises on unusual build targets.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the `DIO_CLK_CNTL` register field set; this chunk starts with only `DIO_CLK_CNTL__DISPCLK_G_DIGG_GATE_DIS_MASK`.
- The following chunk is needed for the rest of `DP_AUX5_AUX_GTC_SYNC_STATUS`, the closing of the DP_AUX5 block, and the next `dce_dc_dio_dp_aux6_dispdec` address block.
- The paired DCN 1.0 register address header is outside this slice and is required to map these field masks to MMIO offsets.
- The generated-header provenance and any script/source database that produced these values are not visible in this chunk.
- Full behavior of HPD IRQ handling, AUX transaction sequencing, DIO power/reset sequencing, and performance monitor programming is implemented in other driver files; this chunk only exposes the bit layout used by those flows.
