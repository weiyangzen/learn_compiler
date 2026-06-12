# Chunk Research: chunk_f14ba0f310b5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 8821-11039

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask register-field header. It contains only C preprocessor constants in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern. It defines no functions, structs, enums, executable statements, or standalone runtime data objects.

The range starts in the mask half of `DISP_INTERRUPT_STATUS_CONTINUE19` and ends in the middle of `DC_PERFMON4_PERFCOUNTER_CNTL`. Complete visible register-field groups cover display interrupt continuation registers, interrupt destination registers, DMCUB/RBBMIF control and fault state, MCIF writeback/MMHUBBUB fields, DC performance monitor 3, Azalia stream index/data fields, and Azalia clock control. Because this is a `*_sh_mask.h` file, the actual MMIO offsets live in the matching `dcn_3_5_0_offset.h` file.

## APIs And Data Defined

- The public API surface is a set of generated macros consumed by token-pasting register helpers. For each field, the header typically provides a bit shift and a bit mask.
- `DISP_INTERRUPT_STATUS_CONTINUE19` through `DISP_INTERRUPT_STATUS_CONTINUE25` expose status bits for Azalia endpoint audio events, DP fast-training/video-stream-disable events, OTG vupdate/vstartup/vready/no-lock/DRR events, DCPG domain power events, DSC perf counters, and DMCUB timer/mailbox/general/fault events.
- `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST` map interrupt sources to destination/routing bits.
- `DC_GPU_TIMER_START_POSITION_*` groups provide 3-bit timer start-position fields for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY` across display pipes.
- DMCUB/RBBMIF groups include security, timeout, timeout-disable, status, region offset/top/base-address, interrupt enable/ack/status/type, external interrupt, fault-address, mailbox, timer, scratch, GPINT, memory power, and control fields.
- MCIF writeback/MMHUBBUB groups include buffer manager controls/status, pitch, four buffer status/status2 blocks, arbitration, buffer Y/C low and high addresses, buffer resolution, VMID/security, watermarks, warmup setup, clock/power/reset controls, and outstanding counters.
- `DC_PERFMON3_*` defines the full visible perfmon3 counter/control/state/counter-value field set: event selection, counted-value selection, increment/run-enable modes, interrupt enable/status/ack bits, eight counter state slots, control-off selection, and high/low counter-value access.
- `AZF0STREAM0_AZALIA_STREAM_INDEX` through `AZF0STREAM7_AZALIA_STREAM_DATA` define repeated stream register index/data windows, each with an 8-bit indexed-register selector, a write-enable bit, and a 32-bit data payload.
- `AZ_CLOCK_CNTL` exposes Azalia stream/control clock gate disable fields and a `DCIPG_TEST_CLK_SEL` field.
- The final visible group begins `DC_PERFMON4_PERFCOUNTER_CNTL`, but only fields through `PERFCOUNTER_HW_CNTL_SEL_MASK` are inside this chunk.

## Control Flow

There is no direct runtime control flow in this range. The macros affect control flow indirectly through AMD display register helper paths:

1. DCN 3.5 source files include `dcn_3_5_0_offset.h` and this `dcn_3_5_0_sh_mask.h`.
2. Register tables and helper macros paste a register and field name into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. Read/write/update helpers use the offset macro from the matching offset header plus the mask/shift macro from this file to isolate or update a hardware field.
4. The resulting MMIO operations configure interrupt routing, acknowledge DMCUB mailbox/GPINT events, program firmware windows, update writeback buffers and MMHUBBUB controls, or read perf counter/audio status fields.

Concrete visible consumers include DCN 3.5 DMUB and IRQ code: `dmub_dcn35.h` lists many DMCUB register and field macros from this range, `dmub_dcn35.c` updates `DMCUB_INTERRUPT_ENABLE__DMCUB_GPINT_IH_INT_EN` and `DMCUB_INTERRUPT_ACK__DMCUB_GPINT_IH_INT_ACK`, and `irq_service_dcn35.c` uses the DMCUB outbox enable/ack fields for `DC_IRQ_SOURCE_DMCUB_OUTBOX`.

## State And Data Effects

- The chunk itself has no storage and mutates no state.
- Consumers use these constants to manipulate hardware state through MMIO fields. A field write can enable or disable interrupts, acknowledge pending events, clear fault state, route interrupts, gate clocks, reset soft blocks, configure DMCUB windows/mailboxes, change writeback buffer state, or control perfmon counting.
- Several fields represent read-only or status-like state from hardware, including interrupt status bits, buffer active/locked/overflow/current-line fields, RBBMIF timeout/status flags, DMCUB fault addresses, memory power state, outstanding counters, and perf counter active/status bits.
- Acknowledgement fields are stateful side-effect fields. Examples in this range include `DMCUB_INTERRUPT_ACK`, `RBBMIF_INT_STATUS__RBBMIF_TIMEOUT_ACK`, DMCUB external interrupt ack, writeback software interrupt ack, and perfmon counter/control-off interrupt ack bits.
- Full-register fields with `0xFFFFFFFFL` masks, such as many DMCUB mailbox pointers, scratch registers, address fields, timer values, Azalia stream data, and perfmon low values, indicate that consumers may read or write the entire 32-bit register value through a named field.

## Dependencies

- The matching offset macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk supplies bit positions only, not register addresses.
- DCN 3.5 display code includes this header from `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`.
- Token-pasting helper layers such as `DMUB_SR`, `DMUB_SF`, `IRQ_REG_ENTRY`, `IRQ_REG_ENTRY_DMUB`, `REG_READ`, `REG_WRITE`, and `REG_UPDATE` depend on the exact macro names and on the presence of both shift and mask definitions for requested fields.
- Hardware semantics depend on DCN 3.5.0 generated register metadata outside this header, firmware/DMUB mailbox contracts, interrupt-source mappings, and display block instance counts.
- This chunk is closely coupled to adjacent generated chunks in the same file because it starts and ends inside complete register-field groups.

## Risks And Invariants

- Exact generated values are the primary invariant. Changing a mask or shift can silently write the wrong bitfield while preserving successful compilation.
- Macro names are part of the API. Renaming, changing instance numbers, or changing field spelling breaks token-pasting consumers even if the numeric constant is unchanged.
- Shift/mask pairs must stay consistent. For single-bit fields, `MASK` should match `1 << SHIFT`; for multi-bit fields, the mask width must match the hardware field width. Manual edits to either side are high risk.
- Interrupt continuation registers use bit 31 as a next-status continuation flag in several groups. Misinterpreting these as independent source bits could break interrupt traversal logic.
- Several families are instance-repeated (`OTG0` through `OTG5`, Azalia streams 0-7, writeback buffers 1-4, DMCUB region3 CW0-CW7). Copy/paste or generator errors that shift one instance can route or program the wrong hardware block.
- Some status/ack fields likely have write-one-to-clear or pulse semantics in consumers. Treating them as normal persistent bits can lose interrupts or leave faults uncleared.
- The chunk contains a likely generated duplication around `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK__SHIFT` appearing twice in the visible range. Because this is generated hardware metadata, this should be verified against the authoritative register spec before deciding whether it is benign or a generator defect.
- Boundary-local validation will be misleading: line 8821 lacks the earlier `DISP_INTERRUPT_STATUS_CONTINUE19` shifts and initial masks, and line 11039 lacks the remaining `DC_PERFMON4_PERFCOUNTER_CNTL` masks after `PERFCOUNTER_HW_CNTL_SEL_MASK`.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE19` is before this chunk, including the shifts and early masks for audio format-change endpoint fields.
- The remainder of `DC_PERFMON4_PERFCOUNTER_CNTL` and following perfmon4 registers are after this chunk.
- The include guard, license header, and many earlier register-field groups are outside the requested range; the closing `#endif` is also outside it.
- Offset/base-index definitions in `dcn_3_5_0_offset.h` are required to resolve actual MMIO addresses for every register named here.
- The runtime code that programs most interrupt destinations, MCIF writeback fields, MMHUBBUB controls, perfmon counters, and Azalia stream registers is outside this chunk.
- The generated source database or register specification for DCN 3.5.0 is not visible, so reserved bits, access types, reset values, and authoritative field meanings cannot be fully verified from this slice alone.
