# Chunk Research: chunk_6f939a4969fb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 2454-4726

## Scope

This chunk is a middle slice of the generated DCN 3.0.0 shift/mask header for AMD display hardware. It contains C preprocessor constants only: register-field `_SHIFT` values and paired `_MASK` values used by register access macros to pack, extract, enable, clear, or route hardware interrupt bits.

The requested range starts inside the `DMCU_INTERRUPT_STATUS` register block and ends inside `DISP_INTERRUPT_STATUS_CONTINUE21`. It covers 2,195 `#define` lines. The chunk is split across two visible address-block contexts: DMCU-related interrupt/control fields first, then `dce_dc_dmu_ihc_dispdec` display interrupt status and GPU timer fields from line 3907 onward.

## APIs And Data Defined

- The chunk defines no functions, structs, enums, or callable APIs. Its public surface is a large set of preprocessor symbols named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The opening `DMCU_INTERRUPT_STATUS` tail defines DMCU interrupt occurred/clear bits for DCPG IHC domain 4-5 power-up, domain 0-5 power-down, vblank 1-6, ABM1 ready/update, MCP/SCP, external software, UC internal, and UC register-read-timeout events.
- `DMCU_INTERRUPT_STATUS_1` adds OTG0-5 range timing update, generic DMCU, and ABM2-ABM5 high-gain/light-sensor/backlight-update status and clear bits.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK` exposes host-facing ABM0-ABM5, SCP, UC internal, and UC timeout enable masks.
- `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, and `_2` expose microcontroller interrupt enables for ABM, MCP, static-screen, external software, DCPG domain power up/down, vblank, OTG range timing, DMCU generic, and DCIO DPCS TXA-TXG events.
- `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `_CONTINUE`, and `_CONT2` define per-event XIRQ/IRQ selection bits matching the corresponding DMCU interrupt enable/status families.
- `DC_DMCU_SCRATCH`, `DMCU_INT_CNT`, `DMCU_INT_CNT_CONTINUE`, and `DMCU_INT_CNT_CONT2` through `CONT5` define scratch storage and 8-bit ABM event counters for ABM0-ABM5.
- `DMCU_FW_CHECKSUM_SMPL_BYTE_POS` and `DMCU_UC_CLK_GATING_CNTL` define firmware checksum byte positions and DMCU microcontroller clock-gating/read-delay fields.
- `MASTER_COMM_*` and `SLAVE_COMM_*` define byte lanes for master/slave communication data and command registers plus interrupt and in-progress control bits.
- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5` define performance monitor interrupt occurred/clear bits for DMU, DIO, DCCG, HUBP0-7, HUBBUB, DPP0-7, WB0-2, MPC, OPP, OPTC, MMHUBBUB, and AZ counters.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5` and matching `XIRQ_IRQ_SEL1` through `SEL5` define DMCU routing and IRQ/XIRQ selection for those perfmon interrupts.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` define DisplayPort receiver stream, DPHY error, AUX, I2C, CPU, and message-timeout interrupt fields for DPRX port 0/source-device groups.
- `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_UC_EN_MASK_CONTINUE`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONTINUE` extend DMCU handling to DCPG domains 6-15, DCCG DMCU vsync counters for OTG0-5, and ABM0 ready/update events.
- `DMCU_INTERRUPT_STATUS_2` and `DMCU_INTERRUPT_TO_UC_EN_MASK_2` cover DCPG domains 16-21 and DCIO DPCS TXA-TXG interrupts.
- `DC_GPU_TIMER_START_POSITION_V_UPDATE` and `DC_GPU_TIMER_START_POSITION_VSTARTUP` define compact per-display 3-bit timer-start positions for D1-D6 events; `DC_GPU_TIMER_READ` and `DC_GPU_TIMER_READ_CNTL` expose timer snapshot read data and selection/enable/control fields.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE21` define the DMU IHC display interrupt status chain. Covered event families include OPTC underflow, OTG snapshot/force/trig/vsync/vertical/vstartup/vready/DRR/vupdate/static-screen/GSL events, DIGA-DIGG fast training and stream-disable, HPD/RX, AUX done and GTC sync, I2C done/read request, RBBMIF timeout, DMCU interrupts, ABM, CWB/DWB, perfmon counters, MPCC stall, VGA CRT, HUBBUB VM fault/timeout, HUBP vblank/vline/timeout/flip/flip-away, OPP/OPTC/MMHUBBUB/AZ perfmon, DCPG power up/down, DCIO DPCS error, AZ audio endpoint events, and the continuation bit into `DISP_INTERRUPT_STATUS_CONTINUE22`.

## Control Flow

There is no executable control flow in this range. Runtime behavior is indirect:

- DCN 3.0/3.0.2 display and DMUB code includes this header together with `dcn_3_0_0_offset.h`.
- Register access helpers use the shift/mask pairs to produce read-modify-write masks and extract fields from MMIO register values.
- Status/clear pairs in DMCU and display interrupt registers share the same bit positions and masks. Consumers typically read an `*_OCCURRED` or status bit and write the corresponding `*_CLEAR` bit to acknowledge hardware state.
- Enable-mask and XIRQ/IRQ-select registers form a routing pipeline: status bits identify events, enable bits decide whether the DMCU/UC sees them, and selector bits choose the microcontroller interrupt line type.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` chain uses bit 31 as a continuation flag in most registers. Interrupt decode code must follow the chain into the next status register when the continuation bit is set.
- GPU timer fields pack per-pipe event selections into one register, so software must update only the intended 3-bit lane for a display instance.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its constants become compiled-in bit positions for DCN 3.0.0 MMIO operations. Any consumer write using these masks changes hardware interrupt routing, event acknowledgement, communication mailbox state, clock gating, or timer read behavior.
- DMCU state visible through this chunk includes interrupt pending/clear state, routing to host or UC, IRQ-vs-XIRQ selection, ABM interrupt counters, scratch register contents, firmware checksum byte sampling controls, and master/slave communication-register byte fields.
- Display IHC state visible through this chunk includes pending status bits for display pipeline, link, AUX/I2C, audio, perfmon, power-domain, hub, OTG, and error events.
- Timer state visible through this chunk includes selected start positions for v-update and v-startup events and GPU timer readback/control fields.

## Dependencies

- Register addresses are not defined in this file. Consumers need `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h` for the corresponding `mm`/`reg` offsets and base indices.
- DCN 3.0 and DCN 3.0.2 consumers include `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn302/irq_service_dcn302.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.c`.
- Interrupt source IDs and human-readable event mappings live outside this chunk, especially under `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, which references several visible `DISP_INTERRUPT_STATUS_CONTINUE20/21` fields.
- The shift/mask naming convention depends on generated-register access helpers elsewhere in the display driver. These helpers assume exact macro names and paired `_SHIFT`/`_MASK` definitions.
- Hardware sequencing, locking, valid values, and interrupt-service policy are implemented in IRQ service, DMUB, DC resource, AUX/I2C, HPD, ABM, power-gating, and perfmon code outside this generated header.

## Risks And Invariants

- The file is generated hardware metadata. Manual edits are high risk because spelling, bit positions, and masks must match the DCN 3.0.0 register specification exactly.
- Every visible field should have a consistent `_SHIFT` and `_MASK` pair. A mismatch can compile cleanly but route, clear, or decode the wrong hardware event.
- Status/clear aliases intentionally share bit positions in many interrupt registers. Treating them as independent bits would be wrong; they are two software views of the same acknowledge location.
- Continuation bits in the display interrupt status chain are structurally important. Dropping or misplacing a `DISP_INTERRUPT_STATUS_CONTINUE*` bit can truncate interrupt scanning and hide later pending events.
- The chunk starts in the middle of `DMCU_INTERRUPT_STATUS`, so the complete first register cannot be audited from this range alone.
- The chunk ends inside `DISP_INTERRUPT_STATUS_CONTINUE21`; the `CONTINUE22` target and later status registers are outside the requested range.
- Some field names preserve apparent generated typos, for example `EVENT_OCCURED` and `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT`. Consumers must use the generated spelling.
- Instance numbering is not uniform across families: some fields are user-facing D1-D6/OTG1-OTG6, while others are zero-based OTG0-5, HUBP0-7, DPP0-7, ABM0-5, and DCPG domains 0-21. Translating between these incorrectly is a common integration risk.
- Similar names appear in DCE, other DCN versions, and later DCN 3.5 headers. Including or copying the wrong generation's macro can produce a valid build that targets the wrong bit layout.

## Unresolved Cross-Chunk References

- The beginning of `DMCU_INTERRUPT_STATUS` is before line 2454; ABM1, MCP, external software, SCP, UC, and early DCPG domain power-up shift definitions must be read from the previous chunk for a complete register summary.
- `DMCU_SS_INTERRUPT_CNTL_STATUS`, which feeds static-screen interrupt families referenced by this chunk's DMCU routing masks, is defined immediately before the requested range.
- `DISP_INTERRUPT_STATUS_CONTINUE22` and later display interrupt status registers continue after line 4726 and are needed to finish the DMU IHC interrupt chain.
- Register offsets/base indices for all visible registers are in `dcn_3_0_0_offset.h`; this chunk alone cannot identify MMIO addresses.
- Runtime mappings from these status bits to Linux IRQ source IDs, handler callbacks, and DC/DMUB events are defined in IRQ source and service files outside this header.
