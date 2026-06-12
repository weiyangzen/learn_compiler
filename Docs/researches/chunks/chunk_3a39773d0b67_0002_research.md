# Chunk Research: chunk_3a39773d0b67_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 2497-4770

## Scope

This chunk is a generated-style AMD DCN 2.0 register shift/mask header segment. It contains no functions or executable control flow; its API is the set of C preprocessor constants used by AMDGPU display, DMCU/DMUB, and interrupt code to read, write, enable, route, and clear hardware register fields.

The line range starts inside the `DMCU_UC_INTERNAL_INT_STATUS` field family and ends inside `DISP_INTERRUPT_STATUS_CONTINUE22`. Within the range there are 2,274 lines, 75 register comment blocks, roughly 1,104 `__SHIFT` defines, and roughly 1,261 `_MASK` defines.

## APIs And Register Surfaces

The exported interface is a large set of macros named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers combine these with the matching offset header `dcn_2_0_0_offset.h` and local register helpers such as `REG_GET`, `REG_UPDATE`, `FD_MASK`, `FD_SHIFT`, or interrupt table builders.

Major DMCU-facing register groups in this chunk:

- `DMCU_UC_INTERNAL_INT_STATUS`: interrupt status bits for the DMCU microcontroller core, including IRQ/XIRQ pins, software interrupt, illegal opcode trap, timers, real-time interrupt, input capture, pulse accumulator edge, and pulse accumulator overflow. The chunk begins after the first several shifts, so the full group begins in the previous chunk.
- `DMCU_SS_INTERRUPT_CNTL_STATUS`: static-screen interrupt status, occurred, and clear fields for static-screen instances 1 through 6. Each occurred and clear alias shares the same bit position and mask.
- `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, and `DMCU_INTERRUPT_STATUS_2`: host-visible DMCU interrupt occurred/clear fields for ABM, MCP/SCP, external software, UC internal/read-timeout, DCPG/IHC power-up and power-down domains, vblank, OTG range timing update, generic DMCU interrupt, DCIO DPCS TX interrupts, and higher DCPG domains.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK`: host interrupt enable mask bits for ABM0/ABM1 and selected DMCU-originated interrupts.
- `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, `_2`, and `_CONTINUE`: enable masks selecting which display, DCPG, static-screen, vblank, ABM, DPCS, and counter events are delivered to the DMCU microcontroller.
- `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `_CONTINUE`, and `_CONT2`: routing selectors that choose the DMCU interrupt line class, IRQ versus XIRQ, for the same broad event families.
- `DMCU_INT_CNT` and `DMCU_INT_CNT_CONTINUE`: byte-sized interrupt counters for ABM1 and ABM0 histogram/luma/backlight events.
- `DC_DMCU_SCRATCH`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, and `DMCU_UC_CLK_GATING_CNTL`: scratch, firmware-checksum sample-byte position, and DMCU clock gating fields.
- `MASTER_COMM_*` and `SLAVE_COMM_*`: command/data/control register field masks for host-to-DMCU and DMCU-to-host mailbox-style communication registers.

Performance-monitor and DP receiver interrupt groups:

- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`: occurred/clear bits for DMU, DIO, DCCG, HUBP0-7, HUBBUB, DPP0-7, writeback, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC performance counter interrupts.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`: DMCU enable bits for those performance-monitor interrupt families.
- `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`: IRQ/XIRQ routing selectors for performance-monitor events.
- `DMCU_DPRX_INTERRUPT_STATUS1`: occurred/clear bits for DP receiver stream, VBID, vertical, SDP, DPHY error-threshold, lock/loss, AUX, I2C, CPU, and timeout events.
- `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1` and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`: DMCU enable and IRQ/XIRQ routing fields for the DP receiver interrupt status set.

Display interrupt controller groups:

- `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_VSTARTUP`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL`: display GPU timer start/read controls for OTG/vupdate/vstartup timing.
- `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE` through `DISP_INTERRUPT_STATUS_CONTINUE22`: chained display interrupt status fields. These cover DOUT/DIG DP training and stream-disable events, DIO stream encoder VID_STREAM_DISABLE events, DCFE/DCPG power events, OTG IHC vertical/startup/ready/static-screen/vupdate/vsync-gap events, DWB, DCHUBBUB, DCN PMM, DMCU events, GPIO/HOTPLUG/AUX/I2C events, DDC hardware-done/read-request events, AZ audio endpoint events, DCHUBP VM/error events, DPP underflow, DIO PHY lane disable events, ABM0 events, and vupdate-no-lock interrupts.

## Control Flow

There is no runtime branch or call control flow in this chunk. The meaningful flow is register-map structure:

- Each register block is introduced by a `//REGISTER_NAME` comment, followed by all field shifts and then the corresponding masks.
- Status registers use paired `*_OCCURRED` and `*_CLEAR` symbols on identical bit positions, documenting write-one-to-clear style hardware semantics while keeping read and clear names available to callers.
- Enable and routing blocks mirror status blocks. A typical event can have a status/clear macro, a DMCU-enable macro, and an IRQ/XIRQ selector macro, so callers must choose the correct register family for observation, delivery, and routing.
- The display interrupt status registers form a continuation chain. Many `DISP_INTERRUPT_STATUS_CONTINUE*` registers include a field named for the next continuation register at bit 31, for example `DISP_INTERRUPT_STATUS_CONTINUE21__DISP_INTERRUPT_STATUS_CONTINUE22`.

## State And Side Effects

The macros do not own state and have no direct side effects. They describe hardware state:

- Status bits reflect latched hardware interrupt state.
- Clear aliases describe bits that are written back to acknowledge/clear latched events.
- Enable masks determine which events are routed to host or DMCU interrupt paths.
- XIRQ/IRQ selector masks determine how enabled events enter the DMCU microcontroller.
- Communication register fields describe shared command/data mailboxes between host and DMCU firmware.
- GPU timer fields describe display-timing-related hardware counters and start positions.

Because the same physical bit is often exposed under both `*_OCCURRED` and `*_CLEAR`, callers must respect register access semantics from the hardware block. Treating these as ordinary read-modify-write software variables can accidentally acknowledge interrupts.

## Dependencies

Direct dependencies visible from this chunk:

- The matching address definitions in `dcn_2_0_0_offset.h`; these macros only define field layout, not register addresses.
- AMD display register helper macros that derive field masks and shifts from these names, such as `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, `REG_UPDATE`, and interrupt table construction macros.
- Interrupt source ID mappings under `include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, which connect hardware source IDs to field names such as `DISP_INTERRUPT_STATUS_CONTINUE22__OTG*_IHC_V_UPDATE_NO_LOCK_INTERRUPT`, ABM0 events, and DCPG domain interrupts.
- DCN 2.0 users that include this header, including `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dmub/src/dmub_dcn20.c`, and `amdgpu/gmc_v10_0.c`.
- Hardware/IP naming conventions for DMCU, DCPG, OTG, DIO, DPP, HUBP, HUBBUB, DWB, DSC, AZ audio, AUX, DDC, and DCIO blocks.

## Risks And Edge Cases

- The chunk starts mid-register and ends mid-register. Automated consumers or reviewers must merge with adjacent chunks to see the full `DMCU_UC_INTERNAL_INT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE22` definitions.
- Occurred and clear fields share masks throughout the DMCU, perfmon, DPRX, and status groups. Code that writes an `*_OCCURRED_MASK` instead of the intended `*_CLEAR_MASK` may still clear hardware because the bit is identical, obscuring mistakes.
- Some field names include `_MASK_MASK` because the hardware field itself is named `*_MASK`, for example `DMCU_INTERRUPT_TO_HOST_EN_MASK__ABM0_HG_READY_INT_MASK_MASK`. This is expected for the generated naming scheme but can confuse manual searches and macro construction.
- Register continuation fields at bit 31 are not ordinary event sources. Handling them as interrupts rather than chain indicators would misinterpret the display interrupt status chain.
- Several blocks encode up to six or eight instances by fixed bit positions. Driver code must keep instance numbering aligned with the hardware generation; using DCN 2.0 masks against a different DCN generation can silently target the wrong bit.
- The typo-like field `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT` appears in `DISP_INTERRUPT_STATUS_CONTINUE21`. Consumers must use the generated spelling exactly.
- The header provides no type safety. All masks are integer constants with an `L` suffix, so incorrect register/mask pairings are compile-time valid unless higher-level helper macros catch them.

## Unresolved Cross-Chunk References

- The beginning of `DMCU_UC_INTERNAL_INT_STATUS`, including the first field shifts before line 2497, is in the previous chunk.
- The remainder of `DISP_INTERRUPT_STATUS_CONTINUE22`, including later masks and the transition to `DC_GPU_TIMER_START_POSITION_VREADY`, is in the next chunk.
- File-level include guards, generated-header provenance, and earlier DCN register families are outside this range.
- The matching offset values for all `DMCU_*`, `DC_GPU_TIMER_*`, and `DISP_INTERRUPT_STATUS*` registers are defined in offset headers outside this chunk.
- The executable interrupt handling, ACK paths, and register helper implementations that consume these masks are outside this header segment.
