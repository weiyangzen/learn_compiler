# Chunk Research: chunk_e4ed64e880d3_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 28267-30642

## Scope

This chunk is a middle slice of the generated MMHUB 1.7 shift/mask header. It contains C preprocessor constants for register bit positions (`__SHIFT`) and bit masks (`_MASK`) across the tail of the `MMEA5` block, L1 TLB status/performance counters, PCTL0 power/deep-sleep controls, ATC L2 controls, UTCL2/L2TLB and VM L2 controls, ECC/EDC controls, performance counters, and the start of VM context control registers.

The range is data-only header content: no functions, structs, enums, inline helpers, or executable statements are defined here. It has 2,180 visible `#define` lines. The chunk starts in the middle of the `MMEA5_DSM_CNTL2` register definition and ends in the middle of the `VM_CONTEXT10_CNTL` mask list, so both ends depend on adjacent chunks for complete per-register coverage.

## APIs And Data Defined

- The public API surface is a set of preprocessor macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Consumers use these macros through register-field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `SOC15_REG_FIELD`, where the register and field tokens are pasted into these exact macro names.
- Every register block generally appears as a comment marker followed by all visible field shifts, then the corresponding masks. Single-field data registers use full-width masks such as `0xFFFFFFFFL`; multi-field controls use explicit bit ranges.

Major register groups visible in this chunk include:

- `MMEA5_*`: error injection, DSM controls, clock-gating controls, EDC mode/status/counters, address decode selection, and always-on miscellaneous controls. The chunk begins with the last `MMEA5_DSM_CNTL2` shifts/masks and includes complete `MMEA5_DSM_CNTL2A`, `MMEA5_CGTT_CLK_CTRL`, `MMEA5_EDC_MODE`, `MMEA5_ERR_STATUS`, `MMEA5_MISC2`, `MMEA5_ADDRDEC_SELECT`, `MMEA5_EDC_CNT3`, and `MMEA5_MISC_AON` definitions.
- `MC_VM_MX_L1_TLB[0-7]_STATUS`: per-L1-TLB busy and parity-error status fields.
- `MC_VM_MX_L1_PERFCOUNTER[0-3]_CFG`, `MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MC_VM_MX_L1_PERFCOUNTER_LO`, and `MC_VM_MX_L1_PERFCOUNTER_HI`: performance event selection, enable/clear, trigger, result select, low counter, high counter, and compare fields.
- `PCTL0_*`: page/power controller fields for global control, MMHUB deep-sleep request/override masks, per-slice DAGB busy configuration, per-slice deep-sleep allow bits, and UTCL2/slice miscellaneous controls. The per-slice blocks repeat for slices 0 through 5.
- `ATC_L2_*`: address translation cache L2 request counts, host request counts, cache invalidate modes, cache data registers, fragment sizes, status, clock-gating, memory light-sleep controls, DSM index/control registers for 4K/32K/2M caches, real-time group classes, and ATC L2 performance counters.
- `L2TLB_*` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status/performance counter fields and GPU virtual-address/VMID translation-assist request and response fields.
- `VM_L2_*`: VM L2 cache enable/control fields, invalidation controls, bank/cache sizing, dummy-page fault controls, protection fault controls/status/address/default-address fields, identity aperture/physical offset fields, group real-time classes, reserved-CID bank selection, cache parity controls, and clock/busy controls.
- `VML2_MEM_ECC_*`, `VML2_WALKER_MEM_ECC_*`, and `UTCL2_MEM_ECC_*`: ECC index, injection/control, count, write-counter, test-FUE, and status fields for VML2, VML2 walker, and UTCL2 memories.
- `UTCL2_EDC_MODE` and `UTCL2_EDC_CONFIG`: EDC/FED/FUE behavior and EDC disable fields.
- `MC_VM_L2_PERFCOUNTER[0-7]_CFG`, `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO`, and `MC_VM_L2_PERFCOUNTER_HI`: VM L2 performance counter programming and result fields.
- `VM_CONTEXT0_CNTL` through the first part of `VM_CONTEXT10_CNTL`: VM context enable, page-table depth/block size, retry behavior, and per-fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults. Contexts 0-9 are complete in this chunk; context 10 is incomplete at the end.

## Control Flow

There is no runtime control flow in this header slice. Its constants affect control flow indirectly when MMHUB driver code reads a register value, updates selected fields, and writes the value back.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes `mmhub_1_7_offset.h` and this `mmhub_1_7_sh_mask.h` header.
2. Code reads or prepares a register value using SOC15 MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or offset variants.
3. Helpers such as `REG_SET_FIELD(tmp, VM_L2_CNTL, ENABLE_L2_CACHE, 1)` expand to this header's `VM_L2_CNTL__ENABLE_L2_CACHE_MASK` and `VM_L2_CNTL__ENABLE_L2_CACHE__SHIFT`.
4. The updated value is written back to hardware, or RAS/performance infrastructure uses `SOC15_REG_FIELD` entries to locate error counters and status bits.

Within the visible consumer, the fields from this chunk participate in VM L2 cache setup, TLB/cache invalidation, VM context programming, protection fault policy, clock-gating and memory light-sleep controls, and RAS counter/status reporting.

## State And Data Effects

- The chunk itself has no mutable software state and performs no IO.
- The constants describe hardware state layout for MMHUB registers. Incorrect values affect how later driver code interprets or modifies hardware state.
- Visible state domains include MMHUB ECC/EDC and RAS status, L1/L2 TLB status, ATC L2 cache and translation behavior, PCTL0 power/deep-sleep state, VM L2 cache/invalidation/protection-fault state, VM context enable/fault policy, and performance counter programming/results.
- Many blocks expose status bits (`BUSY`, `FOUND_PARITY_ERRORS`, `UCE`, `FED`, `MORE_FAULTS`) alongside control bits (`ENABLE_*`, `CLEAR_*`, `BYPASS`, `FORCE_*`, `INVALIDATE_*`). Consumers must respect which fields are write controls versus readback status.
- Several register families are repeated with identical field layouts across instances or memories, such as L1 TLB status registers 0-7, PCTL0 slices 0-5, ATC/L2/MC performance counter configs, and VM contexts. The repetition is part of the hardware ABI.

## Dependencies

- Direct local consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this file and the matching `mmhub_1_7_offset.h`.
- The matching offset header provides `reg...` register addresses; this chunk only provides field masks and shifts.
- The macros depend on SOC15 register helper conventions from the AMDGPU driver, especially token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_FIELD`, and register access helpers such as `RREG32_SOC15` and `WREG32_SOC15`.
- MMHUB RAS code paths in `mmhub_v1_7.c` use visible `MMEA5_EDC_CNT3` and `MMEA5_ERR_STATUS` fields in error counter/status tables.
- VM/GMC initialization paths in `mmhub_v1_7.c` use visible `VM_L2_CNTL`, `VM_L2_CNTL2`, `VM_L2_CNTL3`, `VM_L2_CNTL4`, `VM_L2_PROTECTION_FAULT_CNTL`, `VM_L2_PROTECTION_FAULT_CNTL2`, `VM_L2_PROTECTION_FAULT_STATUS`, and `VM_CONTEXT*_CNTL` fields.
- Clock-gating and memory light-sleep paths use visible `ATC_L2_MISC_CG` field masks.
- Closely related generated MMHUB and GC headers define similar field names with ASIC-specific prefixes or bit layouts; this file must remain aligned to MMHUB 1.7 rather than being normalized to another ASIC version.

## Risks And Invariants

- Exact macro spelling is an ABI for token-pasting helper macros. Renaming a register, field, `__SHIFT`, or `_MASK` token can break compilation even when the numeric value is unchanged.
- Shift/mask pairs must stay consistent. A mask that does not match its shift and field width can silently corrupt unrelated bits during `REG_SET_FIELD` updates.
- Many control registers contain adjacent one-bit and multi-bit fields. Off-by-one shifts in VM fault handling, cache invalidation, or ECC injection controls can enable interrupts, default-fault behavior, or test injection unexpectedly.
- Status and clear bits should not be treated interchangeably. Fields such as `CLEAR_ERROR_STATUS`, `CLEAR_ALL`, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, and performance-counter `CLEAR` fields are command-like bits, while `BUSY`, `UCE`, `FED`, and parity/fault status fields are readback state.
- The repeated PCTL0 slice and VM context layouts invite copy/paste mistakes. Contexts 0-9 have identical visible layouts, and context 10 begins the same pattern, but this chunk does not include all of context 10's masks.
- Full-width masks such as `0xFFFFFFFFL` are intentional for address/data/counter fields. Validation scripts should not flag them as overly broad without register-specific context.
- `VM_L2_MM_GROUP_RT_CLASSES` expands 32 one-bit group fields across the word, while `ATC_L2_MM_GROUP_RT_CLASSES` uses a single full-width `GROUP_RT_CLASS` field. Treating similarly named RT-class registers as structurally identical would be wrong.
- This is a generated header. Manual edits risk diverging from the hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this range contain the start of `MMEA5_DSM_CNTL2`, including earlier field shifts. This chunk starts at `GMIWR_CMDMEM_SELECT_INJECT_DELAY__SHIFT`, so `MMEA5_DSM_CNTL2` is only partially visible here.
- The comment `//MMEA5_DSM_CNTL2B` appears with no fields in this chunk. Whether the register has no generated fields or fields appear elsewhere cannot be resolved from this slice alone.
- Lines after this range contain the rest of `VM_CONTEXT10_CNTL`, beginning after `VM_CONTEXT10_CNTL__PDE0_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK`, plus subsequent VM context registers and the remainder of the header.
- Register offsets, base-instance mapping, and absolute MMIO addresses are outside this chunk in `mmhub_1_7_offset.h` and SOC15 base-address machinery.
- Enumerated meanings for field values, for example performance event numbers, cache invalidate modes, DED modes, page-table depths, VM fault classes, and fragment sizes, are not defined in this chunk.
- Runtime ordering requirements for programming cache, TLB, PCTL, ECC, and VM context fields are established by AMDGPU MMHUB/GMC code, not by this generated mask header.
