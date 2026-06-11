## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU SDMA7 register bitfield header. It defines `#define` constants for register field shifts and masks, primarily for `SDMA7_RLC6_*` and `SDMA7_RLC7_*`, with the tail of `SDMA7_RLC5_MIDCMD_CNTL` visible at the start. The file ends with `#endif`, so this is the final portion of the header.

Important symbols are all macro constants following the pattern:

- `SDMA7_RLC<n>_<REGISTER>__<FIELD>__SHIFT`
- `SDMA7_RLC<n>_<REGISTER>__<FIELD>_MASK`

The visible register groups describe ring-buffer, indirect-buffer, doorbell, context, preemption, watermark, AQL, and mid-command state for RLC queues 6 and 7. Examples include `RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, `IB_CNTL`, `IB_BASE_LO/HI`, `CONTEXT_STATUS`, `DOORBELL`, `DOORBELL_OFFSET`, `CSA_ADDR_LO/HI`, `PREEMPT`, `RB_AQL_CNTL`, and `MIDCMD_DATA0..8`.

The RLC6 and RLC7 blocks are structurally identical in this chunk. They expose the same fields with queue-specific prefixes, suggesting duplicated hardware queue instances controlled through separate register addresses defined elsewhere. This header only provides field layout, not register offsets or accessors.

Dependencies are implicit: C/C++ driver code includes this header to construct or decode 32-bit MMIO register values using shifts and masks. It likely pairs with an address/header file for the same ASIC register namespace. No functions, structs, enums, or runtime logic are present.

Integration role: these macros are ABI/binary-tooling relevant because they encode hardware register layout. Driver code can use them to set enable bits, configure ring buffer sizes, VMIDs, writeback behavior, polling addresses, IB bases, doorbell offsets, AQL packet sizing, and preemption controls without hardcoding raw bit positions.

Risks and maintenance notes:

- Values must match the ASIC register specification exactly; an incorrect mask or shift can silently corrupt MMIO programming.
- Address-alignment fields are encoded through nonzero shifts and low-bit-clearing masks, for example `IB_BASE_LO__ADDR__SHIFT 0x5` with mask `0xFFFFFFE0L`, and several `*_ADDR_LO` fields using shift `0x2` with mask `0xFFFFFFFCL`.
- Several full-width fields use `0xFFFFFFFFL`; consumers should use unsigned-width-safe operations to avoid signedness surprises on unusual build configurations.
- The repeated RLC6/RLC7 layout is easy to mechanically compare, but manual edits would be error-prone.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans `0x00000070L` while its shift is `0x4`, so it is a multi-bit status field, not a single flag.

Study notes: read these macros as a hardware contract, not business logic. The main learning value is how AMDGPU separates register field metadata from driver code that performs MMIO reads/writes. Pay attention to paired low/high address fields, queue enable/control fields, and doorbell/write-pointer mechanisms, since those are central to SDMA command submission.
