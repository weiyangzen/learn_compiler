## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.0.3 SDMA hardware. It provides `#define` constants for register field shifts and masks, mostly for `SDMA1` plus the tail of `SDMA0_QUEUE7`. There is no executable logic; consumers use these symbols to compose, update, or decode MMIO register values.

Important symbol families visible here:

- `SDMA1_CNTL`, `SDMA1_CNTL1`, `SDMA1_POWER_CNTL`, `SDMA1_FREEZE`: global SDMA1 control, interrupt enables, preemption, polling, low-power, and freeze/preempt state bits.
- `SDMA1_STATUS*_REG`: hardware idle, queue, exception, outstanding request, interrupt, and command status fields.
- `SDMA1_UTCL1_*`: UTCL1 page, invalidation, read/write status, timeout, watermark, and XNACK fault fields.
- `SDMA1_QUEUE_STATUS0`, `SDMA1_QUEUE_RESET_REQ`, `SDMA1_STATUS5_REG`: queue-wide enable/status/reset/page-exception tracking for queues 0-7.
- `SDMA1_QUEUE{0..7}_*`: repeated per-queue ring buffer, indirect buffer, doorbell, CSA, scheduling, AQL, preemption, and mid-command save/restore fields.
- `*_BASE`, `*_BASE_HI`, `*_RPTR`, `*_WPTR`, `*_ADDR_LO/HI`: address/pointer register fields, with visible alignment constraints encoded by shifts/masks, e.g. low address fields often shift by `0x2` or `0x5`.
- `*_AQL_CNTL`: AQL enable, packet size, packet step, mid-command preemption, restore, and overlap bits.
- `*_MIDCMD_DATA0..10` and `*_MIDCMD_CNTL`: full-width mid-command state payload fields plus validity/copy/split/preempt control.
- `SDMA1_EDC_*`, `SDMA1_FED_STATUS`: error detection/correction status, counters, and clear bits.
- `SDMA1_GPU_IOV_VIOLATION_LOG*`: SR-IOV/IOV violation status and initiator metadata fields.

Dependencies are purely preprocessor-level. This header depends on C consumers interpreting `*_SHIFT` and `*_MASK` consistently with AMD register access helpers elsewhere. The masks are 32-bit-style constants with `L` suffixes, including high-bit masks such as `0x80000000L`; users must avoid signedness surprises when combining or comparing these values.

Integration role: this file is ABI/binary-tooling relevant because it codifies hardware register layout. Driver code can use these definitions to safely set individual fields without hard-coded bit positions. Debug tools, register dumps, firmware interaction code, and queue management paths may also rely on these names matching the hardware specification.

Risks and caveats:

- The chunk starts mid-definition and ends truncated at `#define SDMA1_QUEUE7`, so the complete file context, include guards, and remaining Queue7 fields are not visible.
- The repeated queue blocks are mechanically similar but not perfectly identical: for example `SDMA1_QUEUE0_CONTEXT_STATUS` includes `USE_IB`, while queue 1+ blocks shown do not expose that field in the same visible definition set.
- Reserved masks are present and should not be casually written unless the hardware programming guide requires it.
- Address and pointer fields encode alignment in their masks; using unshifted raw addresses without respecting `*_SHIFT`/`*_MASK` can silently drop low bits.
- These constants describe layout only; valid sequencing for freeze, preempt, reset, doorbell, or UTCL1 invalidation is not visible in this chunk.

Study notes: read this as a register map, not normal hand-written logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values should be shifted into position and masked before writing, while reads should be masked then shifted down. The queue sections are the main structural motif: each SDMA1 queue has ring buffer setup, IB setup, context status, doorbell, schedule, AQL, and mid-command state registers.
