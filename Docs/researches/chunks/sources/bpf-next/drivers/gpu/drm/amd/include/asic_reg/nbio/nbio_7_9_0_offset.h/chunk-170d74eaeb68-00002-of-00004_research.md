## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`

This chunk is a generated AMDGPU NBIO 7.9.0 register-offset header. It defines C preprocessor constants mapping symbolic register names to numeric offsets, plus matching `_BASE_IDX` macros. The visible section is data-only: no functions, types, includes, masks, or bitfield definitions appear here.

Important symbols are grouped by `addressBlock` comments and hardware domains:

- `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific PCIe header offsets, including GFX scheduler DWORDs and interrupt enable/status registers.
- `regBIF_CFG_DEV0_EPF1_0_*`: PCI configuration-space style registers for device 0 endpoint function 1, including vendor/device IDs, BARs, MSI/MSI-X, PCIe capabilities, AER, ACS, PASID, ARI, DPA, and power-budget capabilities.
- `regRCC_*`: RCC/root-complex-control style PCIe port, endpoint, downstream, and PFC registers.
- `regPCIEMSIX_VECT0_*` through `regPCIEMSIX_VECT255_*`: MSI-X table entries. Each vector uses four consecutive registers: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`.
- `regPCIEMSIX_PBA_0` through `_7`: MSI-X pending-bit-array registers.
- `regSUM_INDEX`, `regSUM_DATA`, `regSUM_INDEX_HI`: indexed access registers for a SUM block.
- `regRCC_STRAP*` / `regRCC_DEV*_EPF*_STRAP*`: strap/configuration registers for ports and endpoint functions.
- `regHARD_RST_CTRL`, `regSELF_SOFT_RST`, `regBIF_PF_FLR_*`, `regBIF_*_INTR_*`: reset, FLR, D-state, and interrupt-status/mask offsets.
- `regDOORBELL0_CTRL_ENTRY_*` and `regAID*_VF*_BASE_ADDR`: doorbell and virtual-function base-address configuration in the BIF misc block.

All visible `_BASE_IDX` values are `8`, so consumers likely pair these offsets with an AMD register-access macro/table that selects register aperture/base index 8. Offsets appear to be register indices rather than byte offsets, consistent with AMD generated `asic_reg` headers, but this chunk itself does not define the conversion.

Dependencies are implicit: this header depends on downstream AMDGPU code using these macro names with register read/write helpers. It also likely pairs with separate mask/shift headers for bitfields, since this file only provides register offsets.

Integration role: this file is a hardware ABI map for NBIO/BIF/PCIe-related driver code. It lets C code refer to stable symbolic names instead of embedding numeric offsets when configuring PCIe capabilities, MSI-X state, resets, virtual functions, straps, doorbells, and GPU IOV state.

Risks and gotchas:

- Several symbolic names intentionally share the same offset, reflecting fields packed into one DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, DPA substate allocations, and MSI 32/64-bit variants. Treating each macro as an independent full register can cause incorrect writes.
- Reset, FLR, interrupt-mask/status, strap, doorbell, VF base-address, and MSI-X table registers are hardware-sensitive; writes need exact sequencing from code outside this chunk.
- The chunk begins and ends mid-file, so header guards, includes, surrounding generated metadata, and later macros are not visible.
- The dense MSI-X vector sequence is easy to misuse manually; vector math must preserve the four-register stride.
