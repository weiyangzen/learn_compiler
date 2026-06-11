## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly PCI/PCIe configuration-space fields for AMD GPU NBIO/BIF blocks, including SR-IOV virtual-function configuration and downstream/bridge-facing PCIe capability structures.

Important symbol patterns:

- `...__FIELD__SHIFT` gives the bit offset for a register field.
- `...__FIELD_MASK` gives the field mask, usually 16-bit or 32-bit constants with `L` suffix.
- Register groups are marked by comments such as `//BIF_CFG_DEV0_SWDS0_COMMAND`.
- Address block boundaries are marked with comments such as:
  - `nbio_nbif_bif_cfg_dev0_swds_bifcfgdecp`
  - `nbio_nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp`
  - `nbio_nbif_bif_cfg_dev0_epf0_vf1_bifcfgdecp`

Major visible areas:

- `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific mailbox/context/framebuffer partition fields. Includes VF transmit ack/receive valid masks for VF2-VF15, PF mailbox bits, context size/location/offset, total framebuffer available/consumed, per-VF framebuffer size/offset for VF0-VF15, and scheduler DWORD payload areas for UVD, VCE, and GFX.
- `BIF_CFG_DEV0_SWDS0_*`: PCI bridge/downstream port configuration fields. Covers vendor/device IDs, command/status, class/revision/header/BIST, bridge bus numbering, I/O and memory windows, interrupt/bridge controls, power management capability, PCIe capability, device/link/slot capability/control/status, MSI, vendor-specific extended capability, virtual channel capability, device serial number, AER, secondary PCIe capability, lane equalization, and ACS capability/control.
- `BIF_CFG_DEV0_EPF0_VF0_0_*` and `BIF_CFG_DEV0_EPF0_VF1_0_*`: SR-IOV virtual function PCIe config-space fields. These repeat standard PCI/PCIe config definitions for VF0 and VF1: vendor/device/class/BARs, adapter ID, ROM BAR, PCIe device/link caps and controls, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI capability/control.

Dependencies are implicit rather than explicit: this header contains no includes, functions, structs, or executable logic in the visible chunk. It is meant to be consumed by AMDGPU driver code that performs register read/modify/write operations against NBIO/BIF MMIO or config-space register definitions, likely paired with a corresponding offset header.

Integration role: these macros provide ABI-like hardware register layout constants. Driver code can combine a register value with `MASK` and `SHIFT` to extract or set individual PCIe/NBIO fields without hardcoding bit positions. The SR-IOV sections are especially relevant to GPU virtualization paths, VF mailbox handling, VF framebuffer partitioning, FLR, MSI/MSI-X, ATS, ARI, ACS, and PCIe error reporting.

Risks:

- Any incorrect mask/shift silently corrupts hardware programming or status interpretation.
- Repeated VF sections are mechanically similar; copy-generation errors are hard to spot by review.
- Some names include doubled semantic suffixes such as `...MASK__..._MASK_MASK`, which is awkward but probably intentional from generated naming.
- The chunk begins and ends mid-file, so include guards, address offsets, register enum definitions, and complete VF1 definitions are not visible.
- Constants use `L`; consumers should ensure operations happen with the expected unsigned width when shifting or complementing masks.

Study notes:

- Treat this as generated hardware interface data, not hand-authored control logic.
- Pair each visible `*_sh_mask.h` macro with the matching register offset/name header before tracing actual driver behavior.
- The `SWDS0` block models a downstream/bridge PCIe function, while `EPF0_VF*` blocks model endpoint virtual functions.
- For virtualization research, focus on `GPUIOV_*`, per-VF framebuffer fields, mailbox valid/ack bits, `INITIATE_FLR`, MSI/MSI-X, ATS, ARI, and ACS fields.
