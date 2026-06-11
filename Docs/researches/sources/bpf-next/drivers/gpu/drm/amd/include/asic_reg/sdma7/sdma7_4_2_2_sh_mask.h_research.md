# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h/chunk-2f72ad7d6bfb-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h/chunk-2f72ad7d6bfb-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2f72ad7d6bfb-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h`

This chunk is a generated AMDGPU SDMA7 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for the `sdma7_sdma7dec` register block, allowing driver code to compose, extract, and test fields in 32-bit SDMA hardware registers without hard-coded bit math.

Important symbol families include public SDMA control/status registers (`SDMA7_CNTL`, `SDMA7_STATUS_REG`, `SDMA7_STATUS1_REG`, `SDMA7_STATUS2_REG`, `SDMA7_STATUS3_REG`), firmware/microcode access (`SDMA7_UCODE_ADDR`, `SDMA7_UCODE_DATA`, `SDMA7_UCODE_CHECKSUM`), VM/MMU and UTCL1 controls (`SDMA7_VM_*`, `SDMA7_UTCL1_*`), power/clock controls (`SDMA7_POWER_CNTL`, `SDMA7_CLK_CTRL`, `SDMA7_ULV_CNTL`), EDC/ECC counters, performance counters, GPU IOV violation logs, and queue/context register groups.

The queue/context definitions are highly repetitive across engines or queue classes: `GFX`, `PAGE`, and `RLC0` through at least `RLC5` in this chunk. Each group exposes ring buffer control/base/read/write pointer fields, IB control/base/size fields, doorbell state, context status, CSA address, preemption, AQL controls, minor pointer update, and mid-command save/restore data. This repetition is important because shared driver logic may parameterize over queue instances while using per-instance register names.

Dependencies are purely preprocessor-level. The file has a normal include guard and no C functions, structs, includes, or runtime code. It is intended to be consumed by AMDGPU register access code together with matching address-offset headers and helper macros elsewhere in the driver tree. The `L` suffix on masks makes these long integer constants; users should still be careful with signedness and promotion in wider arithmetic.

Integration role is ABI/binary-tooling relevant: these masks encode the hardware programming interface for SDMA7. Incorrect values would directly affect MMIO register programming, firmware loading, queue setup, VM invalidation/XNACK handling, interrupt enablement, power management, and diagnostics. The `*_REG_TYPE*` and `*_PUB_REG_TYPE*` masks appear to classify accessible context/public registers, likely for context save/restore, virtualization, or access filtering.

Risks: this is generated, dense, and easy to misuse manually. Several fields are reserved but still given masks; driver code should avoid setting reserved bits unless hardware documentation requires it. Address fields often have alignment-implied shifts and masks, such as `ADDR` or `OFFSET` starting at bit 2 or 5, so callers must not pass raw byte addresses without matching the expected encoding. Many status fields are multi-bit despite status-like names, for example exception or vector fields, so boolean tests should use masks carefully. The chunk ends mid-token after `//SDM`, so later definitions and the closing include guard are not visible here.

Study notes: treat this file as a register schema, not logic. When reading SDMA driver code, map writes like `REG_SET_FIELD` or bitwise updates back to these macros to understand which hardware behavior is being changed. Pay special attention to ring buffer setup (`RB_*`), IB setup (`IB_*`), doorbells, VM/UTCL1 invalidation, and preemption fields, because those are the core execution path for SDMA queues.

### Chunk 2: `chunk-2f72ad7d6bfb-00002-of-00002`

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
