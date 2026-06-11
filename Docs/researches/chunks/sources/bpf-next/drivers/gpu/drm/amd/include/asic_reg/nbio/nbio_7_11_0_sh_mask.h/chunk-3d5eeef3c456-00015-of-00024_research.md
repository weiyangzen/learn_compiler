## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.11.0. It defines preprocessor constants for register field shifts and masks, mostly PCI/PCIe configuration-space fields under NBIF/BIF address blocks. There is no executable logic here; consumers use these macros to extract, test, or compose fields when accessing hardware registers.

Important visible symbol groups:

- `BIF_CFG_DEV0_EPF6_0_*`: tail end of endpoint function 6 definitions, covering PCIe link status/control, MSI/MSI-X, SATA capability, vendor-specific enhanced capability, AER, BAR enhanced capabilities, power budget, DPA, ACS, PASID, ARI, and RTR timing data.
- `BIF_CFG_DEV0_EPF7_0_*`: full endpoint function 7 block with standard PCI config header fields, PM capability, PCIe capability, link/device control/status, MSI/MSI-X, SATA, AER, BAR sizing/control, power/DPA/ACS/PASID/ARI/RTR fields.
- `BIF_CFG_DEV1_RC0_*`: start of device 1 root-complex/root-port style config block, including PCI bridge header registers, bus numbering, I/O and memory base/limit windows, bridge control, PM/PCIe capabilities, slot/root control/status, MSI, SSID, MSI map, vendor-specific, VC resources, serial number, and AER status/mask/severity fields.

The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the bit mask. Many masks are 16-bit PCI capability fields, but several are full 32-bit masks such as BARs, AER status, TLP header logs, serial number dwords, and capability list headers.

Dependencies are implicit rather than expressed in this chunk. This header is meant to be included by AMD DRM/NBIO code that already knows the register addresses and accessors. It depends on C preprocessor use only; no types, functions, structs, includes, or inline helpers are visible here.

Integration role: these definitions are ABI/binary-tooling relevant because they encode hardware register layout. Driver code can use them with register read/write helpers to manipulate PCIe capabilities, MSI/MSI-X configuration, error reporting, BAR sizing, ACS/PASID/ARI controls, and root port windows without hard-coding magic bit positions.

Risks and cautions:

- The chunk starts and ends mid-file, so surrounding include guards, generated metadata, address constants, and remaining `DEV1_RC0` fields are not visible.
- Field names often differ subtly between endpoint and root-complex blocks, for example `IO_ACCESS_EN` vs `IOEN_DN`, `INITIATE_FLR` vs `BRIDGE_CFG_RETRY_EN`; copy/paste between blocks would be error-prone.
- These constants must exactly match silicon documentation. A wrong mask or shift could corrupt adjacent PCIe capability bits.
- Several registers use reserved fields with full-width masks; consumers should avoid writing reserved bits unless surrounding code documents that behavior.

Study notes: read this file as a register schema, not normal handwritten code. Group by address block first, then by PCIe capability family. For practical use, pair each `*_MASK` with its corresponding `*_SHIFT`, and verify whether the register is endpoint-function-specific (`EPF6`, `EPF7`) or root-complex-specific (`DEV1_RC0`) before using it.
