## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMD GPU NBIO 6.1 register default header. It contains only C preprocessor constants of the form `#define smn..._DEFAULT 0x...`, grouped by `// addressBlock:` comments. The visible portion starts mid-file and ends mid-line, so header guards, includes, provenance comments, and later constants are not visible here.

Purpose: provide reset/default values for NBIO/NBIF/PCIe/PHY-related SMN registers used by AMDGPU low-level register programming, diagnostics, or generated register tables. There are no functions, structs, enums, or executable logic in this chunk.

Important symbol groups:
- RCC/downstream and strap defaults: `smnRCC_DWNP_DEV0_1_*_DEFAULT`, `smnRCC_STRAP2_RCC_DEV0_EPF0_STRAP0_DEFAULT`.
- NBIF/BIF misc and reset defaults: `smnBIFC_*`, `smnNBIF_*`, `smnHARD_RST_CTRL_DEFAULT`, `smnDEV0_PF*_FLR_RST_CTRL_DEFAULT`, interrupt status/mask defaults, D-state reset defaults.
- PCI config-space defaults for physical functions: large repeated blocks for `smnBIF_CFG_DEV0_EPF0_1_*_DEFAULT` and `smnBIF_CFG_DEV0_EPF1_1_*_DEFAULT`.
- PCI config-space defaults for virtual functions: repeated blocks for `smnBIF_CFG_DEV0_EPF0_VF0_1_*_DEFAULT` through visible `VF15`, covering vendor/device IDs, BARs, MSI/MSI-X, PCIe capabilities, AER, ATS/ARI, and SR-IOV-related defaults.
- MSI-X table/PBA defaults: `smnPCIEMSIX_VECT0_*_DEFAULT` through `smnPCIEMSIX_VECT31_*_DEFAULT`, plus `smnPCIEMSIX_PBA_DEFAULT`.
- PCIe link/controller defaults: `smnPCIEP_*`, `smnPCIE_TX_*`, `smnPCIE_RX_*`, `smnPCIE_LC_*`, `smnSWRST_*`, `smnRSMU_*`, performance counter and PRBS defaults.
- Synopsys/DWC PHY defaults: `smnDWC_E12MP_PHY_X4_NS_X4_0_*`, including PLL, spread-spectrum, lane TX/RX power, CDR, adaptation, slicer, analog override, and status defaults for lanes 0-3; lane 3 begins at the end of the chunk and is incomplete.

Dependencies are purely textual: consumers must include this header and refer to macro names exactly. The constants depend on the corresponding address/register-name header existing elsewhere, but that address mapping is not visible in this chunk.

Integration role: this file is part of the AMDGPU ASIC register description layer. It likely pairs register symbolic names with their hardware reset values for NBIO 6.1 bring-up, save/restore, validation, or generated debug dumps. The repeated PF/VF blocks indicate support for SR-IOV-style PCIe function layouts even when many defaults are zero.

Risks:
- These values are hardware-contract data; changing a literal without matching ASIC documentation can break PCIe link training, reset behavior, interrupt masking, VF exposure, or PHY calibration.
- Many capability-list defaults encode PCIe capability offsets/IDs in packed bitfields, so they are easy to misread as simple scalar values.
- Repetition across PFs/VFs makes copy-paste drift plausible; automated generation or diffing against vendor specs is safer than manual edits.
- The chunk begins and ends inside the file, so completeness cannot be assessed from this view.

Study notes: read addressBlock comments as the main structure. Treat macro prefixes as hierarchy: `BIF_CFG_DEV0_EPF0` is PF0 config space, `EPF0_VF<N>` is VF config space, `PCIEMSIX` is MSI-X storage, `PCIE_LC` is link control, and `DWC_E12MP_PHY...LANE<N>` is per-lane PHY configuration. Most zero defaults mean disabled/uninitialized/reset state; nonzero constants are the ones worth cross-checking against register bitfield definitions.
