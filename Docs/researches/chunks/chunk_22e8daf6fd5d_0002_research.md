# Chunk Research: chunk_22e8daf6fd5d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 2535-4919

## Scope

This chunk is part of a generated AMD DCN 1.0 register shift/mask header. It exports preprocessor constants only: each visible register field has a `__SHIFT` macro giving the bit offset and a matching `__MASK` macro giving the encoded bit mask. There are no functions, structs, inline helpers, runtime branches, or local storage in this range.

The visible register families cover DCCG test/clock/perfmon fields, DMU/RBBMIF timeout and power-gating fields, DMCU control/RAM/interrupt/communication/perfmon/DPRX fields, and the beginning of the DMU IHC GPU timer start-position fields.

## APIs and Exported Macros

- `DCCG_TEST_CLK_SEL` defines generic test clock A/B select and invert fields.
- `DENTIST_DISPCLK_CNTL` defines DISPCLK and DPREFCLK divider/change handshake fields, including write divider, read divider, change mode, change toggle, done toggle, and change-done bits.
- `DC_PERFMON0_*`, `DC_PERFMON1_*`, and `DC_PERFMON2_*` repeat a common perfmon register API: counter event selection, counted value selection/type, increment mode, run/stop control, counter state per counter 0-7, perfmon state/report count, count-off interrupt fields, high/low counter value access, and read selectors.
- `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41` expose full-width reserved masks for PLL macro control slots.
- `RBBMIF_*` exposes timeout delay/status/interrupt/disable/status-flag fields for the DMU register bus interface. `RBBMIF_TIMEOUT_DIS` gives one disable bit per client 0-29.
- `DOMAIN0_PG_CONFIG`/`STATUS` through `DOMAIN15_PG_CONFIG`/`STATUS` expose per-domain power force-on, gate, desired power state, and power-gating FSM status fields.
- `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_CONTROL_1`, and `DCPG_INTERRUPT_CONTROL_2` expose power-up/down interrupt status, masks, and clears for domains 0-15.
- `DC_IP_REQUEST_CNTL` exposes `IP_REQUEST_EN`; `DC_PGCNTL_STATUS_REG` is named by comment only in this chunk and has no visible field definitions here.
- `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMU_MEM_PWR_CNTL`, `DMCU_SMU_INTERRUPT_CNTL`, and `SMU_INTERRUPT_CONTROL` expose DMU pipe disable, clock gate/test select, DMCU ERAM/IRAM memory power, DMCU-to-SMU static-screen interrupt, and DC-to-SMU interrupt fields.
- `DMCU_CTRL`, `DMCU_STATUS`, firmware address/checksum registers, RAM access registers, `DMCU_EVENT_TRIGGER`, and `DMCU_UC_INTERNAL_INT_STATUS` define the DMCU microcontroller reset/enable/interrupt/RAM/firmware-control bitfields.
- `DMCU_SS_INTERRUPT_CNTL_STATUS`, `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK_1`, `DMCU_INTERRUPT_TO_UC_EN_MASK_CONTINUE`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_1`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONTINUE` define DMCU interrupt status/clear, host mask, UC enable, and IRQ-vs-XIRQ routing masks.
- `MASTER_COMM_*` and `SLAVE_COMM_*` registers define byte-addressed command/data mailbox fields plus interrupt/in-progress control bits for host/DMCU communication.
- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`, and `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5` expose DMCU routing for perfmon counter interrupts from DMU, DIO, DCCG, HUBP0-7, HUBBUB, DPP0-7, WB0-1, DCCG perfmon2, MMHUBBUB, MPC, OPP, OPTC, and HDA.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` define status/clear, UC enable, and IRQ-vs-XIRQ routing for DPRX stream, DPHY error, AUX, I2C, CPU, and message timeout interrupts on visible stream/port fields.
- `DMCU_INT_CNT` and `DMCU_INT_CNT_CONTINUE` expose 8-bit interrupt counters for ABM1 and ABM0 ready/update events.
- `DC_GPU_TIMER_START_POSITION_V_UPDATE` is complete in this chunk for D1-D6 update start-position fields; `DC_GPU_TIMER_START_POSITION_VSTARTUP` begins at the chunk end and continues beyond line 4919.

## Control Flow

There is no executable control flow. The effective usage pattern is compile-time substitution into register access helpers elsewhere in the AMDGPU/DC driver. Consumers are expected to combine a field's `__MASK` and `__SHIFT` with register read/modify/write macros or field extraction macros from other headers.

The only visible organization is declarative:

1. Address-block comments group registers by hardware block.
2. Register comments identify a hardware register.
3. Each field is represented by one `__SHIFT` definition and one `__MASK` definition.
4. Repeated hardware instances are expanded as numbered macro families, such as `DC_PERFMON0/1/2`, `DOMAIN0..15`, `DPP0..7`, and `HUBP0..7`.

## State and Side Effects

This chunk does not create software state. It describes hardware state encoded in MMIO registers:

- Clock/divider state for DCCG/DENTIST display clocks.
- Perfmon counter configuration, active state, interrupt state, and counter values.
- RBBMIF timeout state, timeout sources, interrupt ack/mask bits, and invalid access metadata.
- Power-gating request/status state for 16 display power domains.
- DMCU reset/enable/wait/stop state, firmware address/checksum registers, ERAM/IRAM host access, microcontroller internal interrupt status, and mailbox bytes.
- DMCU interrupt latches, clear bits, enable masks, and interrupt route selectors.
- DPRX interrupt latches for stream events, DPHY link errors, AUX/I2C/CPU interrupts, and timeout events.

Several status and clear names intentionally share the same bit positions and masks, for example many `*_INT_OCCURRED` and `*_INT_CLEAR` pairs. That reflects common write-one-to-clear register semantics, but the exact access semantics are defined by hardware and consuming driver code outside this chunk.

## Dependencies

The macros depend on the C preprocessor and on downstream code including this generated header. They also depend on companion DCN register-address and register-list headers that provide register offsets and on generic AMDGPU register helpers that know how to apply `SHIFT`/`MASK` pairs.

Semantic dependencies visible by naming include:

- DCCG and DENTIST display-clock programming code.
- DC perfmon setup/readout code for DCCG and DMU perfmon blocks.
- DMU/DMCU management code for microcontroller control, firmware loading, RAM access, mailboxes, and interrupts.
- Display power-gating logic for domains 0-15.
- DPRX interrupt handling and DMCU interrupt routing code.
- IHC/GPU timer programming code, which begins at the end of the chunk.

The chunk does not include include guards or higher-level macro constructors; those are cross-chunk dependencies from earlier or later parts of the file.

## Risks and Edge Cases

- Because this is generated register metadata, a single incorrect mask or shift silently corrupts hardware programming. The highest-risk areas are repeated families where off-by-one numbering is easy: `DOMAIN0..15`, DCPG interrupt control split across `_1` and `_2`, perfmon status/masks split across numbered registers, and DMCU continue registers.
- Several fields use identical masks for status and clear aliases. Generic code must not assume aliases with different names are independent bits.
- Some macro names end in duplicated suffixes such as `PERFCOUNTER_OFF_MASK_MASK` and interrupt-mask fields like `*_MASK_MASK`. These are generated from field names that already include `MASK`; consumers must use the exact generated names.
- Full-register masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned/register-helper handling to avoid signedness surprises on compilers where `long` is 32-bit.
- Reserved PLL macro registers expose full-width writable-looking masks. Driver code must still respect hardware documentation and should not treat these as safe arbitrary write targets.
- The visible `DC_PGCNTL_STATUS_REG` comment has no following macros in this chunk, which may be intentional if the register has no fields or may be defined in an adjacent chunk.
- `DC_GPU_TIMER_START_POSITION_VSTARTUP` is truncated by the line-range boundary, so any analysis of that register requires the next chunk.

## Unresolved Cross-Chunk References

- The beginning of the file likely contains header guards, base register definitions, and earlier DCCG/DIO/DCN field families needed to understand the full generated contract.
- `DCCG_TEST_CLK_SEL` starts immediately at line 2535 without an address-block header in this chunk, so its address-block context likely appears in the previous chunk.
- `DC_PGCNTL_STATUS_REG` is only a comment here; field definitions, if any, are absent from this line range.
- `DC_GPU_TIMER_START_POSITION_VSTARTUP` starts at lines 4913-4919 and continues in the next chunk; its masks and possibly additional display instances are unresolved here.
- Address offsets for all named registers are not present in this `_sh_mask` chunk and must be paired with the matching DCN 1.0 offset/header definitions elsewhere.
