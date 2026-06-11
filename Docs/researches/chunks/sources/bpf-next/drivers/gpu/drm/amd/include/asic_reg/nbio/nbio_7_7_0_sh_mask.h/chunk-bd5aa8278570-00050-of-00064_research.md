## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated AMDGPU register bitfield header for NBIO 7.7.0. It defines `*_SHIFT` and `*_MASK` constants used by driver code to construct, extract, and update hardware register fields without hard-coded bit positions. The visible portion covers NBIO/RCC/BIF/GDC/PCIe configuration blocks, including bus numbering, peer frame-buffer offsets, link control, doorbells, virtual-function controls, BACO power states, HDP coherency flush/invalidate requests, mailbox registers, MSI/MSI-X fields, PCI/PCIe capability registers, and AER error reporting fields.

Important symbol groups include:

- `RCC_DEV0_2_*` and `RCC_DEV0_3_*`: root-complex/client control fields for bus numbers, requester IDs, peer FB offsets, link state handling, LTR latency, arbitration, and PCIe feature/error behavior.
- `BIF_BX2_*`: BIF block fields for MMIO indirect access, bus coherency, interrupts, doorbell routing, FB access, virtual-function enable/status masks, ring-buffer control, BACO entry/exit timers, mailbox indexing, and GPUIOV config sizes.
- `BIF_BX_PF2_*`: PF-specific fields for BME/atomic error logging, self-ring doorbell GPA aperture setup, HDP coherency flush/invalidate control, GPU-engine flush request/done masks, BIF transaction pending status, PF mailbox buffers/control, and VM/HV mailbox signaling.
- `GDC1_*`: GDC/NGDC clock-gating, power-gating, SDP port, ATDMA credit/arbitration, doorbell ranges for SDMA/IH/VCN/RLC/CSDMA, doorbell fencing, and 64-bit doorbell support controls.
- `RCC_DEV0_EPF0_1_GFXMSIX_*`: four MSI-X vector table entries and pending-bit array fields.
- `NB_NBCFG1_*` and `BIFPLR0_2_*`: PCI config-space-style fields for vendor/device IDs, command/status, bridge windows, power management, PCIe capabilities, MSI, VSEC, VC resources, device serial number, and AER uncorrectable error status/mask/severity.

Dependencies are entirely preprocessor-level: this file supplies constants and does not include functions, types, or executable logic in the visible chunk. Consumers are expected to combine masks and shifts with AMDGPU register access helpers elsewhere. The suffix convention matters: `__FIELD__SHIFT` gives the low bit position, while `__FIELD_MASK` gives the positioned bit mask.

Integration role: this header is part of the low-level ABI between the AMDGPU kernel driver and ASIC register definitions. Driver code can use these names when programming NBIO/BIF/PCIe registers for initialization, virtualization/SR-IOV, interrupt routing, power management, peer/FB addressing, and error handling. Because these constants encode hardware layout, correctness depends on matching the target ASIC register spec.

Risks and gotchas:

- This is a partial chunk; it begins mid-definition and ends mid-symbol at `BIFPLR0_2_PCIE_UNCORR_ERR_SEVERITY__SURPDN_`, so surrounding include guards, complete register coverage, and any generated-file metadata are not visible.
- Masks use `L` suffixes and include 16-bit, 32-bit, and full-width values; callers must use appropriately sized integer types to avoid truncation or sign/format surprises.
- Many registers expose write-clear/status/control semantics by naming only, such as `CLEAR_*`, `*_STATUS`, `*_DISABLE`, and `*_REQ/_DONE`; misuse in consumers can acknowledge or mask hardware events unexpectedly.
- Repeated per-VF fields run from VF0 through VF30 in this chunk, suggesting bit 31 may be reserved or assigned separately depending on register; code should not assume 32 VFs from mask width alone.
- Several fields are reserved or hardware-specific (`RSVD_ENG*`, `RESERVED`, strap/pad controls). These should generally be treated as spec-defined values rather than free scratch bits.

Study notes: read this file as data, not behavior. Useful anchors are the `// addressBlock:` comments, which partition the register namespace by hardware block. For any consumer code, verify that it uses the right prefix for the intended instance (`BIF_BX2`, `BIF_BX_PF2`, `GDC1`, `BIFPLR0_2`, etc.) and that field updates preserve unrelated bits with mask/shift operations.
