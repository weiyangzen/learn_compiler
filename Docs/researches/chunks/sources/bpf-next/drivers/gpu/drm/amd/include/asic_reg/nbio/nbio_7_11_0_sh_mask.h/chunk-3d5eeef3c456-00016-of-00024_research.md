## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for PCIe configuration-space capabilities in the NBIO/BIF block. There is no executable logic here; its purpose is to let driver code read, write, and compose hardware register values without hard-coding bit positions.

Important visible symbol families include:

- `BIF_CFG_DEV1_RC0_*`: root-complex/device-1 PCIe capability fields, including AER uncorrectable/correctable error status, masks, severity, root error command/status, TLP header logs, ACS, DLF, 16GT PHY/link status, lane equalization, lane margining, and reset-timing records.
- `BIF_CFG_DEV1_EPF0_0_*`: endpoint-function-0 PCI config fields, including vendor/device IDs, command/status, BARs, subsystem IDs, PM capability, PCIe capability, MSI/MSI-X, SATA capability, vendor-specific capability, VC resources, AER, BAR sizing control, power budgeting, DPA, PASID, LTR, ARI, ACS, DLF, 16GT link/equalization, and lane margining.
- Each field generally has a `__SHIFT` and `__MASK` macro. Example pattern: `...__FIELD__SHIFT` gives the low bit index, while `...__FIELD_MASK` gives the pre-shifted bit mask.

Dependencies are implicit C preprocessor usage by AMDGPU driver sources that include this ASIC register header. The visible chunk itself includes no headers, types, functions, enums, or include guards. It depends on consumers following the naming convention and using masks/shifts consistently with register read/write helpers elsewhere.

Its integration role is ABI/binary-tooling relevant because these constants encode hardware-visible register layouts. Incorrect values can cause the driver to misprogram PCIe error handling, link training/equalization, MSI/MSI-X setup, BAR sizing, PASID/ATS-related capability handling, power management, or diagnostic reporting.

Risks and cautions:

- The chunk starts mid-definition (`RR_ERR_SEVERITY__FC_ERR_SEVERITY__SHIFT`) and ends truncated at `#define BIF_CFG_DEV1_EP`, so this is only a partial view.
- Many repeated lane macros for lanes 0-15 have identical masks/shifts but lane-specific names; copy/paste or generator errors would be hard to spot manually.
- Some masks use 16-bit-looking constants such as `0x000FL`, while others use full 32-bit masks like `0xFFFFFFFFL`; consumers must use the correct register width.
- Fields named `*_MASK_MASK` are not typos in this style: they represent the mask bitfield inside a hardware “mask” register.
- Reserved fields are exposed as full masks in places such as `LINK_CAP_16GT` and `LINK_CNTL_16GT`; writing reserved bits would be risky unless consumer code knows the hardware contract.

Study notes: read macro names from right to left: block/register/field/operation. For example, `BIF_CFG_DEV1_EPF0_0_DEVICE_CNTL__MAX_READ_REQUEST_SIZE_MASK` identifies the PCIe Device Control register field used to extract or set max read request size. The most useful clusters for driver behavior are AER error reporting, PCIe link capability/control/status, lane equalization and margining, MSI/MSI-X capability fields, BAR sizing controls, and PASID/LTR/ACS capability/control fields.
