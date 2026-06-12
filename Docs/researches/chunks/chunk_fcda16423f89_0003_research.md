# Chunk Research: chunk_fcda16423f89_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 4727-7169

## Scope and Role

This chunk is a generated AMD DCN 3.0.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, enums, executable statements, or direct MMIO accesses are defined in the visible range.

The macros expose the bit layout contract for display interrupt status/interrupt routing registers, DMCUB control and mailbox registers, MMHUBBUB/MCIF writeback registers, VGAIF registers, HDA/Azalia stream registers, and DC performance monitor instances. Each visible register field is represented by `__SHIFT` and `_MASK` macros, with masks emitted as `L` integer literals.

## Visible APIs and Register Surface

- `DISP_INTERRUPT_STATUS_CONTINUE22` through `DISP_INTERRUPT_STATUS_CONTINUE25` define chained display interrupt-status bitfields. The visible fields cover DCPG IHC power-up/down domains 8-21, ABM0 ready/backlight-update interrupts, OTG0-5 vertical-update-no-lock and DRR v-total-reach interrupts, DSC0-5 input-underflow/core-error interrupts, DWB0/1 frame-captured and overflow interrupts, DMCUB outbound interrupt, DCN PMM GPIO interrupt, DMUB trace-buffer interrupt, and continuation bits to the next status word.
- `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` define packed 3-bit start-position fields for display pipes D1-D6 or D1-D8, depending on event type.
- `*_INTERRUPT_DEST` registers map interrupt sources to destinations. Families include DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DCHUB performance counter, DPP performance counter, MPC, OPP, OPTC, OTG0-5, DIG, I2C/DDC/HPD, DIO/DCIO/HPD, AZ audio, AUX, and DSC interrupt routing.
- `DMCUB_*` fields under `dce_dc_dmu_dmcub_dispdec` define DMUB/DMCUB memory-region offsets, high-offset halves, top-address enable bits, region-3 code-window base/top/offset fields, interrupt enable/ack/status/type registers, external interrupt status/context/ack, instruction/data fault addresses, security and memory controls, inbox/outbox base/size/read/write pointers, timer triggers/window/current value, scratch registers 0-15, DMCUB enable/reset/trace/light-sleep controls, GPINT data registers, undefined-address fault address, low-sleep wake interrupt enable, memory power control, and processor ID.
- `MCIF_WB_*` fields under `dce_dc_mmhubbub_mcif_wb0_dispdec` define writeback buffer-manager control/status, buffer pitch, four buffer status/status2 sets, arbitration, SCLK/p-state/self-refresh controls, luma/chroma sizes, low and high Y/C addresses for buffers 1-4, per-buffer resolution, DRAM-speed-change duration, VMID, and minimum time-to-urgent.
- `MMHUBBUB_*`, `WBIF0_*`, `WBIF_SMU_WM_CONTROL`, `DMU_IF_ERR_STATUS`, and `VGA_SRC_SPLIT_CNTL` fields define watermark and warmup configuration/status/addressing, WBIF misc and outstanding counters, memory power status/control, clock-gating controls, soft resets, DMU interface error status, client unit IDs, and warmup VMID control.
- `MCIF_CONTROL`, `MCIF_WRITE_COMBINE_CONTROL`, and `MCIF_PHASE{0,1,2}_OUTSTANDING_COUNTER` under `dce_dc_mmhubbub_vgaif_dispdec` expose VGAIF latency-counter and write-combine/outstanding-counter fields.
- `DC_PERFMON3_*` exposes a complete performance-monitor register family: counter control, counter control 2, per-counter state/select fields for counters 0-7, perfmon control/control2, counter interrupt status/ack plus high-value bits, low counted value, high read selector, and low read value.
- `AZF0STREAM0` through `AZF0STREAM7` expose repeated Azalia stream index/data register fields. Each stream has an 8-bit register index, write-enable bit, and 32-bit register data field.
- `AZ_CLOCK_CNTL` exposes Azalia stream/control clock-gating disable bits and a DCIPG test-clock selector.
- `DC_PERFMON4_*` begins the HDA/Azalia performance-monitor family with counter control, counter control 2, counter state, and the first three shift fields of `DC_PERFMON4_PERFMON_CNTL`; the rest of that register and following perfmon4 fields are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering semantics are implicit in generated register layout:

- Consumers combine a field value with its `__SHIFT` and `_MASK` constants to read or write fields in 32-bit hardware registers.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` status words form a continuation chain by reserving bit 31 for the next status register. This chunk starts at `CONTINUE22`, whose predecessor is referenced just before the chunk, and carries the chain through `CONTINUE25`.
- DMCUB interrupt handling has an implied enable/status/ack/type flow, but this file only defines bit positions. Handler sequencing is implemented elsewhere.
- DMCUB mailbox and GPINT fields imply producer/consumer pointer flow for inboxes and outboxes, but pointer updates and synchronization are outside this header.
- Perfmon fields imply a configure-run-read/ack flow using `PERFCOUNTER_*`, `PERFMON_*`, and interrupt status/ack fields, but this chunk contains no code that starts counters or reads results.

## State and Data Model

- The represented state is hardware register state, exposed as compile-time field positions and masks.
- Most visible APIs are one-register bitfield definitions: a register comment followed by paired `__SHIFT` and `_MASK` macros for each field.
- Interrupt status and destination registers are dense 32-bit maps. Many route or report per-instance sources across repeated hardware blocks: OTG0-5, DSC0-5, HPD1-6, AUX1-6, DPP/DCHUB perf counters 0-7, DCPG domains, and AZ endpoints 0-7.
- DMCUB region registers split addresses into low-offset and high-offset pieces; top-address registers include enable bits at bit 31. Region 3 is subdivided into code windows `CW0` through `CW7`.
- DMCUB inbox/outbox, scratch, timer, fault-address, GPINT, and control fields are full-width or near-full-width register payloads and are likely consumed by DMUB firmware-management code.
- MCIF writeback state is buffer-centric. Buffers 1-4 repeat active/locked/overflow/disable/mode/tag/next/current-line fields, second-status fields for new content/color depth/TMZ/overrun/eye flag, address low/high halves, and width/height fields.
- Perfmon3 and Perfmon4 share an identical repeated control/state schema in this range, suggesting generated instances for different display address blocks.

## Dependencies

- This file depends on the larger generated DCN 3.0.0 register-header contract and include guard outside the requested range.
- Driver code depends on exact macro spellings. The preprocessor provides no type checking, range checking, or validation that a `_MASK` belongs to the corresponding `__SHIFT`.
- Address macros for these registers are not defined in this `*_sh_mask.h` chunk; consumers must pair these masks/shifts with register-address definitions from related generated headers, typically the matching `dcn_3_0_0_offset.h` family.
- Interrupt meaning depends on AMD display interrupt source mappings and handler code outside this header. For example, status bits for DMCUB, OTG, HPD, AUX, DSC, DPP, DCHUB, DCPG, and AZ need external IRQ-source tables and service routines.
- DMCUB mailbox, memory-region, security, and fault fields depend on DMUB firmware protocols and DMCUB driver code elsewhere in the AMD display stack.
- MCIF/MMHUBBUB/WBIF fields depend on writeback, memory-watermark, VMID, power-management, and clock-gating code outside this chunk.

## Risks and Invariants

- The chunk ends mid-register: only the first three `DC_PERFMON4_PERFMON_CNTL` shift macros are visible. Its remaining shifts and all masks are in the following chunk, so this chunk alone must not be treated as a complete perfmon4 API.
- The chunk is adjacent to the `DISP_INTERRUPT_STATUS_CONTINUE21` continuation bit before line 4727. Cross-chunk analysis is required to describe the complete interrupt-status chain entering `CONTINUE22`.
- Generated field names occasionally contain repeated suffixes such as `*_MASK_MASK` for fields whose hardware name itself ends in `MASK` (`MCIF_WB_NB_PSTATE_LATENCY_WATERMARK`, `MCIF_WB_WATERMARK`). Consumers should not normalize these names without checking actual macro spellings.
- There is a visible spelling anomaly inherited from the hardware/generated name: `GENERIC_I2C_DDC_READ_REUEST` appears in the immediately preceding context, and similar generated spellings may be ABI-like for macro consumers. Renaming would break call sites.
- Several registers contain write-one/ack-looking fields (`*_INT_ACK`, fault clear bits, soft reset bits, enable bits), but this header does not encode access semantics. Treating masks as ordinary read/modify/write fields without register-specific rules could acknowledge interrupts or alter reset/power state unexpectedly.
- Many masks occupy high bits, including bit 31 continuation/status/ack fields. Signed integer handling or implicit narrowing can produce incorrect values if consumers do not use unsigned 32-bit register operations.
- The repeated interrupt-destination families are easy to process incorrectly with ad hoc string matching because some are per-instance (`OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`), some are aggregate (`DIG_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`), and some include performance-counter destinations.
- No local validation proves that each shift/mask pair is internally consistent. Since this is generated data, the hardware database or generated-header tests are the authoritative source.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `DISP_INTERRUPT_STATUS_CONTINUE21` definition and its bit-31 transition into `DISP_INTERRUPT_STATUS_CONTINUE22`.
- The following chunk is needed to complete `DC_PERFMON4_PERFMON_CNTL` and the remainder of the `DC_PERFMON4_*` register family.
- Related generated offset/address headers are needed to map each visible field macro to an actual MMIO register address.
- IRQ source tables and AMDGPU display interrupt handlers are needed to determine which of the visible interrupt status/destination fields are actually enabled, routed, acknowledged, or ignored at runtime.
- DMUB/DMCUB firmware interface definitions are needed to interpret inbox/outbox payloads, scratch register conventions, GPINT meanings, memory-region layout, and fault handling.
- MCIF/MMHUBBUB writeback implementation code is needed to determine buffer lifecycle semantics, locking behavior, TMZ handling, p-state/watermark update sequencing, and safe power/reset ordering.
