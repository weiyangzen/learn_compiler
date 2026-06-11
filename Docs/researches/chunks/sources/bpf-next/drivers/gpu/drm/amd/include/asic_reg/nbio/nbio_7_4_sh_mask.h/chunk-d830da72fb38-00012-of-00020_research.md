## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style ASIC register bitfield header for AMD NBIO 7.4 PCIe/BIF configuration space. It defines only C preprocessor constants: `__SHIFT` and `_MASK` macros for extracting or composing fields in hardware registers. No functions, structs, includes, or executable logic are visible.

Important visible groups:

- `BIF_CFG_DEV0_EPF0_0_*`: extended PCIe capability fields for endpoint/function 0, including AER error status/masks/severity, BAR resize controls, power budget, DPA, secondary PCIe link controls, ACS/ATS/PRI/PASID, multicast, LTR, ARI, SR-IOV, TPH, data link feature, 16GT PHY/equalization, lane margining, VF resize BARs, and AMD GPU IOV vendor-specific registers.
- `BIF_CFG_DEV0_EPF1_0_*`: beginning of endpoint/function 1 PCI config fields, including vendor/device IDs, PCI command/status, class/revision/header/BIST, BARs, adapter IDs, capability pointers, power management, PCIe capability, MSI/MSI-X, vendor-specific capability, and VC resource registers.
- Repeated capability-list pattern: `CAP_ID`, `CAP_VER`, `NEXT_PTR` with masks like `0x0000FFFFL`, `0x000F0000L`, `0xFFF00000L`.
- Repeated lane patterns for lanes 0-15: equalization, 16GT presets, and margining control/status fields.
- GPU IOV vendor-specific fields expose VF/PF state: interrupt enables/status, soft PF FLR, HVVM mailbox bits, VF framebuffer size/offset slots `VF0_FB` through visible `VF30_FB`, scheduler DWORD arrays for UVD/VCE/GFX/UVD1, and P2P-over-XGMI enable masks.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO register access code that already knows register addresses and performs MMIO or PCI config reads/writes. The macros provide ABI-relevant bit layout constants, not accessors. The visible file depends on consumers using matching address headers or register names elsewhere; those are not shown in the chunk.

Integration role: it is a low-level hardware contract layer. Driver code can combine a register value with `*_MASK` and `*_SHIFT` to decode fields, or construct writes by shifting values into masked positions. The EPF0 portion covers advanced PCIe and virtualization features; the EPF1 portion begins a second function’s PCI configuration map.

Risks and gotchas:

- The chunk starts mid-definition and ends truncated at `#define BIF_CFG_DEV0`, so this is not a complete file view.
- These constants must match silicon documentation exactly; a wrong mask or shift can silently program hardware incorrectly.
- Many fields are reserved or capability/status bits. Writing reserved masks such as `RESERVED_MASK` would be risky unless the consuming code preserves existing values.
- Several macros have doubled names like `*_MASK_MASK`, which is intentional from the register/field naming convention but easy to misread.
- Full-width masks use `0xFFFFFFFFL`; consumers should use compatible unsigned-width types to avoid sign-extension or narrowing surprises.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For a value `reg`, decode with `(reg & FIELD_MASK) >> FIELD_SHIFT`. For writes, preserve unrelated bits unless the register semantics say otherwise. The dense repetition suggests this file is generated from an ASIC register database, so edits should normally happen at the source generator/spec level rather than by hand.
