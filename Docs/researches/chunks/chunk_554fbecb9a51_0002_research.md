# Chunk Research: chunk_554fbecb9a51_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`
Line range: 2932-3933

## Scope

This chunk is the final 1,002-line slice of the generated MMHUB 9.4.1 default-value header. It contains C preprocessor `#define` constants only: no functions, structs, enums, inline helpers, executable statements, or local includes appear in the range. The chunk ends with the header guard's closing `#endif`.

The visible API is a table of reset/default values for MMHUB registers. Consumers pair these `_DEFAULT` constants with register address macros from `mmhub_9_4_1_offset.h` and field masks from `mmhub_9_4_1_sh_mask.h`. The only direct C consumer found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes all three generated MMHUB 9.4.1 headers.

## APIs And Data Defined

The chunk exports default-value macros for these address blocks:

- Tail of `mmhub_ea_mmeadec5` at lines 2932-2956: remaining MMEA5 SDP reserve/request, misc, latency sampling, perf counter, EDC, DSM, CGTT clock, error status, and address decoder selection defaults.
- `mmhub_ea_mmeadec6` at lines 2959-3192: 233 `mmMMEA6_*_DEFAULT` macros for DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy/CAM/page-burst controls, priority aging/queueing/fixed/urgency/quantum values, address normalization, DRAM/GMI hash and harvest controls, address decoder instances 0-2, SDP arbitration/credits/reserves, perf counters, EDC/DSM controls, clock gating, error status, and address decoder selection.
- `mmhub_ea_mmeadec7` at lines 3195-3428: 233 `mmMMEA7_*_DEFAULT` macros with the same structure and values as MMEA6, but for the next MMEA decoder instance.
- `mmhub_pctldec1` at lines 3431-3518: 87 `mmPCTL1_*_DEFAULT` macros for MMHUB deep-sleep controls, per-slice busy/deep-sleep allowance, UTCL2/slice misc values, RENG execute/RAM access defaults, and state-control register-save ranges/exclusion sets for UTCL2 plus slices 0-4.
- `mmhub_l1tlb_vml1dec:1`, `mmhub_l1tlb_vml1pldec:1`, and `mmhub_l1tlb_vml1prdec:1` at lines 3521-3543: L1 TLB status defaults for TLB0-7, TMZ control, L1 perf-counter configuration, result control, and counter result low/high registers.
- `mmhub_utcl2_atcl2dec:1` at lines 3546-3564: ATC L2 control, cache data, status, clock-gating, memory power, DSM index/control, and MM group real-time class defaults.
- `mmhub_utcl2_vml2pfdec:1` at lines 3567-3595: VM L2 global controls, status, dummy-page fault controls, protection-fault controls/status/address/default-address registers, identity aperture registers, context physical offset, bank select reserved CID values, cache parity, and clock gating.
- `mmhub_utcl2_vml2vcdec:1` at lines 3598-3801: VM context controls for contexts 0-15, context disable default, invalidate-engine sem/request/ack/address-range defaults for engines 0-17, and page-table base/start/end address defaults for contexts 0-15.
- `mmhub_utcl2_vmsharedpfdec:1` at lines 3804-3826: shared VM physical-function aperture, PCI, DRAM, frame-buffer offset, steering, reset, memory power, cacheable DRAM, local HBM, APT, and XGMI LFB defaults.
- `mmhub_utcl2_vmsharedvcdec:1` at lines 3829-3837: shared VM virtual-context frame-buffer, AGP, system aperture, and L1 TLB control defaults.
- `mmhub_utcl2_vmsharedhvdec:1` at lines 3840-3903: hypervisor/shared virtualization defaults for per-VF FB size offsets, IOMMU controls, MARC base/relocation/length windows, PCIe ATS controls for PF and VFs 0-15, UTCL2 clock gating, active function ID, and XGMI GPUIOV enable.
- Final perf-counter blocks at lines 3906-3931: ATC L2 perf-counter result/config defaults and VM L2 perf-counter config/result defaults.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants that influence consuming code only after preprocessing.

Typical consuming flow:

1. MMHUB 9.4 code includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and this `mmhub_9_4_1_default.h`.
2. Driver code selects register addresses from the offset header, composes or starts from default values from this header, optionally adjusts fields using mask/shift macros, then programs MMIO via AMDGPU register access helpers.
3. Runtime logic in C decides when to initialize VM contexts, invalidate TLBs, configure apertures, handle faults, or read RAS/EDC state. This chunk itself only supplies the numeric reset/default values used by those paths.

The main visible repeated patterns are instance-indexed rather than branch-driven: MMEA6/MMEA7 address decoder instances, VM contexts 0-15, invalidate engines 0-17, TLB instances 0-7, slices 0-4, MARC windows 0-3, and virtual functions 0-15.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware state defaults for:

- MMEA request routing and arbitration across DRAM, GMI, and IO paths.
- MMEA address normalization, address decode, hash, harvest, and chip-select mapping.
- MMHUB power, clock-gating, deep-sleep, RENG, register-save, EDC, DSM, misc, and perf-counter state.
- UTCL2 ATC/VM L2 cache, translation, page-table, invalidation, and fault-handling state.
- Shared VM apertures for frame buffer, AGP/system ranges, cacheable DRAM, local HBM, XGMI, GPUIOV, IOMMU, ATS, and per-VF virtualization configuration.

The important state implication is indirect: if a default macro is wrong, callers can program incorrect MMHUB hardware state even though this header has no executable behavior. For example, a bad VM context default, invalidate request default, aperture bound, or protection-fault control value could affect address translation, TLB invalidation, fault reporting, or virtualization isolation.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` directly includes this file with the matching offset and shift/mask headers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` is the matching source for the non-`_DEFAULT` `mm...` register address macros and base-index information. This chunk's macros do not carry addresses by themselves.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h` supplies field masks and shifts needed when a consumer starts with one of these defaults and updates individual fields.
- AMDGPU register helpers such as `SOC15_REG_ENTRY`, `WREG32_SOC15`, `RREG32_SOC15`, and field helpers are the likely runtime bridge from generated register metadata to MMIO access.
- Runtime searches show related non-default MMEA6 register names are used by `mmhub_v9_4.c` for EDC/RAS tables and status handling. VM L2, invalidation, and shared aperture programming paths are also outside this chunk and depend on matching register names from the offset header.

## Risks And Invariants

- Numeric fidelity is the central invariant. These are generated hardware contract constants; a single changed hex value may silently alter MMHUB routing, address decode, VM, power, or virtualization behavior.
- Macro spelling is part of the API. Token-pasting helpers, generated tables, and direct register code rely on exact names such as `mmVML2VC1_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32_DEFAULT`.
- Repeated instance families must remain aligned. Copy/paste mistakes across MMEA6/MMEA7, VM contexts 0-15, invalidate engines 0-17, slices 0-4, MARC windows 0-3, or VF controls 0-15 can compile cleanly while targeting the wrong hardware instance.
- The chunk starts mid-address-block. The first 25 visible `mmMMEA5_*` defaults are only the tail of `mmhub_ea_mmeadec5`; complete MMEA5 analysis requires the previous chunk.
- The chunk ends the file. Missing or misplaced `#endif` would affect every translation unit that includes this header.
- Many defaults are all-zero placeholders, but not all zero values mean "unused"; several nonzero defaults are visible for routing, priority, control, memory power, clock gating, fault control, local HBM end, request defaults, and perf-counter result control.
- Manual edits risk divergence from the authoritative ASIC register database and from the synchronized offset and mask headers.

## Unresolved Cross-Chunk References

- Lines before 2932 contain the include guard, file preamble, earlier address blocks, and the beginning of `mmhub_ea_mmeadec5`; this chunk only covers the tail of MMEA5.
- The matching offset definitions for every visible macro live in `mmhub_9_4_1_offset.h`, outside this chunk. Absolute MMIO addresses and base-index values cannot be derived from this chunk alone.
- Bitfield meanings for the numeric defaults require `mmhub_9_4_1_sh_mask.h`, outside this chunk. This report can identify register families and default values but not fully decode every bit without that companion file.
- Runtime programming and fault/invalidation flows are in `mmhub_v9_4.c` and common AMDGPU helpers, outside this generated header.
- The MMEA6/MMEA7 blocks likely mirror earlier MMEA decoder blocks in preceding chunks; consistency across MMEA0-7 cannot be fully checked from this range alone.
