# Chunk Research: chunk_0efe4c6eb1ab_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Line range: 7202-7228

## Scope

This chunk is the final 27-line tail of the generated MMHUB 3.0.2 shift/mask header. It starts in the middle of the `MMMC_VM_MX_L1_TLB_CNTL` field definitions, covers the `mmhub_mmutcl2_mmvml2pspdec` address block, and closes the include guard with the file's final `#endif`.

The content is preprocessor-only register metadata. It defines no C functions, structs, enums, or runtime statements. The visible constants describe bit positions and bit masks for MMHUB L1 TLB control, VMID translation bypass/GPA mode, GPUVA VMID translation assist enablement, and default translation-fault physical-page attributes.

## APIs And Data Defined

- `MMMC_VM_MX_L1_TLB_CNTL__ECO_BITS_MASK` is `0x00000780L`, matching the `ECO_BITS` field that starts at bit 7 in the previous chunk.
- `MMMC_VM_MX_L1_TLB_CNTL__MTYPE_MASK` is `0x00003800L`, matching the `MTYPE` memory-type field that starts at bit 11 in the previous chunk.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__TRANS_BYPASS_VMIDS__SHIFT` and `_MASK` define a low 16-bit VMID bitmap at bits 0-15.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__GPA_MODE_VMIDS__SHIFT` and `_MASK` define a high 16-bit VMID bitmap at bits 16-31.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE__SHIFT` and `_MASK` define a single enable bit at bit 0.
- `MMUTC_TRANSLATION_FAULT_CNTL0__DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB__SHIFT` and `_MASK` define a full 32-bit low address field.
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_PHYSICAL_PAGE_ADDRESS_MSB__SHIFT` and `_MASK` define a 4-bit high address field at bits 0-3.
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_IO`, `DEFAULT_SPA`, and `DEFAULT_SNOOP` shifts/masks define one-bit fault-default attributes at bits 4, 5, and 6.

The matching register offsets live in `mmhub_3_0_2_offset.h`: `regMMMC_VM_MX_L1_TLB_CNTL` at `0x0873`, `regMMUTCL2_TRANSLATION_BYPASS_BY_VMID` at `0x0a14`, `regMMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL` at `0x0a17`, `regMMUTC_TRANSLATION_FAULT_CNTL0` at `0x0a1a`, and `regMMUTC_TRANSLATION_FAULT_CNTL1` at `0x0a1b`, all with base index `0`.

## Control Flow

There is no direct control flow in this chunk. The macros influence driver behavior through token-pasting field helpers such as `REG_SET_FIELD`, paired with MMIO helpers such as `RREG32_SOC15` and `WREG32_SOC15`.

Visible consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` use the `MMMC_VM_MX_L1_TLB_CNTL` field macros during MMHUB setup and teardown:

- `mmhub_v3_0_2_init_tlb_regs()` reads `regMMMC_VM_MX_L1_TLB_CNTL`, enables the L1 TLB, sets system access mode, enables advanced driver model, clears unmapped system-aperture access, clears `ECO_BITS`, sets `MTYPE`, then writes the register back.
- The disable path reads the same register and clears `ENABLE_L1_TLB` and `ENABLE_ADVANCED_DRIVER_MODEL`.

No direct in-tree consumer was visible in this search for the `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`, or `MMUTC_TRANSLATION_FAULT_CNTL*` names, but they remain part of the generated register API and may be consumed by platform-specific code, future code, diagnostics, or out-of-tree users.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers of `MMMC_VM_MX_L1_TLB_CNTL` affect MMHUB address-translation state, including whether the L1 TLB is enabled, how system access is handled, whether the advanced driver model is active, and which memory type is programmed.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` fields describe per-VMID control bitmaps. If programmed by consumers, they can make selected VMIDs bypass translation or use GPA mode.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE` describes a control bit for GPUVA/VMID translation assist state.
- `MMUTC_TRANSLATION_FAULT_CNTL0` and `MMUTC_TRANSLATION_FAULT_CNTL1` together describe the default physical page address and attributes used when translation fault handling falls back to a default mapping.
- The closing `#endif` terminates the header guard opened near the top of the file, so every macro in the full header depends on this line for normal guarded inclusion.

## Dependencies

- This file is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h`, which provides register addresses for the shift/mask macros.
- Field-setting helpers depend on the exact naming convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` includes the MMHUB 3.0.2 register headers through the normal AMDGPU register stack and uses these names through SOC15 MMIO helpers.
- Related generated headers for MMHUB 3.0.0, 3.0.1, and 3.3.0 contain near-identical definitions for these fields, indicating this chunk is part of a repeated ASIC register-map contract rather than hand-authored logic.

## Risks And Invariants

- The masks and shifts must remain numerically consistent. A mismatch between a field's shift and mask would make `REG_SET_FIELD` style helpers clear or update the wrong bits.
- The `MMMC_VM_MX_L1_TLB_CNTL` definitions are split across chunks. This chunk contains only the trailing masks for `ECO_BITS` and `MTYPE`; any review of the full register requires the previous chunk's shifts and earlier masks.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` partitions all 32 bits into two 16-bit VMID bitmaps. Overlap or a width change would alter per-VMID translation behavior.
- `MMUTC_TRANSLATION_FAULT_CNTL1` uses bits 0-6 only. The high address field and attribute bits must not overlap because they jointly construct a default fault mapping.
- The constants use `L` suffixed 32-bit-style literals. Changing literal spelling or macro names can break generated-header compatibility and token-pasting users even if the intended values are unchanged.
- Removing or moving the final `#endif` would break the include guard for the entire `mmhub_3_0_2_sh_mask.h` header.

## Unresolved Cross-Chunk References

- The beginning of `MMMC_VM_MX_L1_TLB_CNTL`, including its register comment, field shifts, and earlier masks, is immediately before this requested line range.
- The include guard name and license/header prologue are outside this chunk near the top of the file.
- The actual MMIO register offsets are outside this file in `mmhub_3_0_2_offset.h`.
- The semantics of `GPA_MODE_VMIDS`, translation assist, and translation fault defaults cannot be fully confirmed from this header alone; authoritative behavior is in hardware documentation and any consuming driver code outside this chunk.
- Any generated-source database used to produce the MMHUB 3.0.2 register map is not visible here, so this chunk can verify local shape and consumers but not the upstream reason for each field.
