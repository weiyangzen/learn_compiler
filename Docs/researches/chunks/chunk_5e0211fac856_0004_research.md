# Chunk Research: chunk_5e0211fac856_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 7319-9647

## Scope and Role

This chunk is a generated-style AMD DCE 12.0 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `MASK` values for fields in display-core, DCIO, DDC/I2C, interrupt, memory-power, clock, GPIO, UNIPHY, panel-power, backlight, GPU timer, and impedance-calibration registers.

The visible section starts in the middle of the `DAC_FIFO_STATUS` register definition and then covers complete register groups from `DC_I2C_CONTROL` through `DCIO_IMPCAL_CNTL_CD`. It ends immediately before the `UNIPHY_IMPCAL_PSW_CD` group, so the final impedance-calibration family continues in the next chunk.

This file does not implement executable logic. Its role is to provide stable symbolic bit positions and masks used by AMDGPU display code when composing, updating, or decoding MMIO register values.

## Visible API Surface

- `DAC_FIFO_STATUS` tail fields expose FIFO recalibration, min/max recomputation, calibrated status, overwrite level, average level, minimum level, and maximum level masks. The shift definitions for the early fields begin before this chunk.
- `DC_I2C_*` register groups define the display-controller I2C/DDC engine:
  - `DC_I2C_CONTROL` for starting transactions, soft/send/status reset, DDC line selection, and transaction count.
  - `DC_I2C_ARBITRATION` for software priority, register access status, queued-go behavior, aborting hardware or software transfers, and ownership handoff between software and DMCU.
  - `DC_I2C_INTERRUPT_CONTROL` for software-done and DDC1-DDC6/DDCVGA hardware-done interrupt, acknowledge, and mask bits.
  - `DC_I2C_SW_STATUS` for software status, done, aborted, timeout, interrupted, buffer overflow, stopped-on-NACK, per-transaction NACK indicators, and request state.
  - `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC6_HW_STATUS` and `DC_I2C_DDCVGA_HW_STATUS` for hardware status, done/request/urgent bits, EDID detect status, valid-try count, and EDID detect state.
  - `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC6_SPEED` plus `DC_I2C_DDCVGA_SPEED` for threshold, stall-filter behavior, start/stop timing control, and prescale.
  - `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC6_SETUP` plus `DC_I2C_DDCVGA_SETUP` for data/clock drive enable, data-drive select, EDID detect enable/mode, channel enable, intra-byte delay, intra-transaction delay, and time limit.
  - `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3` for per-slot read/write, stop-on-NACK, ACK-on-read, start, stop, and byte count controls.
  - `DC_I2C_DATA` for data read/write value, FIFO/index field, and index-write selector.
  - `DC_I2C_EDID_DETECT_CTRL` for EDID detect timeout.
  - `DC_I2C_READ_REQUEST_INTERRUPT` for read-request interrupt enables, acknowledge bits, interrupt status, and a generic I2C done interrupt.
- `GENERIC_I2C_*` groups mirror a generic I2C engine with control, interrupt, status, speed, setup, transaction, data, and pin-selection fields.
- `DCO_SCRATCH0` through `DCO_SCRATCH7` expose full-width 32-bit scratch register masks.
- `DCE_VCE_CONTROL` exposes video pipe and audio stream selection for display/VCE routing.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE11` define a large interrupt-status namespace for display events. Visible fields include CRTC set/force-count/vertical-interrupt/generic/extension triggers, HPD and DDC GPIO events, DC GPIO events, DCFE/DMIF events, display-pipe line buffer events, AZ audio events, DCP events, SCL events, DCCG performance counters, VBIOS software interrupt, DC underflow, DMCU firmware interrupt, ABM, VUPDATE/VBLANK, DIG and DIGLP stream-disable events, range-timing updates, and DCE/DCCG counter interrupts.
- `DCO_MEM_PWR_STATUS`, `DCO_MEM_PWR_CTRL`, and `DCO_MEM_PWR_CTRL2` define power-state status and controls for display memories such as VGA, LB, DCP, SCL, I2C, DMCU, ABM, BLND, CRTC, DWB, MPC, FMT, and CM memories, plus memory power-control enable and shutdown-disallow masks.
- `DCO_CLK_CNTL`, `DCO_CLK_CNTL2`, and `DCO_CLK_CNTL3` expose clock gating, clock enable, clock ratio, global clock enable, and gating-disable fields for display subsystem blocks such as DISPCLK, DCFCLK, DENTIST, DPREFCLK, UNIPHYA-G, DCCG, DIG, CRTC, DWB, DCP, DMCU, ABM, BLND, MPC, VPG, AFMT, FMT, I2C, AUX, LVTMA, GPIO, GSL, GPU timer, DDC, and MEM_PWR.
- `DCO_POWER_MANAGEMENT_CNTL`, `DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DIG_SOFT_RESET_2`, and `DCIO_SOFT_RESET` provide display/PHY reset and power-management bitfields. They include soft reset masks for DVO, DIG, DVOA, DVOE, LVTMA, UNIPHY A-G, DSYNC A-G, DAC A, DCRXPHY, DPHY, ZCAL, and low-power UNIPHY/DSYNC pairs.
- `DCO_STEREOSYNC_SEL` and `DCO_SOFT_RESET` expose stereo-sync selection and output reset controls.
- `DCO_MEM_PWR_STATUS1` gives additional memory power-status fields for DPG memories.
- `DCO_HDMI_RXSTATUS_TIMER_CONTROL` provides HDMI RX status timer width, base-period, base-multiplier, and base-type masks.
- `DCO_PSP_INTERRUPT_STATUS`, `DCO_PSP_INTERRUPT_CLEAR`, `DCO_GENERIC_INTERRUPT_MESSAGE`, and `DCO_GENERIC_INTERRUPT_CLEAR` define PSP and generic interrupt message/clear fields.
- `FMT_MEMORY0_CONTROL` through `FMT_MEMORY5_CONTROL` define formatter memory shutdown, deep-sleep, light-sleep, and memory power-control enable fields.
- `DC_GENERICA` and `DC_GENERICB` expose generic 32-bit display-core registers.
- `DC_PAD_EXTERN_SIG`, `DC_REF_CLK_CNTL`, and `DC_GPIO_DEBUG` cover external pad signal selection, reference-clock controls, and GPIO debug select/enable fields.
- `UNIPHYA_LINK_CNTL` through `UNIPHYG_LINK_CNTL` define per-link pixel-valid reset, pixel-frequency-change, minimum pixel-valid low duration, per-channel inversion, lane-stagger delay, and HPD link-enable mask fields.
- `UNIPHYA_CHANNEL_XBAR_CNTL` through `UNIPHYG_CHANNEL_XBAR_CNTL` define channel source crossbar selection and link-enable fields for each UNIPHY block.
- `DCIO_WRCMD_DELAY` exposes write-command delay fields for DCIO command spacing.
- `DC_DVODATA_CONFIG` exposes DVO data clock inversion and sync selection fields.
- `LVTMA_PWRSEQ_CNTL`, `LVTMA_PWRSEQ_STATE`, `LVTMA_PWRSEQ_REF_DIV`, `LVTMA_PWRSEQ_DELAY1`, and `LVTMA_PWRSEQ_DELAY2` define panel/backlight power-sequencing bits, target/current state fields, reference divider, and sequencing delay fields.
- `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, and `BL_PWM_GRP1_REG_LOCK` define backlight PWM source select, enable, active-int-frac counter, period, and grouped register-lock/update behavior.
- `DCIO_GSL_GENLK_PAD_CNTL`, `DCIO_GSL_SWAPLOCK_PAD_CNTL`, `DCIO_GSL0_CNTL`, `DCIO_GSL1_CNTL`, and `DCIO_GSL2_CNTL` define genlock/swaplock pad mode/mux/output-enable and GSL routing controls.
- `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_P_FLIP`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL` define GPU timer trigger positions, pipe/CRTC selection, read value, and read latch controls.
- `DCIO_CLOCK_CNTL` and `DCO_DCFE_EXT_VSYNC_CNTL` expose DCIO clock gating and external VSYNC source/polarity/insertion controls.
- `DCIO_DPHY_SEL` exposes DPHY lane selector fields for lanes 0-3.
- `UNIPHY_IMPCAL_LINKA`, `UNIPHY_IMPCAL_LINKB`, `UNIPHY_IMPCAL_LINKC`, and `UNIPHY_IMPCAL_LINKD` define per-link impedance-calibration enable, calibration output, error, error acknowledge, calibration value, step delay, override value, override enable, and selection fields.
- `UNIPHY_IMPCAL_PERIOD` defines the full-width calibration period field.
- `AUXP_IMPCAL` and `AUXN_IMPCAL` define AUX positive/negative impedance-calibration enable, output, error, acknowledge, value, step delay, override, and override-enable fields.
- `DCIO_IMPCAL_CNTL` and `DCIO_IMPCAL_CNTL_CD` define impedance-calibration control override, soft reset, status, arbitration state, and, for the non-CD variant, AUX calibration interval.
- `UNIPHY_IMPCAL_PSW_AB` defines calibration pull-switch fields for links A and B.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access expressions.

The implied use pattern is:

1. Select a register by name through a companion offset-definition header.
2. Compose or isolate a field value with the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` macros from this file.
3. Read, write, or update the hardware register through AMDGPU display register helpers in other source files.

The only sequencing semantics visible here are encoded by register families and field names. For example, I2C operation likely uses control/arbitration/status/transaction/data registers together; panel power sequencing likely uses LVTMA control/state/delay registers together; impedance calibration likely uses per-link calibration registers with shared control/status registers.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions inside 32-bit MMIO registers.
- Naming consistently follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code can use this convention to derive field packing/unpacking without hard-coded constants.
- Repeated hardware instances are represented by repeated register groups:
  - DDC channels 1-6 plus DDCVGA.
  - Generic transaction slots 0-3 for DC I2C.
  - Scratch registers 0-7.
  - Display interrupt continuation registers 0-11.
  - Formatter memories 0-5.
  - UNIPHY links A-G and impedance-calibration links A-D in this chunk.
- Most masks are 32-bit constants with `L` suffix. Multi-bit fields use contiguous masks that match their shift values; single-bit fields use one-bit masks.
- Several fields use full-width masks, such as scratch registers, generic registers, GPU timer read value, and impedance-calibration period.

## Dependencies and Integration Points

- This header depends on the companion DCE 12.0 register-offset/address headers for the actual register addresses. This chunk only supplies bit shifts and masks.
- Driver call sites likely combine these macros with AMDGPU register helper macros such as field set/get/update patterns. Those helpers are outside this chunk.
- The names are part of the DCE/DC hardware contract. They must align with the generated register database used by other ASIC register headers and by display core code.
- The `DC_I2C_*` and `GENERIC_I2C_*` constants integrate with DDC, EDID, AUX/I2C-over-display, and firmware/DMCU arbitration code.
- The `DISP_INTERRUPT_STATUS*` constants integrate with interrupt service paths that decode display events and acknowledge or mask interrupt sources in separate control registers.
- The `DCO_MEM_PWR_*`, `DCO_CLK_*`, and reset constants integrate with power sequencing, clock gating, display bring-up, suspend/resume, and block reset paths.
- The `UNIPHY*`, `DCIO*`, `LVTMA*`, `BL_PWM*`, and impedance-calibration constants integrate with link encoder setup, panel/backlight control, PHY calibration, and display output routing.

## Risks and Invariants

- Because this file encodes hardware bit positions, a one-bit shift or mask error can silently program the wrong field. The risk is high for repeated groups such as DDC1-DDC6, UNIPHYA-G, and interrupt continuation registers where copy/paste or generator errors are hard to detect by inspection.
- The chunk begins mid-register at `DAC_FIFO_STATUS`; any per-register analysis or regeneration must preserve the fields from the previous chunk to avoid producing an incomplete definition.
- The chunk ends before `UNIPHY_IMPCAL_PSW_CD`; the impedance-calibration family is incomplete without the following chunk.
- Many fields are write-one-to-clear, acknowledge, interrupt-mask, reset, or ownership-handoff bits by naming convention. Incorrect read-modify-write behavior in consumers could clear pending events, leave interrupts masked, abort transfers, or hold blocks in reset.
- The DDC/I2C arbitration fields encode ownership between software, hardware, and DMCU. Code that ignores the request/done protocol could race firmware or hardware transfers.
- The interrupt-status register series is wide and sparse. Consumers must use the correct continuation register for each interrupt source; reusing a similarly named field from another continuation register would decode or clear the wrong event.
- Power, clock, and reset fields are tightly coupled to hardware sequencing. Setting a clock gate or memory shutdown bit while a dependent block is active can produce hangs, underflows, or lost display output.
- `MASK_MASK` names, such as interrupt mask fields ending in `_MASK_MASK` and `UNIPHY_LINK_ENABLE_HPD_MASK_MASK`, are intentional products of the register-field naming convention. Automated tooling must not collapse or "deduplicate" the repeated word.
- Full-width masks such as `0xFFFFFFFFL` must be handled carefully in signed contexts; consumers should treat register values as unsigned 32-bit quantities.

## Unresolved Cross-Chunk References

- Lines before 7319 contain the start of `DAC_FIFO_STATUS`, including the register comment and earlier shift definitions. This chunk only sees the tail of that group.
- The matching register address definitions are not in this file range; they are expected in companion `dce_12_0_offset.h` or related ASIC register headers.
- The code that consumes these macros for I2C/DDC transactions, interrupt handling, clock/power gating, link setup, backlight/panel sequencing, and impedance calibration is outside this chunk.
- The final visible group, `DCIO_IMPCAL_CNTL_CD`, ends at its `IMPCAL_ARB_STATE_MASK`; the next register group `UNIPHY_IMPCAL_PSW_CD` starts at line 9648 outside the requested range.
- Link and calibration groups for UNIPHY links E/F/G and additional AB/CD/EF pull-switch controls appear to continue after this chunk and are needed for a whole-file view of DCIO impedance calibration.
