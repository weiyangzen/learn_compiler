# Chunk Research: chunk_218a222ed306_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 30643-32178

## Scope

This chunk is the final slice of the generated AMD MMHUB 1.7 shift/mask header. It contains C preprocessor constants for MMHUB VM context, invalidation, SR-IOV/GPUIOV, ATS, memory aperture, clock-gating, and L1 TLB register fields. It has no executable code.

The range starts inside the `VM_CONTEXT10_CNTL` register group with only the tail mask definitions visible, covers complete groups through the shared VM decode blocks, and ends at the file-level `#endif`. Because the file ends here, there is no later chunk for this header; only the first register group in this slice is boundary-split.

## APIs And Data Defined

- Public API surface is 1,249 `#define` macros in the generated forms `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros include 620 shift definitions and 629 mask definitions. The mismatch is caused by the chunk beginning with nine remaining `VM_CONTEXT10_CNTL` mask macros whose matching shifts are above line 30643.
- `VM_CONTEXT11_CNTL` through `VM_CONTEXT15_CNTL` define per-VM context enable, page-table depth, page-table block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `VM_CONTEXTS_DISABLE` defines one bit per VM context 0-15 for disabling contexts.
- `VM_INVALIDATE_ENG0_SEM` through `VM_INVALIDATE_ENG17_SEM` define one-bit invalidation-engine semaphores.
- `VM_INVALIDATE_ENG0_REQ` through `VM_INVALIDATE_ENG17_REQ` define per-engine invalidation request fields: per-VMID request bitmap, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault-status-address clear, and request logging.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK` define per-engine acknowledgement fields: per-VMID invalidate acknowledgement bitmap and semaphore acknowledgement.
- `VM_INVALIDATE_ENG0_ADDR_RANGE_*` through `VM_INVALIDATE_ENG17_ADDR_RANGE_*` define logical page address range fields for invalidation, split across low and high registers. Low registers include `S_BIT` and `LOGI_PAGE_ADDR_RANGE_LO31`; high registers include `LOGI_PAGE_ADDR_RANGE_HI5`.
- `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_BASE_ADDR_*` define low/high page directory entry fields for every VM context.
- `VM_CONTEXT0_PAGE_TABLE_START_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_START_ADDR_*` define low/high logical page-number start boundaries for every VM context.
- `VM_CONTEXT0_PAGE_TABLE_END_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_END_ADDR_*` define low/high logical page-number end boundaries for every VM context.
- The `mmhub_utcl2_vmsharedhvdec` address block defines per-VF framebuffer size/offset (`MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`), four MARC base/relocation/length regions, global and per-VF PCIe ATS controls, active PF/VF function identity, and XGMI GPUIOV enable bits for VF0-VF15 plus PF.
- The `mmhub_utcl2_vmsharedpfdec` address block defines PF/shared registers for framebuffer offset, system aperture default physical page address, default steering, virtual reset requests, memory power light-sleep timing, cacheable DRAM aperture, APT behavior, local HBM address aperture and lock, UTCL2 clock-gating timing/overrides, XGMI local framebuffer region/size, cacheable DRAM enable, and host mapping mode.
- The `mmhub_utcl2_vmsharedvcdec` address block defines FB location base/top, AGP top/bottom/base, system aperture low/high logical addresses, and `MC_VM_MX_L1_TLB_CNTL` fields for L1 TLB enable, system access mode, unmapped aperture access, advanced driver model, ECO bits, memory type, and ATC enable.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time register metadata consumed by MMIO helper macros.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes `mmhub_1_7_offset.h` for register addresses and this file for bitfield shifts/masks.
2. Driver code reads or writes a register using `RREG32_SOC15`, `WREG32_SOC15`, or offset variants.
3. Field helper macros such as `REG_SET_FIELD` token-paste the register and field names to resolve the `__SHIFT` and `_MASK` constants from this header.
4. Hardware state changes occur through the resulting MMIO operations, not through this header itself.

Visible consumers in `mmhub_v1_7.c` use this chunk's register families to get FB location, program VM context page-table base/start/end addresses, set AGP/system/default apertures, configure L1 TLB behavior, disable/re-enable the L1 TLB around GART changes, set invalidation address ranges, and initialize VM hub register offsets/distances.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes directly.
- It defines the bit layout used to manipulate MMHUB hardware state for VM context control, TLB invalidation, memory aperture routing, virtualization apertures, ATS enablement, and L1 TLB policy.
- VM context state includes context enable/disable bits, page table depth/block size, protection fault interrupt/default behavior, page directory base addresses, and logical page-number start/end boundaries for contexts 0-15.
- Invalidation state includes per-engine semaphores, per-VMID request and acknowledgement bitmaps, flush scope, L1/L2 invalidate controls, optional fault-status-address clearing, and logical page address range limits for engines 0-17.
- Virtualization state includes per-VF framebuffer size/offset fields, active function identity, PF/VF reset request bits, ATS enable bits for PF/global and VF0-VF15, and XGMI GPUIOV enable bits for every VF plus PF.
- Aperture and address-routing state includes FB base/top, AGP base/bottom/top, system aperture low/high/default addresses, cacheable DRAM and local HBM apertures, host mapping mode, default steering, and XGMI LFB region/size.
- Cache and translation state includes `MC_VM_MX_L1_TLB_CNTL` L1 TLB enable, system access mode, advanced driver model, memory type, unmapped aperture behavior, and ATC enable.
- Power/clock ancillary state includes memory light-sleep setup/hold and UTCL2 clock-gating delays, hysteresis, and software override fields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header directly with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`.
- The matching offset header provides `reg...` addresses. This chunk provides field positions and masks only.
- `mmhub_v1_7.c` depends on the register naming contract for token-pasted helpers such as `REG_SET_FIELD(tmp, MC_VM_MX_L1_TLB_CNTL, ENABLE_L1_TLB, 1)`, which requires `MC_VM_MX_L1_TLB_CNTL__ENABLE_L1_TLB__SHIFT` and `MC_VM_MX_L1_TLB_CNTL__ENABLE_L1_TLB_MASK`.
- Runtime behavior also depends on AMDGPU core helpers and state: `adev->gmc` aperture/page-table values, `adev->vmhub` distances, SR-IOV checks, `amdgpu_gmc_pd_addr`, `amdgpu_gmc_vram_mc2pa`, and SOC15 MMIO macros. Those consumers are outside this generated header.
- The authoritative source for these constants is the AMD ASIC register database/generation pipeline, not this hand-inspected chunk.

## Risks And Invariants

- Numeric shift and mask values are the core invariant. A one-bit error can compile cleanly but program the wrong VM context, invalidate the wrong VMID/range, expose the wrong aperture, or misconfigure ATS/TLB behavior.
- Macro spelling is API. Register and field tokens are used by token-pasting helper macros; renaming or normalizing generated names can break build-time resolution.
- Repeated families must preserve per-instance consistency. `VM_INVALIDATE_ENGn_*`, `VM_CONTEXTn_*`, `MC_VM_FB_SIZE_OFFSET_VFn`, and `VM_PCIE_ATS_CNTL_VF_n` are instance-specific and should not be mixed with another engine, VM context, or VF.
- Context-control protection-fault fields come in interrupt/default pairs for multiple fault classes. Consumers must program them coherently with broader VM fault policy.
- Invalidation request/acknowledgement and semaphore fields likely have ordering, polling, and completion semantics defined by hardware and driver code, not by this header.
- Address fields use different granularities and widths: some are full 32-bit low halves, some high halves are only 4 or 5 bits, some apertures are 24 or 30 bits, and MARC low fields start at bit 12. Callers must shift physical/logical addresses appropriately before field packing or direct writes.
- SR-IOV/GPUIOV fields affect PF/VF isolation and access routing. Incorrect VF enable, active function, reset request, or VF framebuffer offset values can cross tenant/function boundaries.
- The chunk starts mid-register at `VM_CONTEXT10_CNTL`; the apparent missing `VM_CONTEXT10_CNTL` shifts and earlier masks are chunk-boundary artifacts, not necessarily file defects.

## Unresolved Cross-Chunk References

- Lines before 30643 contain the beginning of `VM_CONTEXT10_CNTL`, including its comment, all shift definitions, and early masks through `PDE0_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK`.
- Earlier chunks contain `VM_CONTEXT0_CNTL` through most of `VM_CONTEXT10_CNTL`, plus VM L2, protection fault, and other MMHUB register field definitions used by the same `mmhub_v1_7.c` implementation.
- Register offsets for every `reg...` name are in `mmhub_1_7_offset.h`; this chunk cannot establish address spacing or register ordering by itself.
- The semantic sequencing for invalidation requests, acknowledgement polling, page-table programming, GART aperture setup, SR-IOV handling, and TLB/cache initialization is in `mmhub_v1_7.c` and related AMDGPU VM/GMC code, not in this generated header.
- Hardware reset defaults, legal field encodings, and side effects for fields such as `FLUSH_TYPE`, `SYSTEM_ACCESS_MODE`, `MTYPE`, `STU`, MARC controls, APT controls, and clock-gating overrides are not described in this chunk.
