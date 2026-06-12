# Chunk Research: chunk_f4d443116a3f_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Line range: 2459-4936

## Scope

This chunk is a generated-style AMDGPU MMHUB 1.7 register offset header segment. It contains only preprocessor constants: 1,203 register offset macros and 1,203 matching `_BASE_IDX` macros, for 2,406 `#define` lines total. There are no C functions, structs, conditionals, loops, or include directives in this range.

The chunk begins with the final two definitions for the preceding `regMMEA1` block, `regMMEA1_EDC_CNT3_BASE_IDX` and `regMMEA1_MISC_AON`, then defines the full `MMEA2` through `MMEA5` register groups, several L1/L2 TLB and performance-counter register groups, and most of the `VM_CONTEXT*` register ranges for the `mmhub_utcl2_vml2vcdec` address block. The chunk ends in the middle of the context page-table end-address sequence at `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32`.

## APIs and Exposed Constants

The public API of this chunk is the macro namespace consumed by AMDGPU register-access code:

- `regMMEA2_*`, `regMMEA3_*`, `regMMEA4_*`, `regMMEA5_*`: offset constants for MMHUB EA memory/DRAM/GMI/IO arbitration, address normalization, address decode, SDP, DSM, performance counters, latency sampling, EDC, error status, misc, and always-on misc registers.
- `regMC_VM_MX_L1_*`: L1 TLB status and L1 performance counter configuration/result offsets.
- `regPCTL0_*`: PCTL control and per-slice configuration/status offsets.
- `regATC_L2_*`: ATC L2 control, debug, credit, status, hit/miss counters, address decode, and performance-counter offsets.
- `regL2TLB_*`, `regUTC_GPUVA_*`: UTCL2 L2 TLB status/performance-counter offsets plus GPUVA VMID translation-assist request/response registers.
- `regVM_L2_*`, `regVML2_*`, `regUTCL2_*`: VM L2 control/status/protection, bank select, fault default address, walker/ECC status, and EDC configuration offsets.
- `regVM_CONTEXT*_CNTL`, `regVM_CONTEXT*_PAGE_TABLE_*`: VM context control and page-table base/start/end address offsets for context indices 0-15, with the final end-address entries continuing into the next chunk.

Every register macro has a paired `<macro>_BASE_IDX` definition with value `0`. Consumers normally combine the offset macro with AMDGPU register access helpers that expect an offset and sometimes a base-index selector.

## Address Blocks

Visible address block comments divide the constants into hardware register regions:

- `mmhub_ea_mmeadec2`, base address `0x69600`, lines 2464-2898: 217 `regMMEA2_*` offsets from `0x0580` through `0x0695`.
- `mmhub_ea_mmeadec3`, base address `0x69b00`, lines 2902-3336: 217 `regMMEA3_*` offsets from `0x06c0` through `0x07d5`.
- `mmhub_ea_mmeadec4`, base address `0x6a000`, lines 3340-3774: 217 `regMMEA4_*` offsets from `0x0800` through `0x0915`.
- `mmhub_ea_mmeadec5`, base address `0x6a500`, lines 3778-4212: 217 `regMMEA5_*` offsets from `0x0940` through `0x0a55`.
- `mmhub_l1tlb_vml1dec`, base address `0x6ac00`, lines 4216-4232: eight L1 TLB status offsets.
- `mmhub_l1tlb_vml1pldec`, base address `0x6ac80`, lines 4236-4246: L1 performance-counter configuration/result-control offsets.
- `mmhub_l1tlb_vml1prdec`, base address `0x6acc0`, lines 4250-4254: L1 performance-counter low/high result offsets.
- `mmhub_pctldec0`, base address `0x6aa00`, lines 4258-4320: PCTL global and slice registers.
- `mmhub_utcl2_atcl2dec`, base address `0x6ad00`, lines 4324-4364: ATC L2 control/status/debug/counting registers.
- `mmhub_utcl2_atcl2pfcntldec`, base address `0x6b4d0`, lines 4368-4374: ATC L2 performance-counter configuration/result-control offsets.
- `mmhub_utcl2_atcl2pfcntrdec`, base address `0x6b4c0`, lines 4378-4382: ATC L2 performance-counter low/high result offsets.
- `mmhub_utcl2_l2tlbdec`, base address `0x6b580`, lines 4386-4396: L2 TLB status and GPUVA translation-assist offsets.
- `mmhub_utcl2_l2tlbpldec`, base address `0x6b5a0`, lines 4400-4410: L2 TLB performance-counter configuration/result-control offsets.
- `mmhub_utcl2_l2tlbprdec`, base address `0x6b5c0`, lines 4414-4418: L2 TLB performance-counter low/high result offsets.
- `mmhub_utcl2_vml2pfdec`, base address `0x6ae00`, lines 4422-4502: VM L2 control/protection/status/fault/ECC/EDC offsets.
- `mmhub_utcl2_vml2pldec`, base address `0x6b500`, lines 4506-4524: VM L2 performance-counter configuration/result-control offsets.
- `mmhub_utcl2_vml2prdec`, base address `0x6b540`, lines 4528-4532: VM L2 performance-counter low/high result offsets.
- `mmhub_utcl2_vml2vcdec`, base address `0x6af00`, lines 4536-4936: VM context control and page-table address offsets, incomplete at the chunk end.

## Control Flow and State

There is no runtime control flow in this chunk. All behavior is indirect: drivers include this header, select a macro, and use the numeric offset to read or write hardware state.

The represented state is MMHUB hardware state:

- MMEA2-5 arbitration and QoS state for DRAM, GMI, and IO clients.
- MMEA2-5 address normalization/decode state, including chip-select and secondary-chip-select mappings.
- MMEA2-5 SDP/DSM control, reservation, priority, credit, perf-counter, latency, error, and EDC state.
- L1 and L2 TLB status and performance-counter state.
- ATC L2 control, debug, status, and fault-observation state.
- VM L2 control/protection/fault/ECC state.
- VM context enable/control and page-table base/start/end address state.

The `_BASE_IDX` constants are all `0`, so this slice does not expose multiple register base index banks.

## Dependencies

This header segment depends on external consumers to provide:

- MMIO/register access helpers that understand AMDGPU register offsets and base indices.
- Bitfield mask/shift headers for interpreting individual register contents. This file only names offsets; it does not define fields.
- The surrounding chunks of the same header for complete address-block continuity, especially the prior `MMEA1` definitions and the remaining `VM_CONTEXT14/15_PAGE_TABLE_END_ADDR_*` macros.
- Generated register naming conventions from AMD ASIC register descriptions. The repeated MMEA2-5 patterns imply that consumers may derive related register names by hardware instance, but C code still sees independent macro names.

## Risks

- The chunk boundary splits logical register families. Line 2459 starts inside the `MMEA1` block, and line 4936 stops inside the VM context end-address table. Any merged per-file analysis must join adjacent chunks before judging family completeness.
- Offsets are hardware ABI constants. A wrong value, duplicate, or missing paired `_BASE_IDX` macro would compile cleanly but route MMIO operations to the wrong hardware register.
- The MMEA2-5 blocks are highly repetitive but not safely interchangeable by text substitution alone. Some address values have gaps, such as address-normalization/decode ranges, and generated omissions may be intentional.
- The register names encode hardware concepts but not access permissions, reset values, bit layouts, or sequencing requirements. Correct use depends on separate mask headers and driver logic.
- VM context ranges are index-sensitive. Misaligning `CONTEXTn` with the corresponding LO32/HI32 base/start/end address register would corrupt VM page-table programming.

## Unresolved Cross-Chunk References

- The preceding chunk owns most of the `regMMEA1_*` block. This chunk only includes `regMMEA1_EDC_CNT3_BASE_IDX`, `regMMEA1_MISC_AON`, and `regMMEA1_MISC_AON_BASE_IDX`, so `MMEA1` completeness cannot be assessed here.
- The next chunk owns the remainder of `mmhub_utcl2_vml2vcdec`, beginning after `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32`. The paired `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32_BASE_IDX`, the context 14 high word, and context 15 end-address entries are visible just outside this chunk.
- Field-level semantics for every offset are unresolved in this file and should be matched against the corresponding `mmhub_1_7_sh_mask.h` or related generated mask headers.
- Runtime users of these constants are not visible in this header chunk; searches in AMDGPU MMHUB/VM code are needed to map which offsets are actively read or written during initialization, VM invalidation, fault handling, and performance-counter flows.
