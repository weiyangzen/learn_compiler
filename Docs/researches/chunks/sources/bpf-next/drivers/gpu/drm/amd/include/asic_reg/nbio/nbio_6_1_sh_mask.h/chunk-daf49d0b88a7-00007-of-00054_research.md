## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register bitfield header. It defines C preprocessor constants for register field shifts and masks, primarily for PCIe/BIF configuration spaces and NBIO indirect access blocks. The visible content is data-only: no functions, structs, includes, or executable logic.

Important symbol families:

- `BIF_CFG_DEV0_EPF0_VF13_0_*`, `VF14_0_*`, `VF15_0_*`: repeated virtual-function PCI/PCIe config-space field definitions.
- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class fields, BARs, ROM BAR, interrupt line/pin.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe 2.0 variants.
- Interrupt capabilities: `MSI_*`, `MSIX_*`, including message address/data, masking, pending bits, table/PBA BIR and offsets.
- AER fields: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- ATS/ARI fields: `PCIE_ATS_*`, `PCIE_ARI_*`, used for address translation services and alternative routing interpretation capability/control.
- Indirect MMIO/sys hub access: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `SYSHUB_INDEX_OVLP`, `SYSHUB_DATA_OVLP`, `PCIE_INDEX`, `PCIE_DATA`, `PCIE_INDEX2`, `PCIE_DATA2`, `SYSHUB_INDEX`, `SYSHUB_DATA`.
- BIOS scratch and SBIOS scratch registers: `SBIOS_SCRATCH_0..3`, `BIOS_SCRATCH_0..15`.
- Engine interrupt controls: `BIF_RLC_INTR_CNTL`, `BIF_VCE_INTR_CNTL`, `BIF_UVD_INTR_CNTL`.
- GFX MMIO CAM remap fields: `GFX_MMIOREG_CAM_ADDR0..7`, matching remap registers, `GFX_MMIOREG_CAM_CNTL`, and completion pattern registers.
- Strap/control blocks: `RCC_BIF_STRAP0`, `RCC_DEV0_EPF0_STRAP0`, `EP_PCIE_*`, `DN_PCIE_*`, and downstream `PCIE_*` control/error fields.

The integration role is to provide symbolic bit positions for low-level AMDGPU register access code. Driver code elsewhere can combine these masks and shifts with register reads/writes to extract, clear, or set specific hardware fields without embedding raw constants directly.

Dependencies are implicit rather than textual: these macros depend on matching register address definitions, hardware register layout documentation, and AMDGPU helper macros that likely consume `__SHIFT` and `__MASK` naming conventions. This chunk itself has no compile-time dependencies beyond the C preprocessor.

Risks and caveats:

- This is hardware ABI-sensitive. Incorrect masks or shifts can cause invalid PCIe capability reporting, interrupt configuration, FLR behavior, AER reporting, or MMIO remapping.
- The repeated VF13/VF14/VF15 blocks appear structurally identical; copy/generated consistency is important, but manual edits would be high-risk.
- Some macro names intentionally repeat field words, e.g. `...__DLP_ERR_MASK_MASK`, because the register field is itself named `*_MASK`.
- The chunk begins mid-definition and ends truncated at `PCIE_LC_SPEED_CNTL__LC_`, so this is only a partial view of the header.
- Many masks use `L` suffix constants; users must be aware of integer width/sign behavior when combining with wider types.

Study notes: treat this file as a register schema, not ordinary application code. The most useful way to read it is by address block comments, then by capability family. For PCIe work, compare `STATUS`, `DEVICE_*`, `LINK_*`, MSI/MSI-X, AER, ATS, and ARI groups against PCIe spec field meanings, while remembering these names are AMD NBIO-specific aliases for hardware access.
