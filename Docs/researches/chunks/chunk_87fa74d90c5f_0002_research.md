# Chunk Research: chunk_87fa74d90c5f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 2946-5831

## Scope

This chunk is a generated AMD NBIO 6.1 default-register header segment. It contains preprocessor exports only: `#define` constants whose names end in `_DEFAULT` and whose values are reset/default hex words for NBIO, BIF, PCIe, MSI-X, and DWC PCIe PHY registers. There are no C functions, structs, enums, runtime branches, loops, or writable storage in this line range.

The chunk defines 2,793 default macros. It begins with the final `smnRCC_DWN_DEV0_1_DN_PCIE_CFG_CNTL_DEFAULT` define from the previous address block, then introduces complete and partial address-block groups through `// addressBlock:` comments.

## API Surface

The public API provided by this chunk is the macro namespace made visible to any C file that includes `nbio_6_1_default.h`.

Primary exported families in this range:

- `smnRCC_DWNP_DEV0_1_*_DEFAULT`: downstream-plus RCC PCIe defaults for error, RX, link speed, link control, straps, and LTR message state.
- `smnRCC_STRAP2_RCC_DEV0_EPF0_STRAP0_DEFAULT`: RCC strap default for device 0 endpoint function 0.
- `smnSUM_INDEX_DEFAULT` and `smnSUM_DATA_DEFAULT`: indirect summary/index-data defaults.
- `smnMISC_*`, `smnBIFC_*`, `smnNBIF_*`, and `smnSMN_MST_*`: BIF miscellaneous control, virtual wire, clock gating, deep-sleep, SDP, GSI, performance counter, and SMN master defaults.
- `smnRCC_PFC_AMDGFX*_*_DEFAULT`: PFC LTR, PME restore, sticky restore, and auxiliary power defaults for `AMDGFX` and `AMDGFXAZ`.
- `smnHARD_RST_CTRL_DEFAULT`, `smnRSMU_SOFT_RST_CTRL_DEFAULT`, `smnDEV0_PF*_FLR_RST_CTRL_DEFAULT`, and related `smnBIF_*_INTR_*_DEFAULT`: reset, FLR, D3hot/D0, power, and interrupt defaults.
- `smnBIF_RAS_*_DEFAULT`: RAS leaf and IOHUB virtual-wire defaults.
- `smnBIF_CFG_DEV0_EPF0_1_*_DEFAULT` and `smnBIF_CFG_DEV0_EPF1_1_*_DEFAULT`: large PCI configuration-space default sets for endpoint functions 0 and 1, including IDs, BARs, MSI/MSI-X capability fields, PCIe capability and enhanced capability fields, AER, ACS/ARI/ATS/SR-IOV, power management, LTR, and vendor-specific regions.
- `smnBIF_CFG_DEV0_EPF0_VF*_1_*_DEFAULT`: repeated virtual-function PCI config defaults for VF0 through VF15.
- `smnPCIEMSIX_VECT*_ADDR_LO/HI_DEFAULT`, `smnPCIEMSIX_VECT*_MSG_DATA_DEFAULT`, and `smnPCIEMSIX_VECT*_CONTROL_DEFAULT`: MSI-X table defaults for vectors 0 through 31, plus `smnPCIEMSIX_PBA_DEFAULT`.
- `smnPCIEP_*`, `smnPCIE_TX_*`, `smnPCIE_RX_*`, `smnPCIE_LC_*`, `smnPSWUSP0_PCIE_*`: upstream switch/port PCIe protocol, credit, link training, lane, ASPM/L1 substate, ECC, and error-injection defaults.
- `smnPCIE_*`, `smnSWRST_*`, `smnCPM_CONTROL_DEFAULT`, `smnSMN_APERTURE_ID_*_DEFAULT`, `smnRSMU_*_DEFAULT`, and `smnLNC*_*_DEFAULT`: general PCIe directory, PRBS/perf-counter, software reset, clock/power management, RSMU, and link-counting defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_0_*_DEFAULT`: DWC E12MP x4 PHY defaults. This chunk covers the supervisor digital/analog PLL and rtune area, all of lane 0, all of lane 1, all of lane 2, and the beginning of lane 3 digital ASIC override/ASIC input defaults.

Representative nonzero defaults visible here include PCIe capability list pointers and capability words, link capabilities/control defaults, FLR and D3 reset control defaults, PCIe link-control training defaults, software-reset control defaults, PHY PLL/SSC timing defaults, and repeated PHY lane power/CDR/adaptation calibration defaults.

## Control Flow

There is no executable control flow in this chunk. Compile-time behavior is limited to preprocessing:

- Including `nbio_6_1_default.h` makes these macro names available after the header guard at the top of the full file.
- The address-block comments group generated constants but do not affect compilation.
- Consumers combine these `_DEFAULT` macros with corresponding register offsets from `nbio_6_1_offset.h` and masks/shifts from `nbio_6_1_sh_mask.h` when they need reset values or compare against documented defaults.

Runtime control flow that uses the NBIO register namespace lives outside this header, notably in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, which includes the default, offset, mask, and SMN headers together. This chunk itself does not read or write hardware.

## State Model

The state represented here is declarative hardware reset/default state, not mutable software state.

- Every macro is an integer literal, generally a 32-bit hex word.
- Many default values are zero, indicating reset-cleared status, disabled capabilities, unprogrammed addresses, or empty counters.
- Repeated VF and PHY lane blocks are structurally significant: the VF0-VF15 defaults use the same PCI config layout, while PHY lane blocks reuse the same control/status naming with lane indices.
- Some defaults encode packed fields that are only meaningful with matching mask/shift definitions. Examples include PCIe link capabilities, VC resource control, FLR reset controls, software reset controls, clock/power management, PHY PLL power timing, CDR, DPLL, adaptation, slicer, and TX/RX power-state fields.

## Dependencies

Direct dependencies are compile-time and naming-contract based:

- Full-file header guard and copyright/license text are outside this chunk at the top of `nbio_6_1_default.h`.
- Register offsets are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`.
- Field masks and shifts are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header with the matching offset, mask, and SMN headers for NBIO 6.1 device logic.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` also includes this default header as part of the Vega10 register include bundle.

The address-block groupings visible in this chunk are generated metadata. They must stay aligned with the matching offset and mask headers, even though this chunk itself does not include or validate those files.

## Address-Block Map

Major block coverage in this chunk:

- Lines 2946-2948: tail of `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC` from the previous chunk, one visible downstream config default.
- Lines 2949-2957: `nbio_nbif_rcc_dwnp_dev0_RCCPORTDEC`, 6 defaults.
- Lines 2958-2961: `nbio_nbif_rcc_strap_rcc_strap_internal`, 1 default.
- Lines 2962-2966: `nbio_nbif_bif_bx_pf_SUMDEC`, 2 defaults.
- Lines 2967-3017: `nbio_nbif_bif_misc_bif_misc_regblk`, 48 defaults.
- Lines 3018-3041: two RCC PFC blocks for `amdgfx` and `amdgfxaz`, 18 defaults total.
- Lines 3042-3091: `nbio_nbif_bif_rst_bif_rst_regblk`, 47 defaults.
- Lines 3092-3100: `nbio_nbif_bif_ras_bif_ras_regblk`, 6 defaults.
- Lines 3101-3608: endpoint function config blocks for EPF0 and EPF1, 251 defaults each.
- Lines 3609-4920: virtual-function config blocks VF0 through VF15, 79 defaults each.
- Lines 4921-5055: MSI-X table/PBA defaults, 129 defaults total.
- Lines 5056-5125: `nbio_pcie_pswusp0_pciedir_p`, 67 defaults.
- Lines 5126-5253: `nbio_pcie_pciedir`, 125 defaults.
- Lines 5254-5831: beginning of the DWC E12MP PHY x4 memory-map block, 577 defaults visible in this chunk.

## Risks

- Generated header drift is the main risk. If a default value is manually edited without updating the corresponding offset/mask/register-definition headers, consumers may silently use an incorrect reset value.
- Duplicate-looking names across PCIe config, port, and PHY blocks are easy to confuse. The prefix and address-block context are part of the API contract.
- Packed nonzero literals are opaque without mask definitions. Reviewing values such as `0xda800006`, `0x94009880`, `0x5600ff00`, or PHY calibration words requires cross-checking `nbio_6_1_sh_mask.h` and hardware register documentation.
- Repeated VF and PHY lane patterns create copy/paste risk: a single lane or VF default may intentionally differ, but the chunk itself has no validation mechanism.
- This file is included by kernel driver code; macro renames or removals are compile-time API changes even though this header contains no executable code.

## Unresolved Cross-Chunk References

- The chunk starts mid-block. Lines before 2946 contain the beginning of `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC`, so the complete downstream RCC default set must be reconstructed from the previous chunk.
- The DWC E12MP PHY address block begins at line 5254 and continues beyond line 5831. This chunk reaches only the start of lane 3; the remainder of lane 3 and later PHY/register families are in following chunks.
- The full header guard and file-level include context are outside this range, so this report assumes the top-level guard from the full file remains intact.
- Semantic decoding of packed defaults depends on `nbio_6_1_sh_mask.h`, `nbio_6_1_offset.h`, and possibly generated ASIC register documentation outside this chunk.
