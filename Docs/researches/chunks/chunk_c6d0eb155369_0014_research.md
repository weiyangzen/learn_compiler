# Chunk Research: chunk_c6d0eb155369_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 32398-34768

## Scope

This chunk is a generated register-field mask/shift section for AMD DCN 2.1 display hardware. It contains preprocessor constants only: no C functions, no structs, no executable statements, and no local type definitions. The exposed API surface is the set of `#define` names consumed by AMDGPU display code through register helper macros that combine register addresses from adjacent generated headers with these field shifts and masks.

The chunk begins in the middle of `OTG5_OTG_DSC_START_POSITION`, after the `*_X__SHIFT` macro defined just before this range, and ends in the middle of `DP_AUX3_AUX_SW_STATUS`, before the remaining masks and subsequent AUX3 registers. Those partial boundaries are cross-chunk dependencies.

## Register API Blocks

### OTG5 tail

Lines 32398-32424 finish `OTG5_OTG_DSC_START_POSITION` and define `OTG5_OTG_PIPE_UPDATE_STATUS` plus `OTG5_OTG_SPARE_REGISTER`. These macros expose DSC start line/X masks, pipe-update state bits for flip, DC register update, cursor update, clear bits, and vertical-update keepout status. They represent state observed or acknowledged by timing generator 5 logic.

### OPTC misc

Lines 32427-32533 cover `dce_dc_optc_optc_misc_dispdec`:

- `DWB_SOURCE_SELECT` selects OPTC sources for DWB0-DWB2.
- `GSL_SOURCE_SELECT` selects GSL ready sources and timing sync source.
- `OPTC_CLOCK_CONTROL` gates or observes OPTC display clock state and test clock selection.
- `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL2`, `ODM_MEM_PWR_CTRL3`, and `ODM_MEM_PWR_STATUS` define power force/disable/mode/status fields for ODM memories 0-11.
- `OPTC_MISC_SPARE_REGISTER` exposes an 8-bit spare field.

These definitions are likely used by ODM/OPTC setup and power-management paths. No policy is present here; the masks encode hardware field positions used elsewhere.

### OPTC perfmon 17

Lines 32536-32671 define `DC_PERFMON17_*` fields under `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`. The block includes counter control, secondary counter control, per-counter state selectors for counters 0-7, perfmon global control, run-enable control, counter-value interrupt status/ack fields, and low/high readout fields.

The perfmon control macros express a state machine external to this header: event selection, counted value type, hardware stop sources, count-off selection, run-enable start/stop, interrupt enable/status/ack, and read selection. The header only provides bit layout constants.

### DIO I2C/DDC

Lines 32674-33127 define `dce_dc_dio_dout_i2c_dispdec` I2C/DDC field layouts:

- `DC_I2C_CONTROL`, `DC_I2C_ARBITRATION`, and `DC_I2C_INTERRUPT_CONTROL` cover software/hardware engine enable, reset, arbitration requests/done bits, DMCU register access requests, done/ack/mask interrupt bits, and EDID-detect interrupt bits.
- `DC_I2C_SW_STATUS` and `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC5_HW_STATUS` expose request/done/status, timeout/overflow/invalid-reply conditions, EDID detect status, valid-try count, and detect state.
- `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC5_SPEED` define threshold/filter/start-stop/prescale timing fields.
- `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC5_SETUP` define data/clock drive, reset length, EDID detect enable/mode, bus enable, intra-byte/transaction delay, and time limit fields.
- `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3`, `DC_I2C_DATA`, and `DC_I2C_EDID_DETECT_CTRL` define transaction direction, stop-on-NACK, start/stop flags, byte count, indexed FIFO data access, EDID detect wait/try/reset fields.
- `DC_I2C_READ_REQUEST_INTERRUPT` exposes per-DDC read-request occurred/int/ack/mask groups for DDC1-DDC6 and DDCVGA, plus global ack enable and interrupt type.

This block provides the bit constants needed for DDC/EDID transactions and interrupt handling. Repeated DDC1-DDC5 patterns imply driver loops or table macros can select per-channel register sets from generated address and mask headers.

### DIO common control

Lines 33129-33270 define common DIO control/status fields:

- `DIG_SOFT_RESET` has FE/BE reset bits for DIGA-DIGG.
- `DIO_MEM_PWR_STATUS1` reports DIO memory power states for DTO, SYMCLK FE, DIG, DPSTREAM, DP encoder, AUX, and DPHY SYMCLK memories.
- `DIO_CLK_CNTL2` and `DIO_CLK_CNTL3` provide clock selection, clock-on status, gate-disable, force/enable, PHYASYMCLK root selection, and DPREFCLK source selection fields.
- `DIO_HDMI_RXSTATUS_TIMER_CONTROL` defines HDMI RX status timer compare and source selection.
- `DIO_PSP_INTERRUPT_STATUS`, `DIO_PSP_INTERRUPT_CLEAR`, `DIO_GENERIC_INTERRUPT_MESSAGE`, and `DIO_GENERIC_INTERRUPT_CLEAR` provide narrow PSP/generic interrupt message and clear fields.

These are global DIO controls with high risk if masks are wrong: clock mux and reset fields affect multiple display outputs.

### HPD0-HPD4

Lines 33272-33509 define repeated hot-plug-detect blocks for HPD0 through HPD4. Each instance has:

- `DC_HPD_INT_STATUS`: interrupt status, live/delayed sense, RX interrupt status, connect/disconnect filter timer values.
- `DC_HPD_INT_CONTROL`: interrupt ack, polarity, enable, RX interrupt ack, RX interrupt enable.
- `DC_HPD_CONTROL`: connection timer, RX interrupt timer, HPD enable.
- `DC_HPD_FAST_TRAIN_CNTL`: AUX TX delay, fast-train delay, AUX TX enable, fast-train enable.
- `DC_HPD_TOGGLE_FILT_CNTL`: connect/disconnect interrupt delay fields.

The control flow is implicit: HPD code writes enable/timer/polarity fields, reacts to status bits, and writes ack fields to clear interrupts. This chunk does not define HPD5 or later, so any full HPD table must use adjacent chunks.

### DIO perfmon 18

Lines 33512-33647 define `DC_PERFMON18_*` with the same structural pattern as perfmon 17: counter event/control, counted-value type, hardware stop sources, counter state fields, perfmon state/rpt/count-off interrupt fields, run-enable controls, per-counter interrupt status/ack, counter value high/low, and read selector fields. This instance belongs to the DIO perfmon address block rather than the OPTC perfmon block.

### DP AUX0-AUX2

Lines 33650-34661 define three complete DisplayPort AUX channel blocks: `DP_AUX0_*`, `DP_AUX1_*`, and `DP_AUX2_*`. Each channel repeats the same register-field API:

- `AUX_CONTROL`: channel enable/reset/reset-done, LS read enable/update disable, HPD disconnect ignore, mode detect, HPD selection, impedance calibration request enable, test mode, deglitch enable, and spare bits.
- `AUX_SW_CONTROL`: software go, link-service read trigger, start delay, write byte count.
- `AUX_ARB_CONTROL`: arbitration priority/status, no-queued-go controls, software and DMCU register-use request/pending/done bits. Some fields intentionally alias request and pending at the same shift/mask.
- `AUX_INTERRUPT_CONTROL`: software done, link-service done, GTC sync lock done, and GTC sync error interrupt/ack/mask fields.
- `AUX_SW_STATUS` and `AUX_LS_STATUS`: done/request, timeout state, timeout, overflow, HPD disconnect, partial byte, non-AUX mode, min-count violation, invalid stop/sync/start/receive conditions, reply byte count, arbitration status or CP IRQ/update ack fields.
- `AUX_SW_DATA` and `AUX_LS_DATA`: indexed byte access fields for software and link-service FIFOs.
- `AUX_DPHY_TX_REF_CONTROL`, `AUX_DPHY_TX_CONTROL`, `AUX_DPHY_RX_CONTROL0`, `AUX_DPHY_RX_CONTROL1`, `AUX_DPHY_TX_STATUS`, and `AUX_DPHY_RX_STATUS`: physical-layer timing, transmit precharge, receive windows, thresholds, timeout, and active/state/period readback fields.
- `AUX_GTC_SYNC_CONTROL`, `AUX_GTC_SYNC_ERROR_CONTROL`, `AUX_GTC_SYNC_CONTROLLER_STATUS`, and `AUX_GTC_SYNC_STATUS`: GTC sync enable, impedance calibration, lock acquisition/maintenance timing, retry/error thresholds, lock/timeout/critical-error status and ack bits, protocol error/status bits, NACK, and master request status.
- `AUX_PHY_WAKE_CNTL`: PHY wake go, pending, priority, and ack bits.

These masks are the interface between AUX transaction code and hardware. The repeated channel pattern is important: mistakes in one channel's generated constants can produce per-connector failures that are hard to diagnose because the software logic may be shared.

### DP AUX3 start

Lines 34664-34768 start `dce_dc_dio_dp_aux3_dispdec` and define complete `DP_AUX3_AUX_CONTROL`, `DP_AUX3_AUX_SW_CONTROL`, `DP_AUX3_AUX_ARB_CONTROL`, and `DP_AUX3_AUX_INTERRUPT_CONTROL` blocks, then begin `DP_AUX3_AUX_SW_STATUS`. The range ends after `AUX_SW_RX_TIMEOUT_STATE_MASK`; the remaining `DP_AUX3_AUX_SW_STATUS` masks and later AUX3 registers continue after this chunk.

## Control Flow and State

There is no executable control flow in this chunk. Runtime control flow is created by code that includes this header and uses the constants in register read/modify/write operations. The visible state categories are:

- Sticky or live status bits: update pending/taken, I2C/AUX done/request, HPD sense/status, perfmon active/status, GTC sync lock/error status.
- Write-one/ack/clear style fields: `*_ACK`, `*_CLEAR`, and interrupt ack macros for I2C, HPD, AUX, perfmon, and generic/PSP interrupt handling.
- Configuration fields: source selects, clock gates/selectors, memory power modes, I2C speeds/setup/transactions, HPD timers, AUX timing/PHY/GTC parameters.
- Arbitration and ownership fields: I2C and AUX software/DMCU register-use request, pending, and done bits.

The field naming implies several state machines outside this chunk: OTG pipe update, perfmon counter run/stop, I2C transaction/EDID detect, HPD debounce/interrupt handling, AUX software/link-service transactions, AUX DPHY RX/TX, and AUX GTC synchronization.

## Dependencies

This header depends on generated register address headers and register access helpers elsewhere in AMDGPU DC code. The macros here are useful only when paired with matching register offset macros for DCN 2.1 ASICs. It also depends on naming stability: higher-level register tables typically use token-pasting or initializer macros that expect exact names such as `DP_AUX0_AUX_CONTROL__AUX_EN_MASK`.

The file is likely generated from ASIC register specifications. Manual edits risk diverging from hardware docs and from sibling generated headers such as offset/default headers for the same IP blocks.

## Risks

- Boundary partials: `OTG5_OTG_DSC_START_POSITION` starts before this chunk and `DP_AUX3_AUX_SW_STATUS` continues after this chunk. A merged report must reconcile those with adjacent chunks.
- Aliased fields: AUX arbitration defines `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` at the same shift/mask, likewise DMCU request/pending. Consumers must understand whether these are semantic aliases or read/write views of the same bit.
- Repeated channel blocks: DDC, HPD, and AUX instances repeat nearly identical bit layouts. Copy/generation errors may compile cleanly but misprogram only one connector/channel.
- Interrupt naming ambiguity: fields ending in `_MASK_MASK` are generated from hardware fields named `*_MASK`; access helper code must distinguish the macro suffix from the semantic interrupt mask bit.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned/register-helper treatment. Signed interpretation of `long` constants could be risky on unusual build assumptions, though Linux register helpers generally operate on fixed-width unsigned values.
- Hardware side effects are not visible here. Ack/clear fields may be write-one-to-clear or have ordering requirements defined in driver code or hardware specs, not in this mask header.

## Unresolved Cross-Chunk References

- The `OTG5_OTG_DSC_START_POSITION__OTG_DSC_START_POSITION_X__SHIFT` macro is outside the requested range at line 32397, while its remaining shift/mask definitions are inside this chunk.
- Earlier OTG5 timing, request, DRR, and range interrupt fields precede this slice and are needed for a complete OTG5 section summary.
- DDC6 and DDCVGA appear only in `DC_I2C_READ_REQUEST_INTERRUPT`; matching speed/setup/status blocks are not visible in this chunk and may live elsewhere or not exist for this ASIC.
- HPD5 and any later HPD instances are not present in this range; a whole-file report should check adjacent chunks for the complete HPD population.
- `DP_AUX3_AUX_SW_STATUS` is incomplete in this chunk. Lines after 34768 contain the remaining masks and subsequent AUX3 LS/data/DPHY/GTC/PHY_WAKE blocks.
- Consumers of these macros are not visible in this chunk, so exact call sites, register table wiring, and runtime sequencing must be resolved from AMDGPU DC source files and sibling generated headers.
