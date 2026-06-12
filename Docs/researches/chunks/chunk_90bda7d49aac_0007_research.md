# Chunk Research: chunk_90bda7d49aac_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 14941-17385

## Scope And Purpose

This chunk is a generated AMD GPU register field-mask header segment. It contains preprocessor constants only: each register field is exposed as a `*_SHIFT` constant and a matching `*_MASK` constant. There are no functions, structs, enums, inline helpers, or runtime branches in this range.

The chunk spans the end or middle of the `gc_cppdec` address block, all of a small `gc_spipdec` address block, and the beginning of `gc_cpphqddec`. It describes command processor, graphics/compute queue, interrupt, fault, debug, doorbell, DMA-watch, SDMA, SPI arbitration, and HQD/PQ state fields for GFX 11.0.0.

## API Surface

The public API is the macro namespace consumed by AMDGPU register access code. Callers combine these constants with register addresses from sibling headers and with bitfield helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `FIELD_PREP`, or local AMDGPU equivalents.

Major macro groups in this chunk:

- `CP_CU_MASK_*`, `CP_EOPQ_WAIT_TIME`, `CP_CPC_MGCG_SYNC_CNTL`: CU-mask address/control and command-processor timing/clock-gating sync fields.
- `CPC_INT_*`, `CP_INT_*`, `CP_INT_*_RING*`, `CP_ME*_PIPE*_INT_*`: interrupt info, interrupt enable, and interrupt status bit definitions for graphics rings and compute pipes.
- `CP_GFX_ERROR`, `CPG_UTCL1_*`, `CPC_UTCL1_*`, `CPF_UTCL1_*`, `CP_HPD_UTCL1_*`: UTCL1 fault/error/status fields for command processor front-end blocks and HPD/HQD decode.
- `CP_RB*`, `CP_RING*`, `CP_PROCESS_QUANTUM`, `CP_RB_DOORBELL_*`: ring-buffer base, control, pointer, VMID, priority, quantum, doorbell range, clear, and status fields.
- `CP_ME*_PIPE_PRIORITY*`, `CP_MEC*_PRGRM_CNTR_START`, `CP_*_INTR_ROUTINE_START`: micro-engine pipe priority counters and microcode program/intr routine start fields.
- `CP_MEC*_F32_INTERRUPT`, `CP_MEC*_F32_INT_DIS`, `CP_ME_F32_INTERRUPT`, `CP_PFP_F32_INTERRUPT`: firmware interrupt and interrupt-disable status bits.
- `CP_PWR_CNTL`, `CP_ECC_FIRSTOCCURRENCE*`, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`: power-clock halt, ECC/EDC reporting, and error-protection control fields.
- `CP_DEBUG`, `CP_CPC_DEBUG`, `CP_PQ_WPTR_POLL_CNTL*`: debug bus, clock-gating override, packet/filter disables, and PQ write-pointer polling controls.
- `CPC_SUSPEND_*`, `CP_SUSPEND_*`, `CP_VMID_*`, `CP_CONTEXT_CNTL`: context, suspend/resume, preempt, and VMID reset/status fields.
- `CPC_DDID_*`, `CP_DDID_*`, `CP_GFX_DDID_*`: DDID base/control and graphics DDID queue counter fields.
- `CP_GFX_HPD_*`, `CP_GFX_MQD_*`, `CP_GFX_HQD_*`, `CP_HQD_*`: graphics and compute queue descriptor state, queue-manager controls, ring pointers, MQD base, PQ base/pointers, persistent state, and doorbell controls.
- `CP_DMA_WATCH[0-3]_*`, `CP_DMA_WATCH_STAT*`: four DMA watchpoint slots and the reporting status fields.
- `CP_CPC_BUSY_HYSTERESIS`, `CP_CPF_BUSY_HYSTERESIS*`, `CP_CPG_BUSY_HYSTERESIS*`, `CP_SOFT_RESET_CNTL`, `CP_SD_CNTL`: busy hysteresis counters, soft-reset bits, and shader-doorbell/system-dispatch enables.
- `CPG_RCIU_CAM_*`, `CP_GPU_TIMESTAMP_OFFSET_*`, `CP_SDMA_DMA_DONE`, `CP_PFP_SDMA_CS`, `CP_ME_SDMA_CS`, `CPF_GCR_CNTL`: CAM programming, timestamp offset, SDMA handshaking, and GCR command fields.
- `SPI_ARB_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_USER_ACCUM_VMID_CNTL`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_*`: SPI arbitration cycles/priority, workload pipe percentage controls, per-VMID debug controls, compute queue reset, and wavefront context-save bits.

## Control Flow

There is no executable control flow. The only ordering is declaration order, grouped by `// addressBlock:` and per-register comments. Build-time inclusion exposes the macros to any translation unit including this header directly or indirectly.

Runtime control flow exists in consumers: driver code will read or write registers, mask values with `*_MASK`, shift values by `*_SHIFT`, and rely on the mask/shift pair matching the hardware register layout. This chunk therefore acts as a data contract between generated ASIC register metadata and C code that programs GFX11 command processor and SPI registers.

## State Represented

The macros describe hardware state fields, not C state. Important state categories visible here include:

- Queue and ring state: RB/HQD base addresses, read/write pointers, buffer size, VMID, active/mapped bits, queue priority, quantum, dequeue request, queue-manager control, and PQ/PQ doorbell fields.
- Interrupt state: ring-level and pipe-level enable/status fields, firmware interrupt summaries, ECC/error bits, generic interrupts, timestamp interrupts, opcode/reserved-bit errors, and privileged access violations.
- Fault and memory-translation state: UTCL1 control/status/error fields, retry/fault/PRT detection, address high bits, VMID/type fields, and DMA watchpoint matching/reporting fields.
- Power/debug/reset state: clock halt bits per ME/pipe, debug bus selection and gating overrides, busy hysteresis counters, SDMA/doorbell clear state, soft reset selectors, and SD control enables.
- SPI state: arbitration schedule, weighted pipe percentages for graphics/HP3D/CS pipes, per-VMID debug/trap/exception settings, compute queue reset, and wavefront context save busy/interrupt bits.

## Dependencies And Integration

This chunk depends on the surrounding header for include guards, generated-file provenance, and any earlier/later register-mask macros. It does not include other headers itself in this range.

Consumers depend on exact macro spelling. The pattern is `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; generated AMDGPU code commonly uses these names mechanically. The long integer suffix `L` appears on most masks, so consumers should treat these as integer constants suitable for 32-bit register values while allowing normal C integer promotion.

This file is paired conceptually with GFX 11.0.0 register offset/address headers under the same `asic_reg/gc` tree. The masks here are not useful alone; callers need the corresponding register addresses and register accessors.

## Risks And Edge Cases

- A wrong mask or shift silently corrupts hardware programming. There is no type checking, range checking, or runtime validation in this header.
- Many groups are repeated with near-identical fields across rings, pipes, and ME instances. Manual edits are high risk because copy/paste mistakes can affect only one pipe or one ring variant.
- Some field names include legacy or hardware-specific spelling such as `OVERIDE`, `CNTX`, `PRGRM`, `BUFSZ`, and `OBSOLETE`. Renaming them for style would break generated-name consumers.
- Address fields often start at bit 2, 3, 7, or 12 and reserve low bits for alignment. Consumers must not pass byte addresses without applying the documented mask/shift behavior expected by the register programming path.
- Several masks use high bits such as `0x80000000L`; signedness-sensitive code should avoid storing these masks in signed narrow integer types.
- Reserved fields (`RSVD`, `RSVD1`, `RSVD2`, `OBSOLETE`) are still exposed. Consumer writes must preserve reserved bits according to hardware programming requirements, which are not documented in this chunk.
- The chunk ends in the middle of `CP_HQD_PQ_CONTROL`: line 17385 defines `WPTR_CARRY_MASK`, while the remaining masks for fields declared at lines 17369-17383 are outside this chunk.

## Unresolved Cross-Chunk References

- File-level include guards, license, generated metadata, and any shared comments are outside this range.
- `gc_cppdec` starts before line 14941, so earlier command processor mask groups and possibly the start of related register families are in previous chunks.
- `CP_DEBUG` appears after `GB_EDC_MODE` without a nearby `//CP_DEBUG` comment in this visible range; its register comment may be in an earlier line or omitted by generation.
- The `gc_cpphqddec` block begins at line 17244 and continues past line 17385. The rest of `CP_HQD_PQ_CONTROL` and subsequent HQD/PQ/IQ/EOP fields must be researched in the next chunk.
- Any semantic meaning of enumerated field values, reset values, access modes, and register addresses is outside this mask header chunk and must come from generated offset headers, hardware specs, or driver call sites.
