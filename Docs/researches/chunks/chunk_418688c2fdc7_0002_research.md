# Chunk Research: chunk_418688c2fdc7_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final segment of a generated AMD SDMA2 4.2.2 register shift/mask header. It contains preprocessor constants only: 300 `#define` entries, split evenly between 150 `__SHIFT` constants and 150 `_MASK` constants. There are no functions, structs, enums, executable statements, initialization paths, or runtime side effects in this line range.

The visible range starts by completing `SDMA2_RLC5_MIDCMD_CNTL` from the previous queue block, then defines the full `SDMA2_RLC6_*` and `SDMA2_RLC7_*` RLC queue bitfield namespaces, and ends with the file's closing `#endif`.

## APIs And Exported Surface

The exported API is a generated macro namespace for packing and extracting fields in SDMA2 RLC queue registers:

- `SDMA2_RLCn_REGISTER__FIELD__SHIFT` gives the field bit offset.
- `SDMA2_RLCn_REGISTER__FIELD_MASK` gives the field mask value.

The chunk exposes complete field definitions for SDMA2 RLC queue 6 and queue 7. Both queue blocks have the same visible register-field layout:

- Ring-buffer setup and pointer registers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Write-pointer polling controls: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer controls and state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue/context state registers: `SKIP_CNTL`, `CONTEXT_STATUS`, `STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`, `DUMMY_REG`, and `WATERMARK`.
- Doorbell and context-save addressing: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `CSA_ADDR_HI`.
- AQL and mid-command state: `RB_AQL_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.

The first eight lines complete the previous `SDMA2_RLC5_MIDCMD_CNTL` register by defining `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shifts and masks. That register's comment and earlier RLC5 data registers are outside the chunk.

## Control Flow

There is no C control flow in this chunk. The only ordering is declarative and mirrors the hardware register layout:

1. Complete the tail of `SDMA2_RLC5_MIDCMD_CNTL`.
2. Define the full `SDMA2_RLC6_*` field-mask block.
3. Define the full `SDMA2_RLC7_*` field-mask block.
4. Close the include guard with `#endif`.

Runtime behavior is supplied by AMDGPU/KFD code that includes this header and uses these constants with MMIO read/write helpers, register-offset macros, and queue-management logic.

## State And Data Model

This chunk models SDMA RLC hardware queue state indirectly. It does not allocate or mutate software state.

Important hardware state described by the fields includes:

- Ring-buffer enablement and identity: `RB_ENABLE`, `RB_SIZE`, `RB_PRIV`, and `RB_VMID`.
- Endianness/swapping and writeback policy: `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, and `RPTR_WRITEBACK_TIMER`.
- Ring and indirect-buffer pointers/addresses: low and high halves of base, read pointer, write pointer, writeback, polling, CSA, and IB addresses.
- Doorbell state: queue doorbell enable/captured bits, doorbell offset, logged doorbell data, and backend error indication.
- Execution/context status: selected, idle, expired, exception, context-switch ability/readiness, preempted, and preempt-disable fields.
- Queue progress and scheduling controls: skip count, remaining IB size, preempt request, watermark read/write outstanding counts, AQL packet sizing, packet step, and minor pointer update enablement.
- Mid-command snapshot fields: full-width `MIDCMD_DATA0` through `MIDCMD_DATA8` payload registers plus `MIDCMD_CNTL` validity, copy mode, split state, and preemption permission.

Most address fields expose alignment constraints through low-bit shifts and masks. Examples include `RB_RPTR_ADDR_LO`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `RB_WPTR_POLL_ADDR_LO` using shift `0x2` with masks ending in `...FFFC`, while `IB_BASE_LO` uses shift `0x5` and mask `0xFFFFFFE0`.

## Dependencies

- The chunk depends on the C preprocessor and the include guard opened earlier in `sdma2_4_2_2_sh_mask.h`; this range only contains the closing `#endif`.
- These shift/mask constants are paired with register-address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_offset.h`. In that sibling file, the visible RLC6 addresses run from `mmSDMA2_RLC6_RB_CNTL` at `0x0340` through `mmSDMA2_RLC6_MIDCMD_CNTL` at `0x0389`, and RLC7 from `mmSDMA2_RLC7_RB_CNTL` at `0x0398` through `mmSDMA2_RLC7_MIDCMD_CNTL` at `0x03e1`.
- In-tree include users include AMDGPU SDMA/KFD paths such as `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`.
- `amdgpu_amdkfd_arcturus.c` computes per-engine/per-queue SDMA RLC register offsets from the `mmSDMA*_RLC0_RB_CNTL` base and queue stride; these macros provide field meanings once the address is selected.
- The semantic access rules for each register field come from SDMA hardware documentation and the driver call sites. This header encodes bit layout, not read-only/write-one-to-clear/reset-default ownership rules.

## Risks And Review Notes

- This is generated hardware contract data. Manual changes to a shift or mask can compile cleanly while causing incorrect MMIO programming.
- The chunk starts mid-register at `SDMA2_RLC5_MIDCMD_CNTL`; any standalone analysis must avoid treating the RLC5 queue block as complete here.
- `SDMA2_RLC6_*` and `SDMA2_RLC7_*` are mechanically duplicated. Pattern similarity helps auditing, but a prefix or mask drift between queues would be easy to miss in review.
- Several fields are operationally sensitive: enabling ring buffers, doorbells, write-pointer polling, AQL, IB preemption, and context-save addresses can affect live queue execution.
- Address and pointer fields encode alignment in masks rather than type constraints. Call sites must preserve required alignment before shifting or masking values into registers.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with the `L` suffix rely on consumers using appropriate unsigned 32-bit register values; signed promotion assumptions would be risky.
- Some status-like names and control-like names share the same macro style. The header does not distinguish safe read-only status from fields that trigger hardware actions when written.
- Compared with nearby SDMA generations visible elsewhere in the tree, this 4.2.2 chunk exposes only `MIDCMD_DATA0` through `MIDCMD_DATA8` and a smaller `RB_AQL_CNTL` field set. Cross-generation reuse must not assume newer SDMA masks or extra mid-command data registers exist here.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `//SDMA2_RLC5_MIDCMD_CNTL` comment and surrounding `SDMA2_RLC5_*` queue definitions before the visible tail at lines 2571-2578.
- Earlier chunks in this file define `SDMA2_RLC0_*` through most of `SDMA2_RLC5_*`, plus the include guard opening and file-level context.
- The matching register-address definitions are outside this source file in `sdma2_4_2_2_offset.h`.
- Runtime readers/writers, queue setup sequencing, and register access semantics live in AMDGPU/KFD source files outside this generated mask header.
