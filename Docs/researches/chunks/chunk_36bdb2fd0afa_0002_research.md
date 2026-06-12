# Chunk Research: chunk_36bdb2fd0afa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 2559-5104

## Scope

This chunk is a generated AMD GC 11.0.3 register shift/mask header slice. It contains only preprocessor constants: 2,128 `#define`s following the `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` naming contract, plus register grouping comments. There are no functions, types, executable statements, include directives, or local conditionals inside the requested range.

The range starts in the middle of the `SDMA0_QUEUE7_RB_AQL_CNTL` definition: earlier shift definitions and the register marker for that group are in the previous chunk. It then finishes the tail of `SDMA0_QUEUE7` mid-command and preemption metadata before entering the `// addressBlock: gc_sdma0_sdma1dec` block. Most of the chunk covers `SDMA1` global registers and queue register metadata for queues 0 through 6, then it reaches the first part of `SDMA1_QUEUE7` and ends after `SDMA1_QUEUE7_CONTEXT_STATUS`.

## APIs And Data Contract

The API surface is the macro set consumed by AMDGPU register helpers elsewhere. For each hardware field, this header exposes:

- `REGISTER__FIELD__SHIFT`: the low-bit position of `FIELD` in `REGISTER`.
- `REGISTER__FIELD_MASK`: the already-positioned bit mask for `FIELD`.

Representative examples include `SDMA1_CNTL__MIDCMD_PREEMPT_ENABLE__SHIFT` and `_MASK`, `SDMA1_STATUS_REG__RB_EMPTY__SHIFT` and `_MASK`, `SDMA1_QUEUE0_RB_CNTL__RB_ENABLE__SHIFT` and `_MASK`, and `SDMA1_QUEUE6_RB_AQL_CNTL__AQL_PACKET_SIZE__SHIFT` and `_MASK`.

Consumers are expected to use token-pasting register helpers rather than direct string lookup. The textual naming contract is therefore as important as the numeric values: a typo in `REGISTER` or `FIELD` breaks macro expansion, while an incorrect shift or mask can corrupt an adjacent hardware bitfield.

## Register Families Covered

The visible `SDMA0` material is only the tail of queue 7:

- `SDMA0_QUEUE7_RB_AQL_CNTL` completion fields, including packet step, mid-command preempt controls, and overlap enable.
- `SDMA0_QUEUE7_MINOR_PTR_UPDATE`, `SDMA0_QUEUE7_RB_PREEMPT`, eleven `MIDCMD_DATA` registers, and `SDMA0_QUEUE7_MIDCMD_CNTL`.

The `SDMA1` global block covers engine-level control and status metadata:

- Start, wakeup, timestamp, power control, and main `SDMA1_CNTL` interrupt/control fields.
- Tuning and compatibility registers such as `CHICKEN_BITS`, `CHICKEN_BITS_2`, burst/combine controls, clock-gating overrides, watermarks, and reserved high-bit fields.
- Address and memory-layout metadata through `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `TILING_CONFIG`, `HASH`, physical address fields, hole address fields, and read-pointer/IB fetch offsets.
- Status and diagnostics through `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `FED_STATUS`, `ERROR_LOG`, `INT_STATUS`, EDC counters/configuration, IOV violation logs, AQL status, checksum registers, and scratch/dummy registers.
- Scheduling, reset, timeout, atomic, UTCL1, TLBI/GCR, credit, queue-status, watchdog, process quantum, global quantum, and CE-control fields.

The queue sections repeat a common per-queue register shape for `SDMA1_QUEUE0` through `SDMA1_QUEUE6`, with the same pattern beginning for `SDMA1_QUEUE7`:

- Ring-buffer control and addressing: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect-buffer metadata: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue state and scheduling: `SKIP_CNTL`, `CONTEXT_STATUS`, `SCHEDULE_CNTL`, `PREEMPT`, `RB_PREEMPT`, `MINOR_PTR_UPDATE`, and queue reset/status references through global registers.
- Doorbell and polling state: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Context save area and mid-command state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`, `RB_AQL_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, and `MIDCMD_CNTL`.

## Control Flow

There is no local control flow. Runtime behavior is created only when driver code includes this header and uses these constants in register read, write, or read-modify-write helpers.

Typical external control flow is:

1. SDMA setup code selects the SDMA1 engine or one of its queues.
2. A register helper expands a register/field token into this header's `__SHIFT` and `_MASK` constants.
3. The helper packs or extracts a bitfield, then accesses the paired register address from another generated header.
4. Hardware behavior occurs in the SDMA engine: ring-buffer enablement, write-pointer polling, doorbell handling, IB execution, preemption, context switching, queue reset, AQL handling, fault/status reporting, or interrupt generation.

This chunk does not encode sequencing, polling loops, memory barriers, timeout policy, or read-only versus write-one-to-clear semantics. Those rules must come from consumer code or the hardware specification.

## State And Semantics

The state represented here is hardware register layout, not C storage. Most masks are 32-bit values with an `L` suffix; fields range from single-bit flags to full-register `0xFFFFFFFFL` data fields.

Important state categories visible in this chunk include:

- Engine control flags: trap enable, semaphore wait interrupts, data/fence byte swapping, mid-command preemption, TMZ mid-command preemption, page fault/null/retry interrupts, performance counter enable, world-switch, DRM restore, context-empty, frozen, IB-preempt, and RB-preempt interrupts.
- Engine liveness and fault state: idle/full/empty flags, command/MC/CE/SEM/INT stalls, active queue id, outstanding memory/TLBI/GCR work, XNACK fault/null/timeout status, queue enable status, write-pointer poll page exceptions, and FED ECC indicators.
- Queue execution state: ring-buffer enable/size/VMID/privacy, RPTR/WPTR offsets, IB enable/swap/VMID/privacy, context selected/idle/expired/exception/preempt-disable state, and write-pointer update failures.
- Notification and scheduling state: doorbell enable/capture/log/offset, process and local IDs, context quantum, global quantum, per-process quantum, watchdog timeout counts, queue status nibbles, and queue reset request bits.
- Address-bearing fields: ring buffer base, read-pointer writeback address, write-pointer poll address, context-save-area address, IB base, physical address, hole address, and GPU IOV violation address.
- AQL and mid-command state: AQL enable, packet size, packet step, mid-command preempt enable/data restore, overlap enable, minor pointer update, mid-command data words, data-valid, copy-mode, split-state, and allow-preempt controls.

Several repeated address fields have low-bit alignment encoded in the shift/mask pair, such as `ADDR__SHIFT` of `0x2` with `0xFFFFFFFCL` masks, or IB base low addresses shifted by `0x5` with `0xFFFFFFE0L`. Consumer code must preserve these alignment assumptions.

## Dependencies

This chunk depends on the surrounding generated header for the file guard, license, and preceding/following register definitions. It also depends on paired GC 11.0.3 address headers that define the register offsets or indices; this shift/mask file alone does not say where any `SDMA1_*` register is located.

Likely consumers are AMDGPU SDMA, queue, interrupt, reset, virtualization, and debug paths that use AMD register helpers such as `REG_SET`, `REG_GET`, `REG_SET_FIELD`, `REG_GET_FIELD`, or related token-pasting macros. The helper layer supplies the compile-time expansion from `SDMA1_QUEUE0_RB_CNTL` plus `RB_ENABLE` to this header's mask/shift constants.

The queue blocks are mechanically repeated, so code may compute queue register addresses from offsets while still using these per-queue field names. Any shared queue-management logic must keep the per-queue macro names, address aliases, and queue numbering aligned.

## Risks And Edge Cases

- The chunk begins mid-register. `SDMA0_QUEUE7_RB_AQL_CNTL__AQL_ENABLE__SHIFT` and `AQL_PACKET_SIZE__SHIFT`, plus the `//SDMA0_QUEUE7_RB_AQL_CNTL` marker, are outside this range.
- The chunk ends after `SDMA1_QUEUE7_CONTEXT_STATUS`; the remaining `SDMA1_QUEUE7` doorbell, schedule, AQL, preempt, and mid-command register fields continue in the next chunk.
- Manual edits to generated masks can silently damage hardware programming. There are no local assertions proving that a mask width matches its shift or that reserved masks are preserved.
- Several fields are privileged or security-sensitive by name, including VMID/privacy fields, TMZ status/control, GPU IOV violation logs, VF/VFID fields, physical address fields, page-fault controls, and context-save addresses. Misprogramming can affect isolation or fault reporting.
- Ring-buffer, IB, RPTR/WPTR, doorbell, and poll-address fields represent producer/consumer state shared with hardware and sometimes firmware. Incorrect alignment, stale write pointers, or wrong swap settings can hang queue execution.
- Preemption and mid-command state fields are split across global controls, per-queue controls, AQL controls, and mid-command data registers. Enabling preemption without matching restore/data state may leave hardware unable to resume a queue correctly.
- Reserved fields are explicitly masked in several registers. Consumer code should avoid setting reserved bits unless an external hardware sequence requires it.
- Status fields may be sticky, self-clearing, read-only, or write-one-to-clear, but this header does not encode access type. Consumers need register documentation or established driver sequences before writing diagnostic/status registers.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the full `SDMA0_QUEUE7_RB_AQL_CNTL` definition and for the earlier `SDMA0_QUEUE7` queue fields before line 2559.
- The next chunk is needed to complete `SDMA1_QUEUE7`; this range stops before its doorbell, CSA, schedule, AQL, preempt, minor-pointer, and mid-command data/control fields.
- The address-definition companion for `gc_11_0_3` is required to map these masks to MMIO or indirect register offsets.
- Runtime consumers are outside this chunk, so actual SDMA1 initialization, queue bring-up/tear-down, reset, page-fault handling, interrupt handling, and preemption sequencing cannot be proven here.
- The generator or authoritative ASIC register specification is not visible in this slice; field semantics beyond names, bit positions, and masks remain externally defined.
