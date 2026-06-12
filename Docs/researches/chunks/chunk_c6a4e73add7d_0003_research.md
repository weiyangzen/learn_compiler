# Chunk Research: chunk_c6a4e73add7d_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Line range: 4937-5125

## Scope

This chunk is the final slice of the generated AMD MMHUB 1.7 register-offset header. It finishes VM context page-table end-address definitions, defines the complete `mmhub_utcl2_vmsharedhvdec` block, defines the `mmhub_utcl2_vmsharedpfdec` block, starts and completes the visible `mmhub_utcl2_vmsharedvcdec` block, and closes the header guard with `#endif`.

There is no executable C code in this range. The exported surface is a set of preprocessor constants consumed by AMDGPU register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` in source files that include `mmhub/mmhub_1_7_offset.h`.

## APIs and Exports

- `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32_BASE_IDX`, `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_HI32`, `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_HI32_BASE_IDX`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32_BASE_IDX`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, and `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32_BASE_IDX`: finish the register-offset exports for VM context 14 and 15 page-table end addresses. The first macro in this chunk is only the `_BASE_IDX` partner for an offset macro defined immediately before the chunk.
- `mmhub_utcl2_vmsharedhvdec` block, base address `0x6b380`: exports hypervisor/shared virtual-function registers. It includes `regMC_VM_FB_SIZE_OFFSET_VF0` through `regMC_VM_FB_SIZE_OFFSET_VF15`, four-entry MARC base/relocation/length low and high registers, `regVM_PCIE_ATS_CNTL`, `regVM_PCIE_ATS_CNTL_VF_0` through `regVM_PCIE_ATS_CNTL_VF_15`, `regMC_SHARED_ACTIVE_FCN_ID`, and `regMC_VM_XGMI_GPUIOV_ENABLE`. Every macro has a corresponding `_BASE_IDX` value of `0`.
- `mmhub_utcl2_vmsharedpfdec` block, base address `0x6b290`: exports physical-function/shared VM aperture and steering registers: `regMC_VM_FB_OFFSET`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_LSB`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_MSB`, `regMC_VM_STEERING`, `regMC_SHARED_VIRT_RESET_REQ`, `regMC_MEM_POWER_LS`, cacheable DRAM aperture start/end/control, APT control, local HBM aperture start/end/lock control, `regUTCL2_CGTT_CLK_CTRL`, XGMI LFB control/size, and `regMC_VM_HOST_MAPPING`.
- `mmhub_utcl2_vmsharedvcdec` block, base address `0x6b300`: exports visible client/common VM aperture registers used by the MMHUB setup path: `regMC_VM_FB_LOCATION_BASE`, `regMC_VM_FB_LOCATION_TOP`, `regMC_VM_AGP_TOP`, `regMC_VM_AGP_BOT`, `regMC_VM_AGP_BASE`, `regMC_VM_SYSTEM_APERTURE_LOW_ADDR`, `regMC_VM_SYSTEM_APERTURE_HIGH_ADDR`, and `regMC_VM_MX_L1_TLB_CNTL`, again with `_BASE_IDX` values of `0`.
- Header guard closure: line 5125 closes `_mmhub_1_7_OFFSET_HEADER`.

## Control Flow

This chunk has no runtime branches, calls, loops, or functions. Its control-flow effect is entirely at preprocessing time:

1. Including translation units receive numeric constants for MMHUB 1.7 register offsets.
2. Register access macros in the including C files combine these constants with SOC15 IP block information and instance/base-index metadata.
3. The final `#endif` terminates the include guard opened at the start of the file, preventing duplicate macro definitions on repeated inclusion.

The visible consumer pattern is linear MMHUB initialization code. For example, `amdgpu/mmhub_v1_7.c` includes this header, then uses `regMC_VM_FB_LOCATION_BASE`, `regMC_VM_FB_LOCATION_TOP`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_LSB`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_MSB`, and `regMC_VM_MX_L1_TLB_CNTL` in frame-buffer, system-aperture, and TLB setup routines.

## State and Data Model

- The macros represent hardware register address state, not software-owned mutable state.
- The offset values are small register indices such as `0x0cab`, `0x0cc0`, and `0x0d1d`. They are not the literal MMIO byte addresses shown in the `base address` comments; the SOC15 register access layer interprets them relative to MMHUB IP block metadata.
- All `_BASE_IDX` macros in this chunk are `0`. This matters because similar register names in other IP headers may use a different base index, so consumers must include the ASIC/IP-specific offset header that matches the selected hardware block.
- The virtual-function register runs are ordered and contiguous: `regMC_VM_FB_SIZE_OFFSET_VF0`..`VF15` map to `0x0ce0`..`0x0cef`, and `regVM_PCIE_ATS_CNTL_VF_0`..`VF_15` map to `0x0d0c`..`0x0d1b`.
- The MARC register groups are four-wide and split by low/high halves: base low `0x0cf1`..`0x0cf4`, base high `0x0cf5`..`0x0cf8`, relocation low `0x0cf9`..`0x0cfc`, relocation high `0x0cfd`..`0x0d00`, length low `0x0d01`..`0x0d04`, and length high `0x0d05`..`0x0d08`.

## Dependencies

- This header depends on the include guard and license/header prologue from earlier lines in the same file.
- Runtime consumers depend on AMDGPU SOC15 register helpers from the driver, especially `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET`.
- Bitfield manipulation for registers exported here depends on the companion mask/header file `mmhub/mmhub_1_7_sh_mask.h`. For instance, `mmhub_v1_7.c` reads `regMC_VM_FB_LOCATION_BASE` and applies `MC_VM_FB_LOCATION_BASE__FB_BASE_MASK`, and it updates `regMC_VM_MX_L1_TLB_CNTL` through `REG_SET_FIELD`.
- The specific register meanings depend on MMHUB 1.7 hardware documentation and generated register databases. This chunk only supplies names, offsets, and base-index metadata.
- Comparable names appear in other ASIC register headers such as `mmhub_1_8_0_offset.h` and `gc_9_4_*_offset.h` with different offsets and sometimes different `_BASE_IDX` values, so include selection is part of the ABI contract.

## Risks and Edge Cases

- The chunk begins in the middle of a macro pair: `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32` is defined on line 4936, while its `_BASE_IDX` partner is line 4937. A chunk merge must preserve that cross-boundary pairing.
- Because this is a generated register header, hand edits are high risk. An incorrect offset can silently route MMIO reads or writes to the wrong hardware register.
- Reusing a register name from the wrong ASIC/IP header would compile but target the wrong offset or base index. The duplicated names across MMHUB and GC headers make include ordering and ASIC-version selection important.
- The virtual-function arrays are encoded as individually named macros rather than indexed arrays. Callers that derive offsets arithmetically must preserve the visible contiguity assumptions and should not assume every future ASIC keeps identical spacing.
- The PF, VF/hypervisor, and visible-client blocks are not sorted by increasing offset in the file. Code generators or auditors that assume monotonic offset order across address blocks may misclassify this final section.
- The close of the header guard is in this chunk. Dropping or duplicating it during generation, concatenation, or chunk merging would break includes for the entire file.

## Unresolved Cross-Chunk References

- Lines before this range define the opening include guard, earlier MMHUB address blocks, and most VM context page-table start/end register macros. This chunk cannot fully describe the VM context register set without chunks 1 and 2.
- `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32` is defined at line 4936, immediately outside this chunk. Its `_BASE_IDX` partner is visible here, so the full export pair spans chunks 2 and 3.
- The generated source of truth for these offsets is not present in this chunk. Validating whether the offset numbers match silicon requires the upstream register database or AMD hardware specification.
- The companion bit masks and field definitions in `mmhub_1_7_sh_mask.h` are outside this chunk; only offsets are visible here.
- Driver behavior that uses these macros, particularly SR-IOV VF/PF handling, XGMI GPUIOV enablement, PCIe ATS controls, and MARC programming, is outside this header slice. Local search shows common aperture and TLB macros consumed in `amdgpu/mmhub_v1_7.c`, but most HV/PF virtualization-specific macros are not directly exercised in the inspected consumer file.
