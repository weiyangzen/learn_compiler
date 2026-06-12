# Chunk Research: chunk_73ff8dcb8573_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the opening slice of the generated AMD SDMA1 4.2.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_sdma1_4_2_2_SH_MASK_HEADER` include guard, and defines bitfield `__SHIFT` and `_MASK` constants for the `sdma1_sdma1dec` address block.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover global SDMA1 registers, public/context register type bitmaps, MMHUB/VM/UTCL1 controls, status and error reporting, performance counters, virtualization/IOV fields, the GFX and PAGE queue register groups, and RLC queue groups from RLC0 through most of RLC5. The chunk ends on the `//SDMA1_RLC5_MIDCMD_CNTL` marker; the fields for that register begin after this requested range.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named `SDMA1_<REGISTER>__<FIELD>__SHIFT` and `SDMA1_<REGISTER>__<FIELD>_MASK`.
- There are 2,123 visible `#define` lines in this range, including the include guard. Most non-guard defines come in field pairs: a bit shift and the corresponding bit mask.
- Single-field registers expose full-register values, for example `SDMA1_UCODE_DATA__VALUE_MASK`, `SDMA1_PROGRAM__STREAM_MASK`, mid-command data register masks, dummy register masks, and performance counter result masks.
- Multi-field control registers expose packed bit layout for SDMA behavior, including `SDMA1_CNTL`, `SDMA1_CHICKEN_BITS`, `SDMA1_CLK_CTRL`, `SDMA1_POWER_CNTL`, `SDMA1_FREEZE`, `SDMA1_F32_CNTL`, and phase quantum registers.
- Register type bitmaps such as `SDMA1_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA1_PUB_REG_TYPE0` through `TYPE3` define one-bit membership maps for context/public register save, restore, or access classification.
- VM and virtualization fields cover `SDMA1_VM_CNTL`, `SDMA1_VM_CTX_LO/HI`, `SDMA1_VM_CTX_CNTL`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VIRT_RESET_REQ`, `SDMA1_VF_ENABLE`, and GPU IOV violation logs.
- UTCL1 fields cover read/write status FIFOs, page fault/null status, invalidation controls, XNACK address/vector reporting, timeout limits, page request attributes, and watermarks.
- Queue families are repeated with near-identical field layout for `GFX`, `PAGE`, and `RLC0` through `RLC5`: ring buffer control/base/read/write pointers, write-pointer polling, indirect buffer control/base/size, skip count, context status, doorbell, watermark, CSA addresses, preempt, AQL, minor pointer update, mid-command data, and mid-command control.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by C code that reads, writes, masks, and updates MMIO registers.

The typical consuming flow is:

1. A source file includes the matching SDMA1 offset header and this shift/mask header.
2. Code computes an MMIO address from `mmSDMA1_*` offset macros, often through `SOC15_REG_OFFSET(...)` or a queue-specific base calculation.
3. Read/modify/write helpers combine a register value with these `_MASK` and `__SHIFT` constants to extract or update fields.
4. Golden register tables and queue setup paths use the masks to preserve reserved bits while programming control fields.

For Arcturus-specific KFD code, `amdgpu_amdkfd_arcturus.c` includes `sdma1/sdma1_4_2_2_offset.h` and this header. It uses SDMA1 RLC offsets to derive per-engine/per-queue register bases; field masks from this generated family govern ring enablement, polling, preemption, and queue state programming in nearby SDMA paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe hardware register layout and therefore affect state indirectly through consumers.
- Affected hardware state includes SDMA microcode access, VM context selection, virtual function reset/enabling, SDMA power and clock behavior, ring/IB enablement, doorbell capture/enabling, write pointer polling, AQL mode, preemption and freeze state, context status, UTCL1 translation/cache behavior, XNACK reporting, EDC/ECC status, performance counting, and GPU IOV violation reporting.
- Queue-state layouts are repeated across GFX, PAGE, and RLC queues. Consumers can use a common programming model only because the masks and shifts stay aligned across those repeated register groups.
- Reserved masks are part of the contract. They identify bits that should generally be preserved or ignored unless the hardware specification says otherwise.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_offset.h`; it supplies `mmSDMA1_*` register offsets corresponding to these field layouts.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c` includes this header together with the SDMA0-SDMA7 4.2.2 generated headers for Arcturus SDMA queue handling.
- Broader SDMA setup code, including `sdma_v4_0.c`, uses SDMA1 register names in golden-setting tables and queue/control paths. Matching shift/mask definitions are needed when those paths update individual fields rather than raw register values.
- Register access depends on AMDGPU MMIO helpers and SOC15 address macros such as `SOC15_REG_OFFSET`, `RREG32`, `WREG32`, and generated `SOC15_REG_GOLDEN_VALUE` table entries.
- Neighbor generated headers for `sdma0`, `sdma2`, ..., `sdma7` define equivalent fields for other SDMA engines. The queue layout symmetry across engines is assumed by shared SDMA and KFD code.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing a mask or shift can silently corrupt unrelated bits in a hardware register.
- Masks and shifts must remain paired for each field. A correct mask with an incorrect shift, or vice versa, can pass compilation but write the wrong packed value.
- Many fields occupy high bits, including `0x80000000L`. Consumers must use unsigned-width arithmetic or otherwise avoid signed overflow and sign-extension surprises.
- Repeated GFX/PAGE/RLC queue blocks intentionally share field layouts. Mechanical edits must not accidentally rename one queue instance or copy a field from another SDMA engine prefix.
- Reserved fields are explicitly present in several register bitmaps. A tool that treats `RESERVED` definitions as dead code could remove masks that are useful for preserve/ignore logic or documentation.
- The include guard opens in this chunk but closes after line 2570. This requested range is not a standalone compilable header.
- The chunk boundary is mid-register-group: `SDMA1_RLC5_MIDCMD_CNTL` is named at line 2570, but its actual field definitions are outside the range.

## Unresolved Cross-Chunk References

- Lines after 2570 define the `SDMA1_RLC5_MIDCMD_CNTL` fields, continue with RLC6/RLC7 queue blocks, and close the include guard.
- The matching SDMA1 offset macros are outside this chunk; absolute register addresses cannot be derived from shift/mask data alone.
- The code paths that program these fields are outside this header, primarily in AMDGPU SDMA, SOC15, KFD, virtualization, power, and golden-register programming files.
- Field meanings are inferable from names but not fully documented here. The authoritative source for legal values, write-one-to-clear behavior, reserved bit rules, and hardware side effects is the ASIC register specification or generator input.
- Cross-engine consistency with `sdma0_4_2_2_sh_mask.h` and `sdma2` through `sdma7` is assumed by shared code but not verified within this chunk.
