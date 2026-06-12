# Chunk Research: chunk_07d1486caadc_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 2468-4752

## Scope

This chunk is a generated-style AMD DCN 3.1.2 register field header slice. It contains only C preprocessor constants: register-field bit shifts named `...__SHIFT` and corresponding bit masks named `..._MASK`. There are no functions, structs, enums, storage definitions, or executable statements in the visible range.

The range starts in the tail of `DMCU_PERFMON_INTERRUPT_STATUS3`, immediately after earlier DPP performance monitor status fields from the prior chunk. It then covers DMCU performance interrupt status/routing, DPRX interrupt status/routing, DMCU continuation interrupt registers, RBBMIF timeout/control fields, DC perfmon2 control/state/value fields, GPU timer read/start-position fields, a long display interrupt status continuation chain, and the beginning of interrupt destination routing fields. The range ends inside the first three `DCPG_INTERRUPT_DEST` shift macros; the rest of that register and following destination registers continue in the next chunk.

## APIs and Macro Surface

The public API surface of this chunk is the set of `#define` names consumed by AMDGPU display code through register accessor macros such as field update/read helpers. The chunk contributes 2,194 `#define` lines over 80 visible register blocks. Each field is represented as a compile-time constant pair or partial pair: a bit position and a bit mask for composing MMIO register values.

Major macro families in this line range include:

- `DMCU_PERFMON_INTERRUPT_STATUS3` tail plus `DMCU_PERFMON_INTERRUPT_STATUS4` and `DMCU_PERFMON_INTERRUPT_STATUS5`: interrupt occurred/clear bits for DPP6-DPP7, WB0-WB2, DCCG perfmon2, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC0-DSC5 performance monitor counters.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`: enable bits deciding which perfmon counter interrupts are forwarded to the DMCU/uC path for DMU, DIO, DCCG, HPO, HUBP0-HUBP7, HUBBUB, DPP0-DPP7, WB0-WB2, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC0-DSC5.
- `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`: routing selector bits for the same perfmon interrupt groups, selecting XIRQ versus IRQ style delivery.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`: status/clear, uC-enable, and XIRQ/IRQ selection fields for DPRX stream, PHY, AUX, I2C, CPU, and message timeout interrupts.
- `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_UC_EN_MASK_CONTINUE`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONTINUE`, `DMCU_INTERRUPT_STATUS_2`, `DMCU_INTERRUPT_TO_UC_EN_MASK_2`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONT2`: continuation registers for DCPG domain power-up/down interrupts, DCCG vsync count interrupts, ABM interrupts, and DCIO DPCS TX error interrupts.
- `DMCU_INT_CNT_CONTINUE`, `DMCU_INT_CNT_CONT2`, and `DMCU_INT_CNT_CONT3`: ABM ready/backlight update interrupt counters.
- `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG`: RBBM interface secure mode, timeout delay/hold, timeout decode/status, timeout acknowledgement, per-client timeout-disable bits for clients 0-38, and invalid-access diagnostics.
- `DC_PERFMON2_PERFCOUNTER_*` and `DC_PERFMON2_PERFMON_*`: second DC performance monitor control fields, counted value type, hardware stop selection, state selection for counters 0-7, run/clock/interrupt controls, counter interrupt status/ack bits, and low/high value readout fields.
- `DC_GPU_TIMER_START_POSITION_*`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL`: GPU timer read selection and per-pipe start-position events for v-update, vstartup, vready, flip, flip-away, and v-update-no-lock signals.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE25`: a chained display interrupt status map covering OTG/OPTC events, DIG link events, HPD/AUX/I2C, RBBMIF, DMCU, ABM, MCIF/DWB/CWB, perfmon counters, DCPG power domains, HUBP/HUBBUB events, OPP/OPTC/MMHUBBUB, audio endpoint state changes, CPU SS/v-update/GSL/vstartup/vready events, DOUT hardware I2C, DMCUB mailbox/timer/general-data events, DSC input/core/perfmon events, HPO perfmon, MMHUBBUB warmup, and ABM2-ABM5 ready/update events.
- `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, and `DMU_INTERRUPT_DEST2`: interrupt destination bits for DCCG vsync/perfmon events, DMCUB timer/GPINT/inbox/outbox/undefined-address events, DMU perfmon, ABM0-ABM5 events, RBBMIF timeout, and DMCU internal/SCP events.
- `DCPG_INTERRUPT_DEST`: only the first three shift macros are inside this chunk; the block continues after line 4752.

## Control Flow

There is no runtime control flow in the chunk. The effective flow is declarative and follows hardware register layout order. Downstream code uses these constants with register address macros from neighboring `*_offset.h`/`*_sh_mask.h` headers and local AMDGPU register access helpers to build read-modify-write sequences, decode interrupt status registers, clear latched status bits, enable or disable interrupt forwarding, and route interrupts to selected destinations.

The status blocks have a repeated semantic pattern: an `*_OCCURRED` bit and an `*_CLEAR` bit share the same shift and mask. Driver code typically reads the occurred bit and writes the clear bit back to acknowledge the hardware condition. The uC enable and XIRQ/IRQ selector blocks mirror status field ordering so that policy code can use consistent field names when deciding which interrupt classes the DMCU/DMCUB firmware path should receive.

The display interrupt status chain encodes continuation bits such as `DISP_INTERRUPT_STATUS_CONTINUE`, `DISP_INTERRUPT_STATUS_CONTINUE2`, and so on. Those bits are a hardware-level linked bitmap: software must inspect the base status register and follow continuation registers when the continuation bit is set. This chunk defines the middle and late continuation registers up to `DISP_INTERRUPT_STATUS_CONTINUE25`.

## State and Data Semantics

The state represented here is hardware-visible MMIO register state for the DCN 3.1.2 display engine. The macros do not store state themselves, but they name the exact bit positions used by driver state machines when interacting with display interrupts, firmware-facing interrupt routing, timeout reporting, and performance monitoring.

Important state groups include:

- DMCU/DMCUB interrupt state: timer, GPINT, inbox/outbox, general data, undefined address fault, internal DMCU, SCP, and ABM ready/backlight events.
- Display pipe and link interrupt state: OTG/OPTC underflow, snapshot, force-vsync, trigger, vertical interrupt, DRR timing/vtotal, HPD/RX, AUX software/hardware done, DIG fast training and stream disable, DOUT I2C, and DCIO DPCS error signals.
- Power and hub state: DCPG power-up/down events for multiple domains, HUBP vblank/vline/flip/timeout/perfmon events, HUBBUB perfmon/vm fault/timeout/compbuf events, and MMHUBBUB perfmon/warmup events.
- Performance monitor state: DCCG, DMU, DIO, HPO, HUBP, HUBBUB, DPP, WB, MPC, OPP, OPTC, HDA, DSC, and DC perfmon2 counter status, control, interrupt, and count-value selection.
- RBBMIF state: timeout client decode, timeout acknowledgement, read/write status, per-client timeout disable bits, FIFO state, invalid access flag/type/address, and secure block controls.

The bit values are hardware ABI. For example, `DISP_INTERRUPT_STATUS_CONTINUE24` assigns DSC perfmon bits to low positions, DMCUB mailbox/timer/general-data faults to the middle positions, HPO perfmon to bits 28-29, MMHUBBUB warmup to bit 30, and the next continuation flag to bit 31. Any mismatch between these constants and the ASIC register specification changes which interrupt a driver believes it is handling.

## Dependencies

This header depends on the generated AMD register naming convention used across `drivers/gpu/drm/amd/include/asic_reg`. The source path places it in the DCN 3.1.2 register definition set, so it is paired with DCN 3.1.2 register offset headers and with display driver code that selects the matching ASIC register table.

The constants are intended for inclusion by AMDGPU display manager and DC resource code rather than direct standalone compilation. Typical consumers depend on:

- C preprocessor inclusion order that makes the matching register address macros and these shift/mask macros visible together.
- AMD display register helper macros that expect names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Hardware blocks named by the macros: DMCU/DMCUB, DPRX, DCCG, DMU, DCPG, RBBMIF, DC_PERFMON2, HUBP/HUBBUB/MMHUBBUB, DPP, OPP, OPTC, DSC, WB, DIG/AUX/HPD/I2C, HPO, MPC, and audio/AZ endpoints.
- Firmware or interrupt-controller behavior that interprets uC enable bits, XIRQ/IRQ selectors, and destination bits consistently with these hardware field definitions.

A repository search shows many same-named macro families in other ASIC headers such as DCE variants, which means the display code often shares field concepts while selecting ASIC-specific shift/mask values through the included header. This chunk therefore participates in a cross-generation hardware abstraction contract.

## Risks and Edge Cases

- The range starts mid-register. Lines 2468-2470 are only the final `DMCU_PERFMON_INTERRUPT_STATUS3` masks for DPP6-DPP7; the corresponding shifts and earlier fields are in the preceding chunk.
- The range ends mid-register. Lines 4749-4752 begin `DCPG_INTERRUPT_DEST`, but most of its shift/mask definitions continue after this chunk. A merged report must not treat this chunk as the complete destination map.
- Occurred and clear bits intentionally share bit positions in status registers. Automated deduplication that treats identical mask values as redundant would break interrupt acknowledgement definitions.
- The `DISP_INTERRUPT_STATUS*` continuation chain relies on bit 31 continuation flags in many registers. Missing a continuation bit can cause interrupt walkers to stop early and drop later status classes.
- Similar field names recur across status, enable, selector, and destination registers. Confusing `*_STATUS*`, `*_TO_UC_EN_MASK*`, `*_XIRQ_IRQ_SEL*`, and `*_DEST*` macros would route or clear the wrong hardware condition.
- The generated header has no type safety. Consumers that pass a mask from one register block to another may compile successfully while manipulating unrelated hardware bits.
- Several bit ranges encode sparse fields, such as destination/perfmon fields starting at bit 12 or DMCUB/HPO/MMHUBBUB events occupying high bits. Assumptions that fields are dense from bit 0 would be incorrect.
- RBBMIF timeout disable spans two registers (`RBBMIF_TIMEOUT_DIS` and `_DIS_2`) for clients 0-38. Code that only handles the first 32-bit register misses clients 32-38.
- This header is likely generated from ASIC register database content. Manual edits risk drifting from the authoritative hardware specification and from sibling offset/header files.

## Unresolved Cross-Chunk References

- The preceding chunk is required to complete `DMCU_PERFMON_INTERRUPT_STATUS3` and likely earlier perfmon status families.
- The following chunk is required to complete `DCPG_INTERRUPT_DEST`, including the remaining domain 3-7 power-up shifts, domain 0-7 power-down shifts, and all masks visible just after this range.
- Register address macros are not in this slice. The merged per-file report should connect these shift/mask definitions to the corresponding DCN 3.1.2 register offset header.
- Implementations that consume these macros are outside this chunk. Driver interrupt handling, RBBMIF timeout logic, perfmon programming, GPU timer reads, and firmware interrupt routing need source-code chunks from AMDGPU display modules to explain runtime behavior.
- Sibling ASIC headers are needed to determine which field layouts are unique to DCN 3.1.2 and which are inherited or renamed from DCE/DCN generations.
