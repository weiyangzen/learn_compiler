# Chunk Research: chunk_10f41f78b243_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final slice of the generated SDMA5 4.2.2 shift/mask header. It contains C preprocessor constants for SDMA5 RLC queue bitfields and closes the `_sdma5_4_2_2_SH_MASK_HEADER` include guard at line 2956.

The range is data-only preprocessor content. It starts inside the `SDMA5_RLC5_MIDCMD_CNTL` block, then defines complete shift/mask groups for `SDMA5_RLC6_*` and `SDMA5_RLC7_*`. It contains no functions, structs, enums, inline helpers, executable statements, or direct MMIO access.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `SDMA5_RLC6_RB_CNTL__RB_ENABLE__SHIFT` and `SDMA5_RLC6_RB_CNTL__RB_ENABLE_MASK`.
- `__SHIFT` macros define bit positions used to construct or extract fields. `*_MASK` macros define the matching bit masks.
- The opening lines complete the `SDMA5_RLC5_MIDCMD_CNTL` field definitions: `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- The `SDMA5_RLC6_*` and `SDMA5_RLC7_*` blocks are structurally identical per-queue definitions for ring buffer, indirect buffer, context status, doorbell, watermark, context-save-area, preemption, AQL, minor pointer update, and mid-command state registers.

Major register field families in this chunk:

- Ring buffer control and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Write-pointer polling: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`, including enable, swap, F32 polling, frequency, and idle-poll-count fields.
- Indirect buffer execution state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue scheduling and state: `SKIP_CNTL`, `CONTEXT_STATUS`, `STATUS`, `WATERMARK`, `PREEMPT`, `MINOR_PTR_UPDATE`, and `DUMMY_REG`.
- Doorbell programming and diagnostics: `DOORBELL`, `DOORBELL_LOG`, and `DOORBELL_OFFSET`.
- Queue memory and packet mode: `CSA_ADDR_LO`, `CSA_ADDR_HI`, and `RB_AQL_CNTL`.
- Mid-command save/restore state: `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

Notable field contracts:

- `RB_CNTL` encodes enable, size, byte-swap, read-pointer writeback, privilege, and VMID fields. `RB_VMID` uses mask `0x0F000000L`.
- 64-bit addresses and pointers are split into low/high registers. Several low registers reserve alignment bits, for example `RB_RPTR_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`, `DOORBELL_OFFSET__OFFSET_MASK 0x0FFFFFFCL`, `CSA_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`, and `IB_BASE_LO__ADDR_MASK 0xFFFFFFE0L`.
- `CONTEXT_STATUS` exposes selected, idle, expired, exception, context-switch, preempted, and preempt-disable bits. `EXCEPTION` is a multi-bit field with mask `0x00000070L`.
- `DOORBELL` has enable at bit 28 and captured at bit 30.
- `MIDCMD_DATA*` registers are full 32-bit data words; `MIDCMD_CNTL` has validity, copy mode, split state, and allow-preempt controls.

## Control Flow

There is no runtime control flow inside this chunk. The macros affect control flow indirectly when included by AMDGPU SDMA code and used by register access helpers such as `REG_SET_FIELD`, `RREG32`, `WREG32`, and SoC register-offset macros.

The visible consuming pattern in `amdgpu_amdkfd_arcturus.c` computes an SDMA RLC queue register offset from `engine_id` and `queue_id`, then programs or reads RLC registers using the RLC0 offsets and masks as a strided template. For example, the KFD SDMA load path disables `RB_ENABLE`, polls `CONTEXT_STATUS.IDLE`, programs doorbell and ring pointer/base registers, then sets `RB_ENABLE` again. The dump path walks the same register ranges through `MIDCMD_CNTL`.

For SDMA5 specifically, `amdgpu_amdkfd_arcturus.c` includes this header and the matching offset header, while `sdma_v4_0.c` includes it for SDMA instance support and golden-register setup. The exact `RLC6` and `RLC7` mask names in this chunk are generated per-queue names; visible hand-written code often uses queue-strided RLC0 names rather than directly spelling every RLC6/RLC7 macro.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data for encoding and decoding 32-bit SDMA queue register values.
- Hardware state reached by consumers includes queue enablement, ring size and base address, read/write pointers, pointer writeback address, indirect-buffer execution state, doorbell behavior, VMID/privilege fields, AQL mode, context-save area address, preemption state, and mid-command context state.
- The `RLC6` and `RLC7` groups represent queue-local state for SDMA5 queues 6 and 7. Runtime code can reach those queues either through explicit `mmSDMA5_RLC6_*`/`mmSDMA5_RLC7_*` offset macros from the companion offset header or through queue-stride arithmetic based on `queue_id`.
- Field masks are part of the ABI-like hardware contract. Incorrect masks can preserve compilation while causing writes to reserved bits, dropping high address bits, failing to enable a queue, or misreading queue-idle/preemption status.

## Dependencies

- Companion offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_offset.h` defines the `mmSDMA5_RLC6_*` and `mmSDMA5_RLC7_*` register offsets paired with the field masks in this chunk.
- SDMA5 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, which includes all SDMA0-SDMA7 4.2.2 offset and mask headers and computes per-engine/per-queue RLC offsets.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` also includes this header and maps SDMA instance 5 through `adev->reg_offset[SDMA5_HWIP][0][1]`.
- Register access and bitfield manipulation rely on AMDGPU infrastructure macros and helpers such as `SOC15_REG_OFFSET`, `SOC15_REG_GOLDEN_VALUE`, `REG_SET_FIELD`, `RREG32`, and `WREG32`.
- Semantic consistency depends on neighboring generated headers for `sdma0` through `sdma7` and earlier chunks of this file. The same RLC queue layout appears repeatedly across SDMA engines and queue numbers.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently corrupt SDMA queue programming while leaving all C code syntactically valid.
- The paired shift/mask names must stay exact. Token-pasting macros and human-written field helpers depend on the register block name, field name, and `__SHIFT`/`_MASK` suffix conventions.
- RLC6 and RLC7 layouts must remain identical unless the hardware register map explicitly diverges. Copy/paste or generation errors between the two queue blocks would be hard to detect at compile time.
- Alignment masks matter for address fields. Low-bit reservations in `IB_BASE_LO`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_LO`, `CSA_ADDR_LO`, and `DOORBELL_OFFSET` imply hardware alignment requirements that consumers must honor.
- Full-width masks such as `0xFFFFFFFFL` are used for raw pointer/data registers. Treating these as signed values or narrowing them in downstream code would be unsafe.
- `CONTEXT_STATUS__IDLE_MASK` and `RB_CNTL__RB_ENABLE_MASK` are used by queue load/destroy flows to decide when it is safe to reprogram queue state. Wrong values can lead to timeout, premature reuse, or stuck queue handling.
- This chunk closes the header include guard. Any merged report must account for the previous chunks opening the guard and defining the public/global SDMA5 and RLC0-RLC5 field groups.

## Unresolved Cross-Chunk References

- Lines before 2571 contain the license, include guard opening, global SDMA5 field masks, GFX/PAGE queue fields, and RLC0-RLC5 queue blocks. This chunk begins mid-`SDMA5_RLC5_MIDCMD_CNTL`, so the associated `SDMA5_RLC5_MIDCMD_DATA*` definitions are outside the range.
- The matching `sdma5_4_2_2_offset.h` register addresses are outside this source file. This chunk only describes field positions inside registers, not their MMIO offsets.
- The runtime queue-stride assumptions used by `amdgpu_amdkfd_arcturus.c` are outside this header. This chunk shows generated per-queue masks, but not the code that chooses queue 6 or queue 7.
- Hardware reset values, reserved-bit requirements, and the authoritative generator database are not visible here.
- Other SDMA engine headers (`sdma0` through `sdma7`) provide parallel generated maps. Cross-engine consistency can be inferred but not fully proven from this chunk alone.
