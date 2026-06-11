## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`

Partial view of an AMDGPU ASIC register-offset header for NBIO 6.1. The visible code is entirely preprocessor definitions: it maps PCIe/NBIO configuration-space and MMIO register names to numeric offsets, plus separate `*_BASE_IDX` selectors for MMIO address spaces.

Purpose:
- Provides symbolic offsets for AMD NBIO 6.1 PCIe bridge, endpoint, downstream switch, physical function, and virtual function register blocks.
- Lets driver code refer to hardware registers by stable names such as `cfgBIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_CONTROL` or `mmRCC_CONFIG_CNTL` instead of hard-coded hex offsets.
- The header guard is `_nbio_6_1_OFFSET_HEADER`.

Important visible symbol groups:
- `cfgPSWUSCFG0_*`: PCIe upstream switch/bridge config-space offsets, including vendor/device IDs, PCIe capability structures, MSI, AER, lane equalization, ACS, multicast, LTR, ARI, L1 PM substates, and ESM capability fields.
- `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*`: endpoint function 0 and function 1 config-space layouts. These include BARs, MSI/MSI-X, PCIe capabilities, AER, BAR enhanced capabilities, power budget, DPA, ATS, page request, PASID, TPH requester, multicast, LTR, ARI, and SR-IOV.
- `cfgBIF_CFG_DEV0_EPF*_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific capability area, including SR-IOV shadow, interrupt enable/status, reset control, hypervisor/VM mailbox words, framebuffer allocation fields for VF0-VF15, and scheduler fields for UVD, VCE, and GFX.
- `cfgBIF_CFG_DEV0_SWDS0_*`: downstream switch/bridge config-space offsets, with bridge windows, PCIe capabilities, MSI, SSID, AER, lane equalization, and ACS.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through visible `VF15_0_*`: virtual-function config-space offsets. These repeat a reduced endpoint layout: standard PCI config header, BARs, PCIe capabilities, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI.
- `mmMM_INDEX`, `mmMM_DATA`, `mmPCIE_INDEX`, `mmPCIE_DATA`, `mmSYSHUB_INDEX`, `mmSYSHUB_DATA`: indirect register access portals.
- `mmBIOS_SCRATCH_*` / `mmSBIOS_SCRATCH_*`: scratch registers with base index `1`.
- `mmRCC_*`, `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmBIF_*`, `mmBUS_CNTL`, `mmINTERRUPT_CNTL*`: NBIF/RCC/BIF MMIO control registers under base index `2`.

Dependencies:
- No C includes or external type dependencies are visible.
- Consumers depend on C preprocessor macros and must pair these offsets with the corresponding register-access helpers and bitfield-mask headers elsewhere.
- `*_BASE_IDX` values are meaningful to the AMDGPU register access layer; visible values are mostly `0`, `1`, and `2`.

Integration role:
- This is low-level hardware ABI documentation encoded as C macros. It sits between generated ASIC register databases and AMDGPU driver implementation.
- Config-space macros use byte-like PCI offsets, including overlapping aliases where the same offset has different meaning depending on MSI mode, for example `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` both at `0x00a8`.
- MMIO macros use register indices plus base-index macros, not full physical addresses in this visible chunk.

Risks:
- Offsets are hardware-contract values; changing names or numeric constants can break register programming, PCIe capability discovery, SR-IOV, interrupt setup, or virtualization behavior.
- Repeated/overlapping offsets are intentional in PCI/MSI layouts and DPA substate packing. Treating duplicates as conflicts during cleanup would be unsafe.
- The file appears generated or table-derived. Manual edits risk desynchronizing it from matching mask/shift headers or ASIC documentation.
- This chunk ends mid-definition at `mmBIF_BACO_EXIT_TIME0`, so the visible file is incomplete and should not be treated as a complete header snapshot.

Study notes:
- Read macro prefixes as address-space clues: `cfg*` for PCI config-space offsets, `mm*` for MMIO/register-index offsets.
- Compare PF and VF sections to understand which capabilities are exposed to physical functions versus virtual functions.
- SR-IOV and GPUIOV-related symbols are concentrated in the endpoint PF sections around `0x0330` and `0x0400`.
- For actual bit meanings, this offset header is insufficient; use the corresponding mask/shift register header if available.
