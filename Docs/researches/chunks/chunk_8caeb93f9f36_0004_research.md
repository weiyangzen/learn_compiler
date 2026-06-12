# Chunk Research: chunk_8caeb93f9f36_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 7455-7789

## Scope

This chunk is the tail of the generated AMD MMHUB 9.4.1 register-offset header. It contains preprocessor constants only: `mm...` register-offset macros, paired `mm..._BASE_IDX` macros, address-block comments, and the closing `#endif` for `_mmhub_9_4_1_OFFSET_HEADER`. There are no functions, structs, enums, runtime branches, or local includes in this range.

The visible register families are all MMHUB/UTCL2-related and mostly expose the `...1` hardware instance/register-bank names. The first line starts on a dangling `_BASE_IDX` companion for a macro whose offset definition is in the previous chunk.

## APIs and Definitions

The public API surface is the set of C preprocessor macros consumed by AMDGPU register access code:

- `mmVML2VC1_VM_CONTEXT*_PAGE_TABLE_START_ADDR_*` and `_END_ADDR_*` provide VM context page-table aperture start/end register offsets for contexts 10-15 at the start boundary and contexts 0-15 for end-address registers.
- `mmVMSHAREDPF1_*` defines PF/shared northbridge, PCI, DRAM top, FB offset, system aperture default address, steering, virtualization reset, memory power, cacheable DRAM, local HBM, XGMI LFB, and cacheability-control offsets.
- `mmVMSHAREDVC1_*` defines shared virtual-context frame-buffer, AGP, system aperture, and L1 TLB control offsets.
- `mmVMSHAREDHV1_*` defines hypervisor/SR-IOV-oriented offsets: per-VF FB size/offset registers for VF0-VF15, IOMMU controls, four MARC base/relocation/length register groups split into low/high halves, global and per-VF PCIe ATS controls, UTCL2 clock gating control, active function ID, and XGMI GPUIOV enable.
- `mmATCL2PFCNTR1_*` exposes ATC L2 performance counter low/high result registers.
- `mmATCL2PFCNTL1_*` exposes ATC L2 performance counter configuration and result-control registers.
- `mmVML2PL1_*` exposes VM L2 performance counter configuration registers 0-7 plus result-control.
- `mmVML2PR1_*` exposes VM L2 performance counter low/high result registers.

Every visible `_BASE_IDX` value is `1`, matching the generated register-base aperture used by the SOC15 register access framework for these MMHUB 9.4.1 offsets.

## Control Flow

There is no executable control flow in this chunk. Consumers select these macros at compile time and pass the numeric offsets to register accessor helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15_OFFSET`, or `SOC15_REG_OFFSET` in driver code.

The only ordering is hardware-layout ordering: address-block comments group contiguous register decode ranges, and many macro names form repeated indexed sequences for VM contexts, VFs, MARC windows, and performance counters. That ordering is data layout, not C execution.

## State

This chunk represents static hardware register identity:

- Offset values run from the tail of `0x3a9f`/`0x3aa0`-adjacent `VML2VC1` page-table start-address registers through `0x3b91` for `VML2PR1` performance-counter results.
- Register values are not stored here; the macros identify MMIO register indices only.
- Runtime hardware state controlled through these offsets includes VM page-table aperture bounds, PF/VC aperture programming, SR-IOV VF frame-buffer sizing, MARC mappings, ATS/IOMMU behavior, active function selection, XGMI GPUIOV enablement, and ATC/VM L2 performance counter state.
- The closing include guard at line 7789 ends the entire offset header, so later chunks cannot add more definitions for this file.

## Dependencies

This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` alongside `mmhub_9_4_1_sh_mask.h` and `mmhub_9_4_1_default.h`. The offset header supplies addresses; the sibling mask/shift header supplies bitfield interpretation; the default header supplies reset/default values.

The visible macros depend on AMDGPU/SOC15 register-access conventions. Accessors combine an IP block such as `MMHUB`, an instance number, the `mm...` offset, and sometimes a dynamic offset for hub instances. In `mmhub_v9_4.c`, the driver often programs `...0` register names plus `hubid * MMHUB_INSTANCE_REGISTER_OFFSET`; these `...1` definitions are the generated companion aliases for the second register bank/address block.

Field-level semantics are external to this chunk. For example, `VMSHAREDHV1_MC_VM_FB_SIZE_OFFSET_VF*` fields and `VMSHAREDHV1_VM_IOMMU_MMIO_CNTRL_1` masks are defined in `mmhub_9_4_1_sh_mask.h`, not here.

## Risks

- Manual edits are high risk because these constants mirror ASIC register decode tables; a one-value drift can redirect MMIO reads or writes to the wrong hardware register.
- Line 7455 is only `mmVML2VC1_VM_CONTEXT10_PAGE_TABLE_START_ADDR_LO32_BASE_IDX`; the corresponding offset macro is outside this chunk, so a standalone parser would see an incomplete pair unless it merges the prior chunk.
- The repeated VF0-VF15 and context0-context15 patterns are susceptible to generator or copy/paste errors that would still compile but corrupt virtualization, page-table aperture, or ATS programming.
- These definitions are address-only. Code that uses them without the matching `_sh_mask.h` masks can misprogram bitfields even when it targets the correct register.
- The `...1` aliases may look unused in local driver scans because `mmhub_v9_4.c` often reaches the second hardware instance by adding `MMHUB_INSTANCE_REGISTER_OFFSET` to `...0` macros. Removing apparently unused aliases would still break source compatibility for callers or generated-table users that reference the explicit instance-1 names.
- The final `#endif` means this chunk owns header closure; any merge that drops or duplicates it would break inclusion of the whole generated offset file.

## Unresolved Cross-Chunk References

- Previous chunk: complete `VML2VC1` page-table start-address series, including `mmVML2VC1_VM_CONTEXT10_PAGE_TABLE_START_ADDR_LO32`, contexts 0-9 start-address registers, and the address-block comment for the `VML2VC1` region.
- External sibling headers: `mmhub_9_4_1_sh_mask.h` for field masks/shifts and `mmhub_9_4_1_default.h` for default values of many of these registers.
- Driver integration: full usage policy is in `amdgpu/mmhub_v9_4.c` and related MMHUB code, especially where instance-0 offsets plus dynamic hub offsets stand in for explicit `...1` aliases.
