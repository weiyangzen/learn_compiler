# Chunk Research: chunk_e91f45c40169_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 12159-14611

## Scope

This chunk is a middle slice of the generated GC 9.1 shift/mask header. It contains C preprocessor constants for register bitfields: `*_SHIFT` macros give bit positions and `*_MASK` macros give the corresponding bit masks.

The range is data-only. It defines no functions, structs, enums, inline helpers, executable statements, or include-guard structure. There are 2,164 visible `#define` lines in this range, including 1,081 `__SHIFT` definitions and 1,120 `_MASK` definitions. The mismatch is expected in this requested slice because line 12159 starts in the middle of the previous `CPF_UTCL1_CNTL` register's mask list, and line 14611 ends at the `//GC_EDC_STATUS` comment before that register's fields.

Visible address blocks and boundaries:

- Continuation of `gc_cppdec` from an earlier chunk, starting with trailing `CPF_UTCL1_CNTL` masks and then many CP ring, interrupt, VMID, priority, program-counter, context, CPC, MEC, and power-control fields.
- Full visible `gc_cppdec2` subsection beginning at line 13456, covering scheduler doorbell controls, MQD/GFX MQD controls, ring/UTCL1 status, shader-dispatch/soft-reset controls, and CPC graphics queue selection.
- Full visible `gc_spipdec` subsection beginning at line 13632, covering SPI arbitration, work-class percentages, compute queue reset, per-CU resource reservations and enable masks, wavefront context-save controls, and export arbitration weights.
- Full visible `gc_cpphqddec` subsection beginning after `gc_spipdec`, covering HQD/HPD/MQD queue state, persistent state, packet queue/IB/EOP queues, dequeue/offload/semaphore/message controls, HQ scheduler/status/control fields, context-save, GDS resource state, errors, AQL control, and PQ write-pointer fields.
- Full visible `gc_didtdec` subsection at lines 14507-14513, defining indirect DIDT index/data fields.
- Start of `gc_gccacdec` at line 14516, covering CAC controls, aggregate counters, soft control, DIDT controls/weights, EDC control, EDC threshold, and ending just before `GC_EDC_STATUS` fields.

## APIs And Data Defined

The public API surface is the macro namespace for GC 9.1 register bitfields. Consumers use these constants with matching register-offset macros from `gc_9_1_offset.h` or related ASIC register headers.

Major macro families in this chunk include:

- CP ring-buffer setup and pointers: `CP_RB0_BASE`, `CP_RB_BASE`, `CP_RB0_CNTL`, `CP_RB_CNTL`, `CP_RB_RPTR_WR`, read-pointer address low/high registers, buffer-size masks, write-pointer polling addresses, `CP_RB0_WPTR`, `CP_RB_WPTR`, `CP_RB1_WPTR`, `CP_RB2_WPTR`, and ring active/status fields.
- CP interrupt controls and statuses: global `CP_INT_CNTL`/`CP_INT_STATUS`, per-ring `CP_INT_CNTL_RING0..2` and `CP_INT_STATUS_RING0..2`, per-ME/pipe `CP_ME1_PIPE*` and `CP_ME2_PIPE*` interrupt controls/statuses, CPC interrupt controls/statuses, and MEC F32 interrupt-disable fields.
- Doorbell and queue routing: `CP_RB_DOORBELL_CONTROL`, range lower/upper fields for RB and MEC doorbells, scheduler doorbell controls `CP_RB_DOORBELL_CONTROL_SCH_0..7`, and `CP_RB_DOORBELL_CLEAR`.
- VMID, preemption, and context state: `CP_RB_VMID`, `CP_ME0_PIPE*_VMID`, `CP_VMID_RESET`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_IQ_WAIT_TIME1`, and `CP_IQ_WAIT_TIME2`.
- CP power, memory sleep, ECC, and fatal error status: `CP_FATAL_ERROR`, `CP_PWR_CNTL`, `CP_MEM_SLP_CNTL`, `CP_ECC_FIRSTOCCURRENCE` and per-ring variants, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, and UTCL1 error/status fields for CPF/CPG/CPC/HPD/HQD paths.
- CP microcode and instruction-cache controls: CE/PFP/ME/MEC program-counter and interrupt-routine start fields plus `CP_CPC_IC_BASE_*`, `CP_CPC_IC_BASE_CNTL`, and `CP_CPC_IC_OP_CNTL`.
- SPI scheduling and resource fields: `SPI_ARB_PRIORITY`, arbitration cycle registers, work-class pipe percentages for GFX/HP3D/CS0..CS7, `SPI_COMPUTE_QUEUE_RESET`, `SPI_RESOURCE_RESERVE_CU_0..15`, `SPI_RESOURCE_RESERVE_EN_CU_0..15`, `SPI_COMPUTE_WF_CTX_SAVE`, and `SPI_ARB_CNTL_0`.
- HQD/MQD queue descriptors: `CP_HQD_*`, `CP_HPD_*`, and `CP_MQD_*` fields for queue activation, VMID, persistent state, pipe/queue priority, quantum, PQ base/rptr/wptr/doorbell/control, IB base/control/read pointer, IQ timer/rptr, dequeue, DMA/offload, semaphore, message type, atomics, HQ scheduler/status/control, EOP base/control/rptr/wptr/events, context-save, GDS resource, AQL control, and queue error fields.
- CAC/DIDT/EDC power-management fields: `DIDT_IND_INDEX`, `DIDT_IND_DATA`, `GC_CAC_CTRL_*`, CAC aggregate counters, `GC_DIDT_CTRL0..2`, `GC_DIDT_WEIGHT`, `GC_EDC_CTRL`, and `GC_EDC_THRESHOLD`.

## Control Flow

There is no runtime control flow in the chunk. All behavior is indirect through preprocessor substitution in C sources that program GC registers.

The usual consuming flow is:

1. Driver code chooses a register offset macro, normally from `gc_9_1_offset.h` or another generated offset header.
2. It combines values with field macros from this shift/mask header, commonly by shifting field values with `__SHIFT`, masking/clearing with `_MASK`, or using generated register-update helpers.
3. It writes or reads the resulting MMIO register through AMDGPU, KFD, or power-management accessors.

Representative direct uses of same-named field macros elsewhere in the tree show the expected API pattern: CP ring setup uses `CP_RB0_CNTL__RB_RPTR_WR_ENA_MASK`, KFD MQD managers compose `CP_HQD_PQ_CONTROL__*` fields, and Vega10 power tuning tables use `GC_DIDT_CTRL0__*` masks/shifts. A direct search did not find an include of this exact `gc_9_1_sh_mask.h` in the AMD driver subtree in this snapshot, while `gc_9_1_offset.h` is included by `psp_v10_0.c`; the macros may be provided through generated aggregate headers, unused for this ASIC variant in this tree, or retained as part of the generated register corpus.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layout for hardware state that consumers may mutate or inspect.

State affected by consumers includes:

- CP graphics/compute ring buffer base addresses, sizes, read/write pointers, doorbells, queue ownership, active bits, and polling behavior.
- CP interrupt enable/status bits for global, ring, pipe, MEC, and CPC paths, including GPF, ECC, dequeue request, SUA violation, opcode error, timestamp, and generic interrupt bits.
- VMID assignment, context limits, preemption state, MQD/HQD queue state, and instruction-cache invalidation/priming.
- SPI arbitration, compute resource reservation per CU, work-class allocation percentages, compute queue reset, and wavefront context-save status.
- HQD packet queue, indirect buffer, EOP queue, AQL, semaphore, offload, context-save, and error-reporting state used by compute queues and KFD-style dispatch.
- CAC/DIDT/EDC power and reliability controls, including power windows, soft snapshots, throttling trigger bit positions, EDC force-stall/reset/enable bits, and aggregate counter fields.

## Dependencies

- Matching offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`. This header supplies bitfield layouts only, not register addresses.
- Generated register access patterns depend on AMDGPU/KFD macros and helpers such as `RREG32`, `WREG32`, SOC15 register address construction, and table-driven register update code.
- The same macro names are shared across multiple GC/GFX generations. Files such as KFD MQD managers and AMDGPU GFX setup code use `CP_HQD_PQ_CONTROL__*` and `CP_RB0_CNTL__*` names, so include ordering and ASIC-specific header selection determine which generation's bit layout is compiled.
- Power-management code for Vega10-era hardware uses `GC_DIDT_CTRL0__*` style fields with `mmGC_DIDT_CTRL0`, making the DIDT/CAC/EDC field definitions part of the power-tuning register contract when this ASIC header is selected.
- Semantic meaning beyond field names depends on the hardware register database that generated this file and on surrounding AMDGPU, KFD, PSP, and PowerPlay code; this chunk does not contain comments explaining valid field values.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can make driver code update the wrong bitfield while still compiling cleanly.
- Shift/mask pairs must remain synchronized. For each field, the mask must correspond to the stated shift and width; generated consumers frequently assume this pairing when using macro names mechanically.
- The chunk starts and ends mid-register context. `CPF_UTCL1_CNTL` shifts and earlier masks are above line 12159, and `GC_EDC_STATUS` fields begin after line 14611. Chunk-local completeness checks must account for those boundaries.
- Repeated register families are intentionally regular. Per-ring, per-pipe, per-scheduler, and per-CU fields often have identical bit positions across instances; accidental divergence in one instance would be hard to detect by compilation alone.
- Some field names contain `MASK` both as part of the field name and as the suffix, for example `SPI_RESOURCE_RESERVE_EN_CU_*__TYPE_MASK_MASK` and `QUEUE_MASK_MASK`. These are not duplicate suffix mistakes; they represent fields named `TYPE_MASK` or `QUEUE_MASK`.
- Several fields cover high bits such as `0x80000000L`. Consumers must use unsigned-capable types or existing AMD register macros so sign extension does not corrupt intermediate expressions.
- This header is generated-style source. Manual edits risk breaking alignment with the matching offset header, adjacent GC 9.x variants, or token-pasting code that requires exact macro spelling.
- No direct include of `gc_9_1_sh_mask.h` was visible under `sources/linux/drivers/gpu/drm/amd` in this snapshot. That lowers observable local coverage for this exact file and increases the risk that drift would only be caught by broader generated-header or ASIC-specific build validation.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `gc_cppdec` and the missing `CPF_UTCL1_CNTL` field shifts/masks that pair with the two masks at lines 12159-12160.
- The following chunk contains the `GC_EDC_STATUS` fields introduced by the comment at line 14611 and the rest of `gc_gccacdec`, plus later address blocks and the file's closing include guard.
- The matching `gc_9_1_offset.h` file is outside this chunk; absolute register addresses and base-index information cannot be verified here.
- Actual programming sequences for CP rings, KFD HQD/MQD queues, SPI arbitration, and Vega10/Raven-style power tuning are outside this header, so field value legality and ordering requirements cannot be proven from this chunk alone.
- The generator or hardware register database for GC 9.1 is not present in this range, leaving the source of truth for reserved fields, unused bits, and ASIC-specific differences external.
