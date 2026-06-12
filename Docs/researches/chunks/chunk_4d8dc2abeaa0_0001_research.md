# Chunk Research: chunk_4d8dc2abeaa0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 1-2558

## Scope

This chunk is the opening slice of the generated GC 11.0.3 shift/mask header. It contains the AMD MIT-style license, opens the `_gc_11_0_3_SH_MASK_HEADER` include guard, and defines bitfield metadata for the `gc_sdma0_sdma0dec` address block.

The range is data-only C preprocessor content. It has no structs, enums, functions, inline helpers, or executable statements. The visible definitions cover SDMA0 top-level control/status/configuration fields, UTCL1/XNACK/invalidation/status fields, clock-gating and error-report fields, and repeated SDMA0 queue field layouts from queue 0 through the start of queue 7. The chunk ends in the middle of `SDMA0_QUEUE7_RB_AQL_CNTL`: only `AQL_ENABLE__SHIFT` and `AQL_PACKET_SIZE__SHIFT` are visible before line 2558.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants are the field companion to register-offset macros in `gc_11_0_3_offset.h`. Consumers pass the register and field names to helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` and `REG_GET_FIELD(value, REGISTER, FIELD)`, which depend on exact token names.
- Lines 1-2558 contain 2,119 `#define` directives: one include-guard macro, 1,060 `__SHIFT` field-position macros, and 1,058 `_MASK` field-mask macros. The shift/mask count is intentionally unbalanced because this chunk cuts through the `SDMA0_QUEUE7_RB_AQL_CNTL` field list before the corresponding masks.
- Top-level SDMA0 register families in this chunk include `SDMA0_DEC_START`, `F32_MISC_CNTL`, global timestamp words, `POWER_CNTL`, `CNTL`, `CHICKEN_BITS`, `GB_ADDR_CONFIG`, ring/IB fetch offsets, status registers, process quantum controls, watchdog, EDC counters, atomic preop controls, UTCL1 controls/statuses, relax-ordering LUT, physical address registers, global quantum, error logs, dummy registers, F32 counter, RLC clock-gating control, GPU IOV violation logs, AQL status, TLBI/GCR control, tiling/hash, interrupt status, hole address registers, clock-gating status, scratch RAM, timestamp, queue reset, CE control, and FED status.
- Queue-local register families are repeated for `SDMA0_QUEUE0` through `SDMA0_QUEUE6`, then partially for `SDMA0_QUEUE7`. Each complete visible queue block defines ring-buffer control/base/read-pointer/write-pointer fields, indirect-buffer control and base/size fields, skip count, context status, doorbell and doorbell-log fields, CSA address, schedule control, IB remaining/preempt fields, dummy register, write-pointer poll address, AQL control, minor pointer update, RB preempt, mid-command data registers, and mid-command control.
- Common field semantics are encoded by names rather than C types. Examples include enable bits (`RB_ENABLE`, `IB_ENABLE`, `AQL_ENABLE`), ring sizing and VMID fields (`RB_SIZE`, `RB_VMID`, `CMD_VMID`), address alignment fields (`ADDR` shifted by 2 or 5 with low-bit masks cleared), writeback/polling fields, status/idle/exception fields, preemption fields, and data payload fields with full `0xFFFFFFFFL` masks.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that alter later code generation through macro expansion.

The usual consuming flow is:

1. A GC 11.0.3 implementation includes `gc_11_0_3_offset.h` and `gc_11_0_3_sh_mask.h`.
2. Driver code computes register addresses using `reg...` offset macros and SOC15/amdgpu register access helpers.
3. Driver code builds or decodes register values with `REG_SET_FIELD`, `REG_GET_FIELD`, direct shifts, and direct masks from this header.
4. The resulting values are written to or read from SDMA, GCVM, RLC, IMU, and related hardware registers.

For the visible SDMA queue fields, the indirect control flow is queue setup and teardown: KFD/amdgpu v11 SDMA code constructs MQD fields such as `sdmax_rlcx_rb_cntl`, waits for `CONTEXT_STATUS.IDLE`, programs doorbells/read/write pointers/base addresses, toggles `MINOR_PTR_UPDATE`, and enables the ring via `RB_CNTL.RB_ENABLE`. This chunk does not execute that sequence, but its masks and shifts define how those register values are packed.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants describe hardware register state: SDMA engine enablement, interrupt enables, preemption modes, page fault/null/retry reporting, queue context status, doorbell capture/logging, read/write pointer locations, indirect-buffer state, AQL behavior, UTCL1 page/invalidation/XNACK state, clock-gating status, EDC counters, GPU IOV violation details, and RLC/FED error indicators.
- Address and offset fields encode alignment constraints. For example, many low address fields use `__SHIFT 0x2` with `0xFFFFFFFCL`, and IB base low fields use `__SHIFT 0x5` with `0xFFFFFFE0L`; consumers must pass already-compatible addresses or deliberately shift/truncate.
- Queue field definitions are structurally repeated, so consumers often use queue 0 field names plus per-queue register-offset arithmetic. That makes queue 0 field correctness important even when runtime code targets queues 1-7.
- Because masks use `L` suffix constants and include high-bit masks such as `0x80000000L`, type width and signedness assumptions remain part of the inherited Linux C macro contract.

## Dependencies

- Direct same-family companion header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h` supplies the `reg...` offsets that pair with these field masks/shifts.
- Direct GC 11.0.3 include users visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`.
- `gfx_v11_0_3.c` uses this header style with `REG_GET_FIELD` for RLC FED status fields, including SDMA FED error routing; those particular fields are outside this chunk, but the dependency pattern is the same.
- `gfxhub_v3_0_3.c` uses the same header with GCVM field masks/shifts for VM invalidation, L2 fault status printing, L1/L2 setup, and protection-fault control; most GCVM fields are outside this chunk, but the visible SDMA UTCL1 and queue definitions share the same generated API.
- `imu_v11_0_3.c` includes this header while programming GC 11.0.3 golden register values, including SDMA self-load control fields later in the full file.
- Versioned KFD/amdgpu v11 SDMA code such as `amdkfd/kfd_mqd_manager_v11.c` and `amdgpu/amdgpu_amdkfd_gfx_v11.c` uses matching `SDMA0_QUEUE0_*` field names to pack MQD state and program SDMA RLC queues. Those files may include shared/version wrapper headers rather than this exact file on every build path, but they are concrete consumers of the visible macro contract.
- Macro expansion depends on core AMDGPU helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, `SOC15_REG_OFFSET`, and `RREG32_SOC15` from the surrounding AMDGPU register-access infrastructure.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any single-bit error in a shift or mask can silently set, clear, or decode the wrong hardware field while preserving compilation.
- Shift and mask macros are normally paired per field. The only visible pair imbalance in this chunk is caused by the artificial line boundary at `SDMA0_QUEUE7_RB_AQL_CNTL`; the remaining shifts and masks are expected in the next chunk.
- Duplicate field layouts across queue instances are intentional. Manual edits must preserve queue-to-queue symmetry unless a hardware revision specifically documents an instance-specific difference.
- Address fields with low bits masked off are easy to misuse. Incorrect caller-side shifting can corrupt queue base pointers, read/write pointer writeback addresses, CSA addresses, or IB base addresses.
- High-impact fields in this chunk gate interrupts, preemption, page fault reporting, doorbells, ring enablement, VMID selection, and fault/status interpretation. A wrong definition can cause hangs, lost interrupts, invalid memory accesses, false idle detection, or failed queue preemption.
- Generated reserved fields, dummy registers, and chicken bits should not be normalized away. They preserve hardware ABI names and sometimes carry workaround or debug state used by downstream code.
- The include guard opens here and closes much later in the full 44,690-line file, so this line range is not a standalone complete header.
- Because this is a generated ASIC register header, hand changes are risky. Regeneration from the authoritative register database is safer than local patching unless the hardware correction is explicitly reviewed.

## Unresolved Cross-Chunk References

- The continuation after line 2558 contains the rest of `SDMA0_QUEUE7_RB_AQL_CNTL`, `SDMA0_QUEUE7` minor-pointer/RB-preempt/mid-command fields, later SDMA0 queue instances, SDMA1 and other GC block field definitions, and the final `#endif`.
- Offset definitions for all visible registers are outside this chunk in `gc_11_0_3_offset.h`; this chunk alone cannot identify MMIO addresses.
- Later chunks contain field definitions that the direct GC 11.0.3 users visibly reference, such as RLC FED, GCVM/GCMC, IMU, and SDMA self-load control fields.
- Runtime behavior for SDMA queue loading, MQD packing, VM setup, IMU golden programming, RAS/FED handling, and interrupt dispatch lives outside this generated header.
- The hardware generator source or register database that explains field ordering, reserved ranges, queue repetition, and any GC 11.0.3-specific deviations is not visible in this chunk.
