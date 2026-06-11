## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is an AMDGPU hardware register bitfield header for NBIO 7.2.0, specifically shift and mask definitions for PCIe/BIF root-complex configuration spaces. It contains no functions or data objects, only preprocessor constants guarded by `_nbio_7_2_0_SH_MASK_HEADER`.

Important symbols follow a generated naming convention:

- `BIF_CFG_DEV0_RC_*__FIELD__SHIFT` and `*_MASK` define bit positions and masks for device 0 root-complex config registers.
- `BIF_CFG_DEV1_RC_*__FIELD__SHIFT` and `*_MASK` repeat the same register layout for device 1.
- Covered areas include PCI config header fields, BARs, bridge windows, interrupt lines, power management capability, PCIe capability, MSI, subsystem ID, vendor-specific extended capabilities, virtual channels, serial number, AER, ACS, data-link feature, 16 GT/s PHY/equalization, and lane margining/equalization controls.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO register access code that also knows register addresses from companion `*_offset.h` or similar headers. Consumers combine these constants with MMIO/config-space reads and writes, typically by masking and shifting fields.

Integration role is ABI-adjacent hardware tooling: these macros encode the hardware/software contract for NBIO register layouts. Any driver code using them depends on exact bit positions matching the ASIC register specification.

Risks:

- The file is generated-style and highly repetitive; hand edits are error-prone.
- Shift/mask mismatches would silently corrupt register programming.
- Several reserved fields are exposed as full masks, so consumers must avoid writing reserved bits unless hardware docs require it.
- The provided chunk is partial and ends mid-definition at `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS__TLP_PREFIX_BLOCKED_ERR_STATUS_MASK`, so the complete header may contain additional fields and closing guards not visible here.

Study notes: treat this as a lookup table, not logic. Read it alongside the matching address/offset header and the code performing register writes. The `DEV0` and `DEV1` blocks appear structurally mirrored, so differences between them are worth checking carefully when debugging NBIO or PCIe behavior.
