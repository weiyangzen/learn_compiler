## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO/PCIe registers. It defines `*_SHIFT` and `*_MASK` constants used by driver code to pack, extract, and update hardware register fields for NBIO 7.7.0 PCIe blocks.

Important visible symbol groups:

- `BIFP4_0_*`: PCIe port 4 register fields, covering RX controls, credit allocation, physical/transaction error injection, NAK counters, link control/training/width/speed, LTSSM state history, bandwidth change status, equalization coefficients, L1 PM substates, save/restore, TX replay/credits/flow-control state.
- `BIF0_*`: `addressBlock: nbio_pcie0_pciedir` fields for PCIe0 directory/control registers, including scratch/status counters, PCIe control, RX behavior, CI/SDP controls, bus power-management controls, PRBS diagnostics, straps/capability enables, performance counters, and software reset controls.
- Register field naming convention is consistent:  
  `REGISTER__FIELD__SHIFT` gives bit offset, and `REGISTER__FIELD_MASK` gives the field mask as a 32-bit hex literal with `L` suffix.

Configuration and hardware control themes visible:

- PCIe link training and power behavior: `PCIE_LC_CNTL*`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_SPEED_CNTL*`, `PCIE_LC_L1_PM_SUBSTATE*`.
- PCIe Gen capability/control through Gen5 / 32GT: fields like `LC_GEN5_EN_STRAP`, `LC_XMIT_N_FTS_32GT_CNTL`, `STRAP_32GT_EN`, and 32GT equalization coefficient controls.
- Error injection and diagnostics: `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, PRBS status/error counters, decode/deske​w/overflow status, NAK counters.
- PCIe advertised capabilities and straps: MSI, VC, DSN, AER, ACS, ATS, PASID, SR-IOV, atomic ops, LTR/OBFF, DRS/FRS/RTR, compliance, margining.
- Reset orchestration: `BIF0_SWRST_COMMAND_STATUS`, `BIF0_SWRST_GENERAL_CONTROL`, `BIF0_SWRST_COMMAND_0`, with the chunk ending inside `BIF0_SWRST_COMMAND_1`.

Dependencies are implicit preprocessor usage only. The file provides constants and contains no functions, types, includes, or direct runtime logic in this chunk. Consumers are expected to combine these masks/shifts with MMIO register read-modify-write helpers elsewhere.

Integration role: this header is an ABI-adjacent hardware definition layer between AMDGPU driver code and NBIO PCIe hardware registers. Correctness depends on exact bit positions and masks matching the ASIC register specification; driver logic elsewhere can use these definitions to configure PCIe link behavior, enable capabilities, diagnose errors, count events, or issue resets.

Risks and study notes:

- This chunk begins mid-definition and ends truncated, so file guards, includes, and surrounding register context are not visible.
- Constants are raw hardware contract data; accidental edits can silently break PCIe initialization, power management, link training, error handling, or reset behavior.
- Many fields are status/control mixed in the same register names; callers must know whether bits are writable, sticky, write-one-to-clear, strap-derived, or read-only from the hardware documentation.
- Some names contain repeated suffixes such as `*_MASK_MASK`, because the hardware field itself is named `*_MASK`; this is intentional naming, not necessarily duplication.
- Large full-width masks such as `0xFFFFFFFFL` indicate whole-register fields, while multi-bit masks require shifting by the paired `__SHIFT` value before use.
