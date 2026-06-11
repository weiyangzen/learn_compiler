## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial header chunk defining register bitfield `__SHIFT` and `_MASK` macros for AMD GC 9.4.3 graphics/compute hardware blocks. The visible content is data-only C preprocessor metadata: no functions, structs, includes, or executable logic. It starts mid-definition and ends mid-`TCP_UTCL1_CNTL2` field, so surrounding guards and earlier/later register definitions are not visible.

Important symbol groups:

- CP interrupt control/status for `CP_ME1_PIPE{0..3}`, `CP_ME2_PIPE{0..3}`, and `CPC_INT_*`: fields for query status, dequeue request, ECC, SUA violation, GPF, WRM timeout, privileged register, opcode error, timestamp, reserved-bit error, and generic interrupts. The same bit layout repeats across ME/pipe variants.
- CP queue/context controls: priority counters, pipe priorities, program counter starts, interrupt routine starts, context limits, IQ wait timers, VMID reset/preempt/status, PQ/RB status, CPC instruction cache base/control, MQD controls, doorbell controls, soft reset, and scheduler queue selection.
- CP ECC/EDC/error reporting: `*_UE_ERR_STATUS_*`, `*_CE_ERR_STATUS_*`, `CP_MEC*_F32_INT_DIS`, DSM/error-injection controls, and fatal uncorrectable error masks/flags.
- SPI scheduling/debug/resource controls: arbitration priorities/cycles, shader-stage debug enables, wave trap/stall controls, scratch address status, compute queue reset, per-CU resource reservation and enable masks, and compute wavefront context-save control.
- HQD/MQD queue descriptors: active/VMID/persistent state, queue and pipe priority, PQ/IB/EOP base addresses and pointers, doorbell control, dequeue/offload/semaphore/message controls, AQL dispatch/control, context-save state, GDS resource state, and HQD error bits.
- TCP/UTCL1/watchpoint controls: four TCP watch address/control slots, GATCL1 invalidation/force-miss/cache reduction controls, DSM controls, clock-gating controls, and partial UTCL1 control definitions.

Dependencies and integration role:

- These macros are intended to be consumed by AMDGPU kernel driver code that reads, writes, masks, or composes memory-mapped GPU register values.
- Register address names are not visible in this chunk; this file supplies field-level masks/shifts and likely pairs with generated register-offset headers for the same ASIC block.
- `addressBlock` comments segment generated definitions by hardware decode blocks such as `xcd0_gc_cppdec2`, `xcd0_gc_spipdec`, `xcd0_gc_cpphqddec`, and `xcd0_gc_tcpdec`.

Risks:

- High repetition means copy/generated consistency matters: a wrong bit position or mask silently corrupts hardware programming.
- Some mask names duplicate semantic suffixes, e.g. `CP_EDC_FUE_CNTL__CP_FUE_MASK_MASK`, because field name includes `MASK`; users must distinguish field names from macro suffixes.
- Several masks use full-width or high-bit constants with `L`; consumers should use unsigned-width-safe operations when combining values.
- The chunk is partial, so do not assume include guards, register addresses, or all fields for `TCP_UTCL1_CNTL2` are present from this view.

Study notes:

- Treat this as generated ABI/hardware contract data, not handwritten driver behavior.
- For any register write, pair a field’s `__SHIFT` with its `_MASK`; clear the mask before OR-ing shifted values.
- Repeated layouts across ME pipes and error-status blocks are useful for table-driven code, but this header exposes only flat preprocessor symbols.
