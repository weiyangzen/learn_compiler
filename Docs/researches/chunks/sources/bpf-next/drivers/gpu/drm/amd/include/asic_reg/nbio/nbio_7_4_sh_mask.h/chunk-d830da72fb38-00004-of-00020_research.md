## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

Partial generated-style AMDGPU ASIC register mask header for NBIO 7.4 PCIe/BIF configuration space. This chunk defines preprocessor constants for bit shifts and masks, not executable logic. Consumers use these macros to extract, set, or test fields in memory-mapped/config-space register values.

Important symbol families visible here:

- `BIF_CFG_DEV0_SWDS0_*`: PCIe downstream/switch/device 0 configuration fields, including link control/status, slot capability/control/status, MSI, VSEC, virtual channel, AER, ACS, data link feature, 16GT PHY, lane equalization, and lane margining registers.
- `BIF_CFG_DEV0_EPF0_VF0_0_*`: endpoint function 0 virtual function 0 PCI config fields, covering standard PCI header registers, BARs, PCIe capabilities, MSI/MSI-X, VSEC, AER, ATS, and ARI.
- `BIF_CFG_DEV0_EPF0_VF1_0_*`: same pattern for virtual function 1, beginning with PCI header, PCIe capability, MSI/MSI-X, VSEC, and AER fields before the chunk truncates.

The file encodes PCI/PCIe ABI-relevant layouts: command/status bits, capability-list pointers, BAR masks, PCIe link speed/width fields, error-reporting bits, MSI/MSI-X table/PBA layout, ATS/ARI control, ACS controls, 8GT/16GT equalization, and per-lane margining/equalization controls. Most definitions follow a strict naming convention: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the field mask.

Dependencies are implicit C preprocessor use only. The macros are expected to be included by AMD DRM/NBIO code that already knows register addresses and access methods. This chunk provides masks for fields, but not register offsets, accessors, types, or synchronization rules.

Integration role: this header is a low-level hardware contract layer between AMDGPU driver code and NBIO/PCIe configuration registers. It likely pairs with adjacent offset headers or generated register-definition files. Correctness matters because higher-level driver code may use these constants for VF configuration, PCIe link management, interrupt setup, error handling, and SR-IOV/virtualization-related PCI capability exposure.

Risks and cautions:

- These constants mirror hardware/firmware register layouts; manual edits are high risk.
- Many repeated blocks differ only by target prefix such as `SWDS0`, `EPF0_VF0_0`, and `EPF0_VF1_0`; copy/paste or generation errors would be hard to detect by inspection.
- Several masks use full-width values like `0xFFFFFFFFL`; callers must preserve intended register width and avoid sign/width surprises when mixing with wider integer types.
- Reserved fields are explicitly maskable in places; writing reserved bits can be unsafe unless the surrounding driver code preserves existing values.
- The chunk starts and ends mid-file, so include guards, register offset definitions, and later VF1 AER fields are not visible here.

Study notes: read this as a generated register-field catalog rather than hand-authored logic. Group macros by prefix first, then by PCIe capability area. For behavior, search call sites for the exact macro names and inspect whether callers use read-modify-write helpers, mask/shift helpers, or raw bit operations.
