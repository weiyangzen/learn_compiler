# Chunk Research: chunk_7b4728f0fdc5_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`  
Line range: 14510-16935

## Scope

This chunk is a middle slice of a generated AMD GPU GC 9.4.3 shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, inline helpers, executable statements, or local storage in this range.

Within the requested range there are 2,171 visible `#define` directives: 1,084 `__SHIFT` macros and 1,087 `_MASK` macros. The range starts inside the `CP_ME1_PIPE1_INT_CNTL` register block, so that block's comment and first field shifts are outside the chunk. The range ends inside `TCP_UTCL1_CNTL2`, with the last visible line defining `FORCE_FRAG_2M_TO_64K_MASK`; later masks for the same register are outside the chunk.

The visible content covers the tail of CP/MEC interrupt-control definitions, CP context and queue status fields, CP error/status and doorbell blocks, SPI arbitration/debug/resource-reservation fields, HQD/MQD queue descriptor fields, and the start of TCP/UTCL1 cache/watchpoint control fields.

## APIs And Data Defined

The exported API surface is the generated macro namespace:

- `REGISTER__FIELD__SHIFT` gives the bit position for a field.
- `REGISTER__FIELD_MASK` gives the already shifted bit mask for the same field.

Consumers include this header with the matching GC 9.4.3 register offset header and use these constants in MMIO read/modify/write helpers, field extraction helpers, polling loops, interrupt handling, queue setup, debug paths, or error-reporting code. The chunk itself provides no type checking, field-width validation, reset values, access permissions, or side-effect documentation.

Major visible register groups:

- CP ME/MEC interrupt surfaces: `CP_ME1_PIPE{1..3}_INT_CNTL`, `CP_ME2_PIPE{0..3}_INT_CNTL`, `CP_ME{1,2}_PIPE{0..3}_INT_STATUS`, `CP_ME{1,2}_INT_STAT_DEBUG`, `CPC_INT_CNTL`, and `CPC_INT_STATUS`. These expose enable/status/asserted bits for query completion, dequeue request, CP ECC, SUA violation, GPF, WRM timeout, privileged register access, opcode error, timestamp, reserved-bit error, and generic interrupt sources.
- CP scheduling and execution setup: pipe priority counters, per-pipe priority, program-counter and interrupt-routine start fields for CE/PFP/ME/MEC, context limits, instruction-queue wait timers, ring-base high fields, VMID reset/preempt/status, PQ doorbell status, CPC instruction-cache base/control/operation fields, and MEC F32 interrupt-disable masks.
- CP reliability/error state: `CPC`, `CPF`, and `CPG` correctable/uncorrectable error status low/high registers with valid flags, address fragments, memory IDs, ECC/parity/other indicators, error info, counters, poison/FED counters, and reserved fields.
- `xcd0_gc_cppdec2` block: scheduler doorbell controls `CP_RB_DOORBELL_CONTROL_SCH_0` through `_7`, doorbell clear, CP CPF/CPG/CPC DSM error-injection controls, EDC FUE controls, GFX MQD control/base registers, RB status, CPF/CPG/CPC UTCL1 status, CP SD control, soft reset controls, and CPC graphics controls.
- `xcd0_gc_spipdec` block: SPI arbiter priority/cycle controls, shader-stage debug enables, compute pipe debug masks, workload pipe percentage registers, global debug wave/trap/per-VMID controls, scratch address status, reset/debug and compute queue reset fields, CU resource reservation and reservation-enable registers for CU 0 through CU 15, compute wavefront context-save controls, and export arbiter weights.
- `xcd0_gc_cpphqddec` block: HQD/HPD/MQD queue descriptor control and status fields, including GFX messages, ROQ offsets, HPD status, UTCL1 error reporting, MQD/HQD base addresses, active/VMID/persistent state, priorities, quantum, PQ base/rptr/wptr/doorbell/control, IB base/control/rptr, IQ timer/rptr, dequeue/offload/semaphore/message controls, HQ scheduler/status/control words, EOP ring controls and pointers, context-save addresses/sizes, GDS resource state, HQD error flags, AQL controls, and AQL dispatch ID fields.
- `xcd0_gc_tcpdec` block start: TCP watchpoint address/control registers for watchpoints 0 through 3, GATCL1 cache control, ATC EDC count, TCP DSM irritator controls, clock-gating controls, `TCP_UTCL1_CNTL1`, and the first part of `TCP_UTCL1_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. The only flow is compile-time macro substitution:

1. A driver source includes this generated header and the companion register-address header.
2. Register access code combines an address macro with a field `SHIFT`/`MASK` pair from this file.
3. The resulting value is written to, read from, or polled against hardware registers.

Hardware-level flows are implied by field names. Interrupt enable/status/debug masks gate or observe CP interrupt delivery. Doorbell and queue pointer fields participate in queue scheduling. Cache invalidate, prime, force-miss, clock-gating, and UTCL1 fields affect memory/cache behavior. Queue descriptor fields drive HQD/MQD activation, dequeue, offload, EOP, IB/IQ/PQ, AQL, and context-save behavior. DSM and EDC fields support diagnostic/error-injection and reliability flows.

## State And Data Effects

This header stores no software state and performs no reads or writes. It describes hardware state surfaces that are mutable elsewhere:

- Interrupt state for ME1/ME2 pipes and CPC, including enable, status, and debug/asserted views.
- Queue and scheduling state: pipe priority, context counts, IQ wait times, VMID reset/preempt/status, doorbell update/hit/enable state, HQD active state, queue priority, quantum, PQ/IB/IQ/EOP read/write pointers, queue sizes, and dequeue/offload controls.
- Address and memory state: ring bases, CPC instruction-cache base and VMID/cache-policy fields, MQD and HQD base addresses, EOP and context-save addresses, UTCL1 error address fragments, TCP watchpoint addresses, and TCP/UTCL1 cache invalidation controls.
- Reliability and diagnostics: EDC enable/disable and FUE controls, correctable/uncorrectable error status registers for CPC/CPF/CPG, DSM irritator/error-injection controls for CPF/CPG/CPC/TCP, scratch address overflow/status, reset-debug state, and HQD/TCP UTCL1 error flags.
- Shader/debug/resource state: SPI stage enables, compute pipe masks, wave/trap/per-VMID debug controls, workload pipe percentages, CU resource reservations, and compute wavefront context-save busy/interrupt controls.
- Cache/translation control state: CPC instruction-cache operations, TCP GATCL1 and UTCL1 invalidation/force-miss/fifo/cache-size controls, TCP clock-gating disables, and TCP watchpoint VMID/ATC/mode/valid fields.

## Dependencies

- The normal C preprocessor and the include guard established earlier in the file.
- The generated GC 9.4.3 register offset/address header, which maps the register names represented here to MMIO addresses.
- AMDGPU/DRM register access helpers and token-pasting field macros elsewhere in the driver tree. This chunk only supplies constants; it does not define the helper APIs that consume them.
- Hardware register metadata or programming guides for legal field values, reset values, access type, clear semantics, sticky status behavior, and side effects.
- Adjacent chunks of this same generated header for complete register families at the range boundaries and for related CP/SPI/HQD/TCP definitions that are not visible here.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any incorrect shift or mask can silently program the wrong hardware bit, read the wrong status, or clear/enable the wrong interrupt.
- Shift/mask pairs must stay aligned. This chunk is generated in the common pattern of listing shifts first and masks second, but the requested line boundaries split complete register blocks at both ends.
- Many registers have similar names but different semantics: `*_INT_CNTL`, `*_INT_STATUS`, and `*_INT_STAT_DEBUG` compile interchangeably as constants but represent enable, latched status, or debug/asserted views.
- Queue descriptor fields control active scheduling state. Misprogramming HQD/MQD/PQ/IB/IQ/EOP/AQL fields can hang queues, drop doorbells, misreport read/write pointers, or break preemption/context-save flows.
- Error and diagnostic fields may be sticky, write-one-to-clear, hardware-owned, or error-injection controls. The header does not encode those access rules.
- Repeated indexed blocks invite wrong-instance mistakes: ME pipes 0-3, scheduler doorbells 0-7, CU resource reservations 0-15, TCP watchpoints 0-3, and CP CPF/CPG/CPC variants have nearly identical field shapes.
- Reserved fields such as `RSV_*`, `RSVR_*`, `SPARE`, and `RESERVED` are exposed as macros because the generator emits them, but they should not be treated as usable software controls without hardware documentation.
- Some masks use full-width `0xFFFFFFFFL` values and others are narrower 16-bit-looking masks. Callers must not infer register width or signedness from the `L` suffix alone.

## Unresolved Cross-Chunk References

- Earlier lines contain the `CP_ME1_PIPE1_INT_CNTL` comment and its first shifts: `CMP_QUERY_STATUS_INT_ENABLE`, `DEQUEUE_REQUEST_INT_ENABLE`, `CP_ECC_ERROR_INT_ENABLE`, `SUA_VIOLATION_INT_ENABLE`, and `GPF_INT_ENABLE`. This chunk starts at `WRM_POLL_TIMEOUT_INT_ENABLE__SHIFT`.
- Earlier chunks also contain `CP_ME1_PIPE0_INT_CNTL` and likely the preceding CP queue/write-pointer polling definitions that lead into this repeated interrupt-control family.
- Later lines complete `TCP_UTCL1_CNTL2` with masks for `THRASHING_TIMEOUT_PROTECT_ENABLE` and `THRASHING_ENABLE`, then continue into TCP status, DSM2, performance-counter, and later TCP/TCA-related definitions.
- The matching offset/default headers are outside this chunk, so absolute addresses, reset values, and register access classes cannot be verified here.
- Actual driver call sites are outside this generated header; this chunk cannot determine which fields are actively used, which are diagnostic-only, or which are generated but unused for GC 9.4.3 hardware.
