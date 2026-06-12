# Chunk Research: chunk_adcafce1767a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 12379-14864

## Scope

This chunk is a generated AMD GC 11.5.0 register mask/shift header slice. It contains preprocessor constants only; there are no C functions, structs, storage definitions, or local executable paths. The visible API is the set of `#define` names used by AMDGPU register helpers to pack or extract bit fields from CP, CPC, MEC, SPI, HPD/HQD, TCP, and GDS registers.

The range begins with the tail of the earlier CP ECC area: `CP_ECC_FIRSTOCCURRENCE_RING1__OBSOLETE_MASK` is visible at the first line while its paired shift and comment are immediately before the chunk. It ends inside the `GDS_OA_VMID4` register block, after the `MASK__SHIFT` and `UNUSED__SHIFT` defines but before that block's mask defines, which continue in the next chunk.

## APIs And Data Defined

- Defines 2,159 macros: 1,080 `__SHIFT` macros and 1,079 `_MASK` macros. The one-count imbalance is caused by the chunk boundary splitting `GDS_OA_VMID4`.
- Uses 319 generated comment headers, mostly register names plus address block markers for `gc_spipdec`, `gc_cpphqddec`, `gc_tcpdec`, and `gc_gdspdec`.
- Provides CP/CPC debug, queue polling, interrupt enable/status, priority, context, VMID reset/preempt/status, suspend/resume, DDID, queue status, ring-buffer, DMA watchpoint, doorbell, timestamp, SDMA, UTCL1, soft-reset, and busy-hysteresis field macros.
- Provides repeated `CP_ME1_PIPE[0-3]` and `CP_ME2_PIPE[0-3]` interrupt control/status masks for query, dequeue, ECC, SUA, GPF, WRM timeout, privileged register, opcode, timestamp, reserved-bit, and generic interrupt bits.
- Provides MEC interrupt-disable masks for `CP_MEC1_F32_INT_DIS` and `CP_MEC2_F32_INT_DIS`, covering EDC, privilege, reserved-bit, wave restore, SUA, IQ timer, GPF, queue-message, and fatal EDC interrupt sources.
- Defines graphics queue/HQD register fields under `CP_GFX_*`, including MQD base/control, HQD active/VMID/priority/quantum/base/rptr/wptr/dequeue/mapped/queue manager/IQ timer/HQ status/control, graphics HPD status/control, OSPRE fence addresses/data, and `CP_HQD_GFX_*`.
- Defines compute HPD/HQD fields in `gc_cpphqddec`, including UTCL1 error reporting, MQD base/control, HQD active/VMID/persistent state, pipe and queue priority, quantum, PQ/IB/EOP base and pointer registers, doorbell control, queue control, dequeue/offload/semaphore/message/atomic controls, HQ scheduler/status/control words, context-save/suspend state, GDS resource state, AQL control, DDID counters, and dequeue status.
- Defines SPI arbitration and scheduling controls in `gc_spipdec`, including `SPI_ARB_PRIORITY`, arbitration cycles, WCL pipe percentages for GFX/HP3D/CS0-CS7, user accumulation VMID control, graphics debug per-VMID control, queue reset, and wavefront context save.
- Defines TCP watchpoint registers in `gc_tcpdec` for watch slots 0-3, each with high/low address and control fields.
- Defines GDS VMID allocation fields in `gc_gdspdec`: `GDS_VMID0_BASE/SIZE` through `GDS_VMID15_BASE/SIZE`, `GDS_GWS_VMID0` through `GDS_GWS_VMID15`, and the start of `GDS_OA_VMID0` through `GDS_OA_VMID4`.

## Control Flow

There is no direct control flow. At runtime, other AMDGPU/KFD/MES code includes this generated header and uses these constants with register access helpers such as read-modify-write field setters, raw MMIO reads/writes, and SOC15 register offset macros.

The implicit hardware programming flow is:

- Driver code selects GC 11.5.0 register offsets and masks for the detected ASIC.
- Queue setup code programs MQD/HQD/PQ/IB/EOP base addresses, priorities, quantum, VMID, doorbells, scheduler state, and active bits.
- Interrupt and error handling paths enable or inspect CP/CPC/MEC/HQD interrupt, EDC, GPF, SUA, opcode, UTCL1, and dequeue status bits.
- Suspend, preemption, context-save, and restore paths use the CP/CPC/HQD suspend and context-save fields.
- Debug or diagnostic paths program DMA/TCP watchpoints, SPI debug/per-VMID settings, timestamps, busy hysteresis, and queue/HQD status reads.
- GDS allocation paths use VMID base/size, GWS, and OA masks to partition global data share resources across VMIDs.

## State And Data Effects

- The chunk declares no C state and has no side effects by itself.
- The constants indirectly affect MMIO hardware state when used by consumers. A wrong shift or mask can silently target the wrong bit field while still compiling.
- Several fields represent enable/status pairs or state-machine controls: interrupt enable/status bits, dequeue request/status bits, HQD active/mapped/idle bits, doorbell hit/enable bits, suspend/resume bits, EOP fetcher control, and UTCL1 error reporting.
- Address fields are split across low/high registers with alignment encoded by shifts and masks, for example MQD, PQ, IB, EOP, context-save, DDID, DMA watch, TCP watch, and fence address fields. Consumers must pair low and high halves from the same logical register family.
- Repeated instance families are part of the API contract. `CP_ME1_PIPE0_INT_CNTL` through `CP_ME2_PIPE3_INT_STATUS`, watch slots 0-3, VMIDs 0-15, and CS pipe percentages 0-7 have parallel layouts but distinct target registers.
- Full-width `0xFFFFFFFFL` masks are common for control, status, pointer, scheduler, and data registers; callers must avoid signed-width assumptions when composing or testing these values.

## Dependencies

- Depends on companion GC 11.5.0 offset/default headers for the actual register addresses and reset defaults. This file only defines bit positions and masks.
- Depends on AMDGPU register helper macros and SOC15/KFD/MES code that consume the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Depends on hardware register metadata used to generate the file; legal enum values, access modes, write-one-clear semantics, and reset behavior are not described in this chunk.
- Cross-file consumers visible elsewhere in the AMDGPU tree include KFD and MES queue-management code that reads/writes `regCP_HQD_ACTIVE` and uses `CP_HQD_ACTIVE__ACTIVE_MASK` or `REG_SET_FIELD(..., CP_HQD_ACTIVE, ACTIVE, ...)`.
- Comparable older GC headers show many of the same CP/HQD/GDS macro families, but GC 11.5.0 field layouts should be treated as ASIC-specific and not inferred from earlier generations without checking the matching generated file.

## Risks And Invariants

- Manual edits are high risk because this is generated hardware ABI data. A typo in a mask, shift, or register prefix can produce valid C that misprograms GPU queues or error handling.
- Each complete field should have both a `__SHIFT` and `_MASK` macro. The visible imbalance is a chunk artifact at `GDS_OA_VMID4`, not necessarily a source-file defect.
- Control/status fields with names such as `ACTIVE`, `MAPPED`, `DEQUEUE`, `SUSPEND`, `RESUME`, `PREEMPT`, `HALT_FETCHER`, `INT_ENABLE`, `INT_STATUS`, `ERROR`, `BUSY`, `IDLE`, and `DOORBELL` are behaviorally sensitive and may affect running queues.
- Queue base, pointer, and report-address masks encode alignment requirements. Using unshifted byte addresses or mixing low/high halves can corrupt queue fetch, read-pointer reporting, EOP handling, or context-save state.
- VMID and GDS resource fields affect isolation and resource ownership. Incorrect masks around `VMID`, `GWS_SIZE`, `GWS_PNTR`, `OA_REQUIRED`, `OA_ACQUIRED`, and GDS per-VMID base/size could cross VMID boundaries.
- Repeated generated blocks must remain internally synchronized unless the hardware database intentionally differs. Copying a field from ME1 to ME2, watch slot 0 to slot 3, or VMID0 to VMID15 without checking names can target the wrong register.

## Unresolved Cross-Chunk References

- Lines before 12379 contain the start of `CP_ECC_FIRSTOCCURRENCE_RING1`; this chunk only includes its trailing `OBSOLETE_MASK`.
- Lines after 14864 contain the rest of `GDS_OA_VMID4` and later GDS OA VMID definitions, so this chunk alone cannot prove that the `GDS_OA_VMID4` shift macros have matching masks.
- Companion offset and default macros for all registers named here are outside this chunk.
- Driver code that sequences queue setup, interrupt handling, context save/restore, GDS allocation, and watchpoint programming is outside this generated header.
- Legal values for scheduler type, dequeue request/status, interrupt type, cache policy, quantum scale/duration, doorbell mode/source, offload modes, SPI arbitration values, and GDS resource encodings are not defined here.
