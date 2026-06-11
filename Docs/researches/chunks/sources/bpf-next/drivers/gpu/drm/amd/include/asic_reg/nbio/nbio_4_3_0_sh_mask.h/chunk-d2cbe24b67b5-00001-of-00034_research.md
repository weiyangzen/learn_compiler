## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Partial generated AMDGPU register field header for NBIO 4.3.0. This chunk defines C preprocessor constants for register bit shifts and masks, not executable logic. The naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the bit mask, usually as 32-bit `L` constants.

Important visible register groups:

- `BIF_BX0_*`: PCIe index/data indirect access, BIOS/SBIOS/driver/FW scratch registers, MMIO CAM address/remap controls, bus controls, reset/link training, interrupts, doorbell controls, frame-buffer access, ring-buffer controls, HDP flush/remap, and NBIF graphics address LUT.
- `RCC_DWN_DEV0_*`, `RCC_DWNP_DEV0_*`, `RCC_EP_DEV0_*`: downstream/upstream/endpoint PCIe controls for config decode, error reporting, AER, LTR, power management, DPA, requester ID, link speed Gen2-Gen5 straps, and PCIe RX/TX behavior.
- `RCC_DEV0_*`: RCC-level controls for SR-IOV invalid access interrupts, BACO, resets, VDM support, margining parameters, GPU IOV regions, host VM enable, console IOV mode, peer register/framebuffer mappings, bus numbering, link control, and arbitration.
- `RCC_DEV0_EPF0_GFXMSIX_*`: MSI-X vector table fields for vectors 0-3 and pending-bit array.
- `RCC_STRAP0_*`: extensive strap fields governing PCIe capabilities, device/vendor IDs, BAR sizing, SR-IOV, ATS/PASID/page request, ACS/AER/ARI, DPA, MSI/MSI-X, power management, link speeds including Gen5/32GT, lane equalization, reset timing, and port/function capabilities.
- `BIF_BX_PF0_*` and visible `VF0` equivalents: PF/VF BME status, atomic error logs, doorbell self-ring GPA apertures, HDP coherency flush controls, GPU HDP flush request/done bits, transaction pending flags, LUT bypass, and VF mailbox registers.
- `GDC0_*`: SHUB register interface, doorbell status, ATDMA/S2A arbitration and weights.

Dependencies are entirely compile-time: consumers include this header to compose register values with masks/shifts. It depends on matching address/offset definitions elsewhere, likely companion `*_d.h` or `*_offset.h` headers, because this file only gives field layout and not register addresses. The include guard is `_nbio_4_3_0_SH_MASK_HEADER`.

Integration role: this is ABI/hardware-contract material for AMDGPU NBIO programming. Driver code can use these constants to set or test specific hardware fields without hard-coded bit numbers. The file is especially relevant to PCIe configuration, virtualization/SR-IOV, doorbell routing, interrupt setup, HDP cache flush synchronization, and device capability strap interpretation.

Risks and sharp edges:

- Values are hardware ABI definitions; accidental edits can silently break register programming.
- Many registers have PF/VF-specific near-duplicates. Mixing PF and VF macro prefixes can target the wrong access path.
- Several masks cover multi-bit fields; users must shift field values before masking or use established local helper macros if available.
- Some fields are status/clear pairs in the same register, such as BME and atomic error logs; write semantics may be non-obvious from this header alone.
- This is only chunk 1 of 34, so the file is incomplete here. Do not assume all NBIO 4.3.0 fields or the closing `#endif` are visible.

Study notes: read macro names by block first, then by register. The address-block comments are the best map of hardware domains. For practical use, pair this file with the corresponding register address definitions and call sites that perform `RREG32/WREG32` or equivalent AMDGPU register access.
