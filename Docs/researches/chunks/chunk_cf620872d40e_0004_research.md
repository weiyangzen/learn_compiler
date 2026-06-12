# Chunk Research: chunk_cf620872d40e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Line range: 7209-7478

## Scope Overview

This chunk is the final section of the generated AMD MMHUB 3.0.0 shift/mask header. It contains only preprocessor constants: register field shift values and register field masks for late MMUTCL2/MMMC/MM_ATC_L2/MML2TLB register blocks, followed by the closing `#endif` for the header guard opened near the top of the file.

The visible address blocks are:

- Tail of a previous MMUTCL2 block: `MMUTCL2_HARVEST_BYPASS_GROUPS` mask and `MMUTCL2_GROUP_RET_FAULT_STATUS`.
- `mmhub_mmutcl2_mmvmsharedvcdec`: framebuffer, AGP, system aperture, and L1 TLB control fields.
- `mmhub_mmutcl2_mmatcl2pfcntrdec`: ATC L2 performance counter result low/high fields.
- `mmhub_mmutcl2_mmatcl2pfcntldec`: ATC L2 performance counter control fields.
- `mmhub_mmutcl2_mmvml2pspdec`: VMID translation bypass, default translation fault response, and FFBM enable fields.
- `mmhub_mmutcl2_mml2tlbpspdec`: GPUVA VMID translation assist enable.
- `mmhub_mmutcl2_mmatcl2pspdec`: ATC L2 pseudo-IOV mode enable.
- `mmhub_mmutcl2_mml2tlbpfdec`: L2 TLB status, TMZ, translation-assist request/response, and credit safety fields.
- `mmhub_mmutcl2_mml2tlbpldec`: MML2TLB performance counter configuration/control fields.
- `mmhub_mmutcl2_mml2tlbprdec`: MML2TLB performance counter result low/high fields.

## APIs and Contracts

The chunk exposes C preprocessor field constants named in the AMD register-header convention:

- `REG__FIELD__SHIFT` gives the bit offset for a field.
- `REG__FIELD_MASK` gives the aligned bit mask for that field.

These constants are not functions, but they form a compile-time API for AMDGPU register helper macros such as `REG_SET_FIELD(value, REG, FIELD, field_val)` and `REG_GET_FIELD(value, REG, FIELD)`, which concatenate `REG`, `FIELD`, `__SHIFT`, and `_MASK` tokens. A caller must pass the register base name, such as `MMMC_VM_MX_L1_TLB_CNTL`, and field name, such as `ENABLE_L1_TLB`; the helper depends on both matching definitions existing in this header.

Important register contracts in this chunk include:

- Aperture and address range fields:
  - `MMMC_VM_FB_LOCATION_BASE__FB_BASE` and `MMMC_VM_FB_LOCATION_TOP__FB_TOP` occupy bits 23:0.
  - `MMMC_VM_AGP_TOP`, `MMMC_VM_AGP_BOT`, and `MMMC_VM_AGP_BASE` also expose 24-bit fields.
  - `MMMC_VM_SYSTEM_APERTURE_LOW_ADDR__LOGICAL_ADDR` and `MMMC_VM_SYSTEM_APERTURE_HIGH_ADDR__LOGICAL_ADDR` expose 30-bit fields.
- L1 TLB control:
  - `MMMC_VM_MX_L1_TLB_CNTL` defines enable, system access mode, unmapped aperture behavior, advanced driver model, ECO bits, and memory type (`MTYPE`) fields.
- Performance counters:
  - `MM_ATC_L2_PERFCOUNTER0_CFG` and `MM_ATC_L2_PERFCOUNTER1_CFG` share `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields.
  - `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG` share the same counter-control field layout.
  - Both ATC L2 and MML2TLB result-control registers provide counter select, start/stop trigger, enable-any, clear-all, and stop-on-saturate fields.
  - Counter result `*_LO` registers are full 32-bit values, while `*_HI` registers split bits 15:0 as `COUNTER_HI` and bits 31:16 as `COMPARE_VALUE`.
- Translation and fault behavior:
  - `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` splits the low 16 VMID bits for translation bypass and the high 16 bits for GPA mode.
  - `MMUTC_TRANSLATION_FAULT_CNTL0/1` define default physical page address low/high and default IO/SPA/SNOOP attributes.
  - `MMUTCL2_FFBM_ENABLE_CNTL` exposes a single `ENABLE_FFBM` bit.
- GPUVA VMID translation assist:
  - Control has a single enable bit.
  - Request low is a 32-bit address low part; request high packs address high bits, VMID, VFID, VF, GPA mode, read/write/execute permissions, client ID, and request strobe.
  - Response low is a 32-bit address low part; response high packs address high bits, permissions, fragment size, snoop/SPA/IO/TMZ attributes, no-PTE, memory type, memlog, NACK, LLC no-allocate, and ACK.
- Status and safety:
  - `MML2TLB_TLB0_STATUS` has busy, parity-error, and aperture-fault status bits.
  - `MML2TLB_TMZ_CNTL` exposes a single TMZ modulation bit.
  - `MMUTCL2_L2TLB_CREDIT_SAFETY_FETCH_RDREQ` exposes a 10-bit credit value and a write bit.

## Control Flow

There is no executable control flow in the chunk. Preprocessor handling is limited to constant definition and the final `#endif`.

At compile time, including `mmhub_3_0_0_sh_mask.h` makes these constants available to C sources. Downstream control flow appears in users such as `amdgpu/mmhub_v3_0.c`, where MMHUB initialization reads a register, applies fields with `REG_SET_FIELD`, and writes the register back. For example, the L1 TLB setup path programs `MMMC_VM_MX_L1_TLB_CNTL` fields to enable the L1 TLB, select system access mode, enable the advanced driver model, clear ECO bits, and set `MTYPE`; the GART disable path clears `ENABLE_L1_TLB` and `ENABLE_ADVANCED_DRIVER_MODEL`.

## State and Data

This chunk describes hardware register state, not software-owned data structures. The state modeled here includes:

- Memory aperture base/top values for framebuffer and AGP address windows.
- System aperture low/high logical addresses.
- L1 TLB enablement and memory-type policy.
- ATC L2 and MML2TLB performance counter configuration, counter result, trigger, clear, and saturation behavior.
- Per-VMID translation bypass and GPA mode bitmaps.
- Translation fault default physical address and attribute state.
- GPUVA VMID translation assist request/response mailboxes.
- L2 TLB status flags and credit-safety control.

All values are 32-bit register-field constants with `L` suffixes. Multi-register values, such as addresses split into low/high registers or counter results split into low/high words, must be assembled by callers using the sibling offset/default headers and the hardware programming sequence outside this chunk.

## Dependencies

Direct dependencies are minimal because this is a generated header section:

- The enclosing include guard `_mmhub_3_0_0_SH_MASK_HEADER` is opened earlier in the file and closed by the final `#endif` in this chunk.
- Register offsets are not defined here. They are provided by sibling files such as `mmhub_3_0_0_offset.h`, which defines names like `regMMMC_VM_MX_L1_TLB_CNTL`, `regMM_ATC_L2_PERFCOUNTER0_CFG`, `regMMUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_HI`, and `regMML2TLB_PERFCOUNTER_RSLT_CNTL`.
- Reset/default values are not defined here. They are expected from generated default headers when needed.
- Consumers rely on helper macros in AMDGPU headers, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- The only in-tree direct include found for this exact header is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.c`; other MMHUB versions carry parallel generated mask headers with similar names and layouts.

## Risks and Edge Cases

- Because helper macros build symbol names by token concatenation, any typo or mismatch between register/field spellings in code and this header becomes a compile-time failure.
- The masks do not enforce valid semantic ranges for field values. `REG_SET_FIELD` masks after shifting, so oversized field values can be silently truncated to the field width.
- The meaning of many fields is hardware-defined and not documented in this chunk. Names such as `GPA`, `NACK`, `MEMLOG`, `FFBM`, `TMZ_MODULATION`, and `MTYPE` require hardware documentation or surrounding driver code to interpret correctly.
- Address fields are split and partially masked. Callers must apply the correct hardware granularity and shifting rules before writing address base/top/default registers.
- `MMMC_VM_MX_L1_TLB_CNTL__MTYPE_MASK` is `0x00003800L` for MMHUB 3.0.0, while newer generated MMHUB headers may define different widths. Cross-version code must include the correct ASIC-specific mask header.
- Status fields such as `MML2TLB_TLB0_STATUS__FOUND_PARITY_ERRORS` and `FOUND_APERTURE_FAULTS` expose bits but do not indicate clear-on-read, write-one-to-clear, or sticky behavior here.
- The final `#endif` makes this chunk structurally coupled to the beginning of the file. Removing or moving it would break the whole header guard, not just this register block.

## Unresolved Cross-Chunk References

- The beginning of `MMUTCL2_HARVEST_BYPASS_GROUPS` appears before line 7209; this chunk only contains its mask line, so the matching `__SHIFT` definition is in the previous chunk.
- The header guard declaration and all earlier address blocks are outside this chunk.
- Register offsets and base indices are in `mmhub_3_0_0_offset.h`, not in this chunk.
- Default values are in separate generated default headers, not in this chunk.
- Behavioral initialization, suspend/resume, GART enable/disable, and performance-counter usage are in AMDGPU C sources, primarily `mmhub_v3_0.c` for this exact header.
- Hardware semantics for PSP-decoded blocks, pseudo-IOV mode, FFBM, GPUVA VMID translation assist protocol, credit safety writes, and fault defaults are not defined by the mask constants themselves.
