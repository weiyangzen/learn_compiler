# Chunk Research: chunk_328587ed8ebe_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`
Line range: 2467-3366

## Scope

This chunk covers the final 900 lines of `mmhub_1_8_0_offset.h`, starting inside the `aid_mmhub_pctldec0` register-offset block and ending at the header guard `#endif`. The file is a generated-style AMDGPU ASIC register offset header: it exports preprocessor constants for MMHUB 1.8.0 register offsets plus matching `_BASE_IDX` constants. There are no C functions, structs, enums, inline helpers, or executable statements in this chunk.

## APIs and Exports

The public interface in this chunk is a large set of `#define` macros consumed by driver code that performs register reads/writes through AMDGPU register access helpers. Every register macro maps a symbolic name to an offset value, and every corresponding `*_BASE_IDX` macro is `0` in this chunk.

Visible register blocks and exported macro families:

- Lines 2467-2483 complete the tail of `aid_mmhub_pctldec0`, including `regPCTL0_SLICE4_CFG_DS_ALLOW`, `regPCTL0_SLICE4_CFG_DS_ALLOW_IB`, `regPCTL0_UTCL2_MISC`, and `regPCTL0_SLICE0_MISC` through `regPCTL0_SLICE4_MISC`.
- Lines 2486-2503 define `aid_mmhub_l1tlb_vml1dec` L1 TLB status registers `regMC_VM_MX_L1_TLB0_STATUS` through `regMC_VM_MX_L1_TLB7_STATUS`.
- Lines 2506-2525 define L1 perf counter control and result registers under `aid_mmhub_l1tlb_vml1pldec` and `aid_mmhub_l1tlb_vml1prdec`.
- Lines 2528-2569 define ATC L2 control, cache data, status, clock/power, DSM index/control, and RT class registers under `aid_mmhub_utcl2_atcl2dec`.
- Lines 2572-2655 define VM L2 control/status, dummy and protection fault registers, context identity aperture registers, bank-select, parity, clock/busy, ECC/EDC index/control/status registers under `aid_mmhub_utcl2_vml2pfdec`.
- Lines 2658-3065 define VM context and invalidation registers under `aid_mmhub_utcl2_vml2vcdec`: context control for contexts 0-15, context disable, invalidation engine semaphores/requests/acks for engines 0-17, invalidation address ranges for engines 0-17, and page table base/start/end address pairs for contexts 0-15.
- Lines 3068-3116 define shared VM platform registers under `aid_mmhub_utcl2_vmsharedpfdec`, including NB MMIO/PCI, DRAM top, FB offset, system aperture defaults, steering, virtual reset request, memory power, cacheable DRAM ranges, APT, local HBM, UTCL2 clock, XGMI LFB, cacheable DRAM control, and host mapping.
- Lines 3120-3136 define shared VM virtual-context registers under `aid_mmhub_utcl2_vmsharedvcdec`, including FB location, AGP range/base, system aperture low/high, and MX L1 TLB control.
- Lines 3140-3265 define hypervisor/shared virtualization registers under `aid_mmhub_utcl2_vmsharedhvdec`, including per-VF FB size offsets for VF0-VF15, IOMMU MMIO/control/performance registers, MARC base/reloc/length ranges, PCIe ATS control for PF and VF0-VF15, active function ID, and XGMI GPU IOV enable.
- Lines 3268-3283 define ATC L2 perf counter result and configuration registers.
- Lines 3286-3313 define MC VM L2 perf counter configuration and result registers.
- Lines 3316-3349 define L2 TLB status, GPUVA/VMID translation assist request/response registers, and L2 TLB perf counter configuration/result registers.
- Lines 3351-3364 define MM CANE clock/error status registers.

## Control Flow

There is no runtime control flow. The only ordering is textual and address-map driven:

1. Address-block comments identify the hardware decode block and base address.
2. Register macros define monotonically increasing offset constants within each block, with gaps where the hardware map reserves or omits addresses.
3. Each register macro is followed by its `_BASE_IDX` macro.
4. The chunk ends the include guard with `#endif`.

Driver control flow that uses these definitions is outside this chunk. Typical consumers will include this file, pass a `reg...` macro to register access wrappers, and combine the offset with a base-instance table selected by `_BASE_IDX`.

## State and Data Model

The chunk models hardware state locations, not software state. Important state groups represented by the offsets include:

- PCTL0 deep-sleep/slice state for UTCL2 and slice miscellaneous registers.
- L1 TLB status and L1 perf-counter state.
- ATC L2 cache/control/status, clock gating, memory power, and perf-counter state.
- VM L2 fault, aperture, ECC/EDC, cache parity, clock, and bank-selection state.
- Per-VM-context state for 16 contexts: context enable/control plus page table base, start, and end address pairs.
- Invalidation-engine state for 18 engines: semaphore, request, acknowledgment, and address-range registers.
- Shared aperture, frame buffer, AGP, DRAM, local HBM, XGMI, ATS, IOMMU, and virtualization state.
- L2 TLB translation-assist and performance-monitoring state.
- MM CANE clock gating and correctable/uncorrectable error status.

All offset values are integer preprocessor constants. The `_BASE_IDX` values are uniformly `0`, implying this register header expects a single base-index selection for these named MMHUB registers.

## Dependencies

This chunk depends on the surrounding header guard that begins before the chunk and closes at line 3366. It has no local includes and introduces no type dependencies.

External dependencies are implicit:

- AMDGPU MMHUB driver code must include this offset header together with matching mask/shift headers, register access macros, and base address tables for MMHUB 1.8.0.
- The symbolic names must stay synchronized with the hardware register specification and any generated `*_sh_mask.h` companion file.
- Consumers must use the correct ASIC family/version. These offsets are not interchangeable with other MMHUB versions unless the hardware register map is identical.

## Risks and Edge Cases

- This is pure register-map data, so a wrong offset silently redirects driver MMIO access to the wrong hardware register. That can cause invalid memory-management configuration, bad fault handling, failed TLB invalidation, or virtualization isolation problems.
- The chunk starts inside an address block. The first visible line is `regPCTL0_SLICE4_CFG_DAGB_BUSY_BASE_IDX`, whose paired register macro appears before this chunk. Merged research must preserve that the `aid_mmhub_pctldec0` block began in the previous chunk.
- Repeated families are easy to corrupt during manual edits. Invalidation engines cover 0-17, VM contexts cover 0-15, VF-specific ATS and FB-size registers cover 0-15, and MARC ranges cover 0-3. Off-by-one omissions would be hard to catch by compilation alone if no consumer references the missing symbol.
- Address gaps are visible and should not be compacted. Examples include gaps between `regATC_L2_CNTL2` and `regATC_L2_CACHE_DATA0`, between `regVM_L2_PROTECTION_FAULT_DEFAULT_ADDR_HI32` and `regVM_L2_CONTEXT1_IDENTITY_APERTURE_LOW_ADDR_LO32`, and between several shared VM registers. These gaps likely correspond to reserved hardware addresses.
- All `_BASE_IDX` macros are `0`; if future hardware variants expose multiple instances, generated data and consumers may need review rather than assuming base index zero remains valid.
- The register names encode hardware concepts such as ATS, IOMMU, XGMI, GPU IOV, MARC, ECC, EDC, and CANE. Their semantics are not defined in this offset-only file, so behavior must be inferred from companion mask headers and driver usage.

## Unresolved Cross-Chunk References

- The file header, license, include guard opening, and early address blocks are outside this chunk.
- The beginning of `aid_mmhub_pctldec0` is in the previous chunk; this chunk only contains its trailing slice-4/base-index and miscellaneous register definitions.
- Companion field mask/shift definitions for these registers are not present in this file and must be researched in matching MMHUB 1.8.0 mask headers or generated register documentation.
- Actual read/write paths, TLB invalidation procedures, VM context programming, fault handling, perf-counter setup, and virtualization use are outside this header and must be resolved from AMDGPU source files that include these macros.
