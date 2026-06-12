# Chunk Research: chunk_92a6c20ba552_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 4801-7216

## Scope

This chunk is a generated-style slice of the DCN 3.1.6 register shift/mask header. It defines preprocessor constants for bit positions and bit masks in display-core registers. There are no functions, structs, enums, storage objects, runtime branches, or direct hardware accesses in this range.

The range contains 2,168 `#define` lines. The API surface is entirely macro based: each register field normally appears as a pair of constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants through AMD display register helper macros to pack, unpack, update, or test specific fields in MMIO registers whose offsets are defined in the matching `dcn_3_1_6_offset.h`.

The chunk starts in the middle of `DISP_INTERRUPT_STATUS_CONTINUE18`, covers the continuation interrupt-status and interrupt-destination register groups, then covers DMU/DCPG/DMCUB/DWB field definitions. It ends after the shift macro for `DWB_OGAM_RAMA_OFFSET_B`; that register's mask and the remaining DWB OGAM region fields continue after this chunk.

## APIs And Data Defined

The defined macros can be grouped into these visible register families:

- Interrupt status continuation registers `DISP_INTERRUPT_STATUS_CONTINUE18` through `DISP_INTERRUPT_STATUS_CONTINUE25`. These expose status bits for AZ audio/perfmon, DCIO DPCS TX/RX errors, DCPG power events, OTG vblank/update/startup/ready events, I2C/DDC and VGA read requests, DIG DP fast-training and stream-disable events, DWB events, DPIA/DMUB/DSC/HPO/MMHUBBUB events, and continuation-chain bits at bit 31.
- GPU timer start-position registers: `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`. These provide packed per-display-pipe fields for choosing timer start positions for D1-D8 or D1-D6 depending on the register.
- Interrupt destination registers: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST`.
- DMU miscellaneous block `dce_dc_dmu_dmu_misc_dispdec`: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMU_MEM_PWR_CNTL`, `DMCU_SMU_INTERRUPT_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_CNTL`, `ZSC_CNTL2`, `DMU_MISC_ALLOW_DS_FORCE`, and `ZSC_STATUS`.
- DCPG power-gating block `dce_dc_dmu_dc_pg_dispdec`: `DOMAIN0/1/2/3/16/17/18_PG_CONFIG`, matching `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, `DCPG_INTERRUPT_CONTROL_1`, `DCPG_INTERRUPT_CONTROL_3`, and `DC_IP_REQUEST_CNTL`.
- DMCUB block `dce_dc_dmu_dmcub_dispdec`: region offset/high/top address fields for regions 0, 1, 2, 4, 5, 6, and 7; cache-window region 3 base/top/offset fields for CW0-CW7; interrupt enable/ack/status/type fields; external interrupt status/context/ack; instruction/data/undefined fault addresses; security and memory controls; inbox/outbox base/size/read/write pointers; timers; scratch registers 0-15; `DMCUB_CNTL`, GPINT data registers, light-sleep wake interrupt enable, memory power control, timer current, processor ID, and `DMCUB_CNTL2`.
- DWB top block `dce_dc_wb0_dispdec_dwb_top_dispdec`: DWB clock/memory power controls, frame-capture mode/flow/window/source sizing, update control, CRC control/masks/values, output format/denorm/min/max, MMHUBBUB backpressure count controls, host read rate control, overflow status/counter, soft reset, and debug control.
- DWB color-processing block `dce_dc_wb0_dispdec_dwbcp_dispdec`: HDR multiplier, gamut remap mode and coefficient format, gamut remap matrix coefficients for A and B matrices, output gamma control and LUT access fields, and the beginning of OGAM RAMA start/end/offset configuration.

These definitions are not callable APIs, but they form a compile-time ABI between generated register metadata and driver code. A typical consumer combines `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with register access helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, or structure-initializer macros that capture mask/shift pairs.

## Control Flow

There is no runtime control flow in this chunk. There are no preprocessor conditionals inside the requested range either; the only ordering is the generated register-map order.

The visible logical flow is:

1. Finish the already-open interrupt status continuation register 18.
2. Define complete continuation status registers 19-25 and GPU timer start-position packing fields.
3. Define interrupt-destination bitfields for display subsystems.
4. Enter the DMU miscellaneous address block, then the DCPG power-gating block.
5. Enter the DMCUB address block and enumerate region, interrupt, mailbox, timer, scratch, control, and fault-address fields.
6. Enter the DWB top and DWB color-processing address blocks, ending mid-register in `DWB_OGAM_RAMA_OFFSET_B`.

Runtime sequencing is external. Consumer code decides when to read interrupt status, route interrupts, mask/ack DMCUB events, program DMU/DCPG power state, configure DMCUB memory/mailbox windows, or program DWB capture/color processing.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO registers, allocate memory, mutate driver state, take locks, sleep, or perform validation.

The constants indirectly describe hardware state when used by consumers:

- `DISP_INTERRUPT_STATUS_CONTINUE*` masks identify latched or live interrupt status bits and continuation-chain bits in display interrupt status registers.
- `*_INTERRUPT_DEST` masks select where interrupt events are routed, so incorrect fields can misroute IH/IHC delivery for display, DMUB, DCPG, DSC, AUX, HPD, audio, DWB, OTG, DCHUB, and performance-counter events.
- DMU and DCPG fields affect display pipe enablement, DMCUB enablement, clock gating/status, memory power modes, SMU interrupt messaging, Z-state control, force-DS behavior, power-gating requests/status, and power-event interrupt masking/clearing.
- DMCUB fields affect firmware-visible memory layout, cache-window regions, DMCUB interrupt lifecycle, fault reporting, security control, inbox/outbox mailboxes, timers, scratch communication, GPINT payloads, memory power, processor identity, and light-sleep wake behavior.
- DWB fields affect writeback enablement, capture window geometry, CRC calculation, output quantization/format, overflow detection/ack/masking, host read throttling, backpressure accounting, soft reset, debug muxing, HDR/gamut remap, and output gamma LUT programming.

The file does not encode access type. A `_MASK` macro can refer to a write-one-to-clear bit, status bit, writable configuration field, read-only current-state field, or interrupt mask bit; that behavior must be inferred from hardware documentation and consumer code.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` supplies the matching register address macros. This chunk supplies only bit layout.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this exact header and uses DCN 3.1.6 DMCUB register definitions for DMUB/DMCUB programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this exact header for DCN 3.1.6 resource/register initialization.
- Shared display component headers and sources define the register table and field table helper macros that consume these names, including DMCUB/DMUB support, DWB support, interrupt service code, DCPG/power code, and resource construction.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h` and `dcn30_dwb_cm.c` use DWB field names such as `DWB_HDR_MULT_COEF` and DWB gamut/OGAM fields via reusable DWB macros; DCN 3.1.6 provides this ASIC-specific mask set.
- Interrupt source ID headers, such as `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, document source IDs and symbolic status-field names that overlap with this interrupt status chain, but this chunk does not define source IDs.
- ASIC register generation is an external dependency. The local source shows generated constants, not the underlying silicon specification or generation rules.

## Risks And Invariants

- Boundary risk: line 4801 starts after the first `DISP_INTERRUPT_STATUS_CONTINUE18` shift macros. `AZ_PERFMON_COUNTER0_INTERRUPT`, `AZ_PERFMON_COUNTER1_INTERRUPT`, and `DCIO_DPCS_TXA_IHC_ERROR_INTERRUPT` shifts are before this chunk, while their masks are visible in this chunk.
- Boundary risk: line 7216 contains only `DWB_OGAM_RAMA_OFFSET_B__DWB_OGAM_RAMA_OFFSET_B__SHIFT`; its mask and the rest of the OGAM RAMA offset/region fields are after this range.
- Most fields rely on an exact shift/mask pair. A missing, mismatched, or cross-chunk pair can break helper macros that expect both definitions to exist under the same field name.
- Continuation bits at bit 31 in `DISP_INTERRUPT_STATUS_CONTINUE18` through `CONTINUE24` are part of a chained interrupt-status traversal. Treating a continuation bit as a normal event, or dropping it from traversal, can hide later status registers.
- Many interrupt status and destination registers use dense repeated naming across instances. Copy/paste or generation errors can be hard to spot because the only differences are instance number, block name, and bit position.
- DMCUB mailbox and region fields are firmware contract surfaces. Incorrect masks for offsets, top addresses, inbox/outbox pointers, or scratch/GPINT payloads can corrupt host-firmware communication even if the driver compiles cleanly.
- DMCUB interrupt enable/ack/status/type fields have similar names but different semantics. Confusing enable, ack, status, or type masks can lead to stuck interrupts, lost DMUB messages, or unhandled fault conditions.
- DCPG power-gating fields include force-on, gate request, desired state, FSM status, interrupt masks, and clear bits. Wrong use can leave display domains powered unexpectedly, gated while active, or with stale interrupt status.
- DWB programming fields include packed geometry, CRC, overflow, color-conversion, and LUT fields. Incorrect masks can cause bad writeback captures, wrong output color, stale CRC results, or unacknowledged overflow interrupts.
- Some mask names naturally duplicate suffixes, for example fields named `*_MASK` also produce macros ending in `_MASK_MASK`. This is expected generated-header naming, but it is easy for hand-written code or scripts to strip the wrong suffix.
- Macro namespace is global after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit risks redefinition or selecting the wrong hardware layout.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE18` is before this chunk, including at least the comment marker and the first shift definitions for AZ perfmon and DCIO TXA.
- `DISP_INTERRUPT_STATUS_CONTINUE17` before this chunk contains the bit-31 continuation into `CONTINUE18`.
- The field mask for `DWB_OGAM_RAMA_OFFSET_B` and subsequent `DWB_OGAM_RAMA_OFFSET_G/R` and OGAM RAMA region registers are after this chunk.
- The file-level include guard, license header, earlier DCN 3.1.6 register families, later DWB fields, and final `#endif` are outside this range.
- Register offsets, base indices, and instance tables are not in this chunk; consumers need the matching offset header and DCN 3.1.6 resource tables.
- Runtime access ordering, required delays, polling loops, interrupt clear semantics, firmware mailbox protocol, and power-management sequencing are implemented in other driver code and/or specified by hardware documentation, not by this macro-only slice.
