# Chunk Research: chunk_2c36c7b49fe1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 4964-7318

## Scope

This chunk is a middle slice of the AMD DCE 12.0 register shift/mask header. It contains only preprocessor definitions: each register block is introduced by a `//REGISTER_NAME` comment and followed by `#define` constants for field bit shifts and field masks. There are no functions, types, storage definitions, or executable statements in this range.

The requested line range starts inside the `DMCU_INTERRUPT_TO_UC_EN_MASK` block and ends inside the `DAC_FIFO_STATUS` block. Those two partial blocks need neighboring chunks for their full field lists.

## APIs And Data Defined

- The chunk exposes C preprocessor macros consumed by AMDGPU display code and register helper macros. The local naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- DMCU interrupt and mailbox-related macros cover `DMCU_INTERRUPT_TO_UC_EN_MASK`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `DC_DMCU_SCRATCH`, `DMCU_INT_CNT`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, `DMCU_UC_CLK_GATING_CNTL`, and master/slave communication data, command, and control registers.
- Backlight and ABM level macros cover `BL1_PWM_*` ambient/user/target/current/final/minimum duty fields, ABM control, update sample-rate control, and group-2 register locking.
- DMCU interrupt extension macros cover `_1` interrupt enable, XIRQ selection, and status fields for DCFEV power, vblank, range timing update, generic DMCU interrupts, and DPRX interrupt sources. The DPRX groups include status, UC enable, and XIRQ selection definitions for stream, DPHY error, AUX/I2C/CPU, timeout, HPD, MST, and SDP-related events.
- ABM1 image-analysis macros cover `DC_ABM1_CNTL`, IPCSC coefficient selection, ACE offsets/slopes and thresholds, HGLS read progress, histogram/gamma and local scene controls, luma sums/min/max/filtering, pixel counts, overscan bins, sample rates, bin shift indexes, and 24 histogram result registers.
- Perfmon interrupt macros cover `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`, and corresponding `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`.
- Azalia display-audio macros cover controller clock gating, audio DTO, SOCCLK control, underflow filler, data/BDL/RIRB/CORB DMA controls, cyclic-buffer position/sync, payload capabilities, stream arbitration, input/output CRC controls/results, memory power control/status, codec root/function parameters, power/reset/subsystem/converter controls, port connectivity override fields, and GTC group offsets.
- DAC macros begin at `DAC_ENABLE` and cover source selection, CRC controls/results masks, sync tristate, stereosync, autodetect controls/status/interrupts, forced output, powerdown, comparator enable/output, power control, DFT config, and the beginning of FIFO status.

## Control Flow

This range has no direct control flow. Runtime behavior occurs only when other AMDGPU display code includes this header and uses these macros to compose MMIO register reads, writes, and read-modify-write operations.

The implied hardware control flows are register-driven:

- DMCU interrupt fields select which hardware events are delivered to the microcontroller, which are routed as XIRQ sources, and which status bits report or clear interrupt occurrence.
- Master/slave communication fields represent byte-addressable command and data mailboxes plus interrupt/in-progress bits between host-side display code and the DMCU firmware.
- ABM/backlight fields control automatic brightness management inputs, sample cadence, register lock/update timing, histogram collection, and luma statistics readback.
- Azalia fields configure display-audio clocking, DMA/cache behavior, CRC diagnostics, codec-reported capabilities, memory power modes, and port connectivity overrides.
- DAC fields control analog output enablement, CRC capture, sync tristate routing, autodetect, forced data, powerdown, comparator sensing, and FIFO status.

## State And Data Effects

- The macros themselves create no state and allocate no data. They are compile-time constants.
- When used by callers, the constants address hardware state in DCE 12.0 display blocks. Some masks are for read-only status fields, some are for control fields, and some use the same bit position for an `*_OCCURRED` status and an `*_CLEAR` write-ack field.
- Interrupt-related state is sensitive to write semantics: status blocks such as `DMCU_INTERRUPT_STATUS_1`, `DMCU_DPRX_INTERRUPT_STATUS1`, and perfmon status blocks pair occurred and clear names on the same bit positions.
- Lock and pending fields such as `BL1_PWM_GRP2_REG_LOCK`, `BL1_PWM_BL_UPDATE_SAMPLE_RATE__ABM1_HGLS_REG_LOCK`, and `DC_ABM1_HGLS_REG_READ_PROGRESS` imply synchronization with display frame timing or hardware update windows.
- Several fields expose full-register values (`0xFFFFFFFFL`) or packed byte/word lanes, so consumers must preserve unrelated bits when updating only one field.

## Dependencies

- This header depends on the matching DCE 12.0 register address definitions, normally the sibling address header for the same ASIC block. The macros here only define field positions and masks, not MMIO offsets.
- Consumers depend on AMDGPU display register access helpers that combine a register address with these `__SHIFT` and `_MASK` constants, such as read-modify-write helpers and field extraction/set helpers in the driver.
- The field names encode hardware contracts for DMCU firmware, DisplayPort receiver interrupt routing, ABM/backlight logic, Azalia HD-audio over display links, and DAC analog-output blocks. The semantic definitions for those hardware blocks are outside this header.
- The header is generated-style hardware description data. Correctness depends on consistency with the ASIC register specification and with nearby chunks that define adjacent register fields.

## Risks And Invariants

- Chunk boundaries split registers. Line 4964 is in the middle of `DMCU_INTERRUPT_TO_UC_EN_MASK`; earlier fields in that same register are above the range. Line 7318 is in the middle of `DAC_FIFO_STATUS`; the remaining FIFO shifts and all FIFO masks are below the range.
- Shift/mask pairs must remain aligned. A wrong shift, wrong mask width, or mismatched field name can silently program the wrong hardware bit.
- Interrupt clear macros are especially risky because many `*_OCCURRED` and `*_CLEAR` fields intentionally share shifts and masks. Treating duplicate bit positions as accidental duplication would break acknowledge behavior.
- Some names include `_MASK_MASK` because the register field itself is named `*_MASK`. Tools that collapse suffixes or infer naming mechanically may confuse field names with macro-kind suffixes.
- The perfmon, DPRX, and histogram blocks are large repeated families. Off-by-one copy errors across numbered instances or channels would be hard to detect at compile time.
- Full-width masks use `0xFFFFFFFFL`; code must avoid signedness and width assumptions when these macros are used in expressions on non-32-bit types.
- These macros do not enforce access ordering, polling timeouts, lock acquisition, or power-domain preconditions. Those requirements live in consuming driver code and firmware protocols.

## Unresolved Cross-Chunk References

- The start of `DMCU_INTERRUPT_TO_UC_EN_MASK` is before this chunk, including the first shifts for the same register block.
- The end of `DAC_FIFO_STATUS` is after this chunk, including `DAC_FIFO_FORCE_RECAL_AVERAGE`, `DAC_FIFO_FORCE_RECOMP_MINMAX`, and all visible FIFO masks.
- The actual MMIO register offsets for all registers named here are outside this chunk, likely in the matching DCE 12.0 address header.
- The driver routines that include this header and use these fields for DMCU interrupts, ABM/backlight, Azalia audio, and DAC programming are outside this source range.
- Hardware documentation or generator inputs explaining valid values, side effects, reset values, and read/write permissions are not present in this chunk.
