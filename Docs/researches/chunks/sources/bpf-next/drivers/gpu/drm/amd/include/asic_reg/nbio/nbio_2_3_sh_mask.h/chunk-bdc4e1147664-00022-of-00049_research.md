## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 2.3 register bitfield header. It defines preprocessor constants for register field shifts and masks, with no functions, types, includes, or executable logic visible. The chunk begins mid-definition and ends mid-definition, so it is only a partial view.

Purpose: provide symbolic `_SHIFT` and `_MASK` constants for hardware register access in the AMD DRM driver, especially PCIe MSI-X, PCIe transaction/link control, RX/TX credit handling, error injection, SR-IOV, and link training/status registers.

Important visible symbol groups:

- `PCIEMSIX_VECT103` through `PCIEMSIX_VECT255`: repeated MSI-X vector table fields:
  - `ADDR_LO__MSG_ADDR_LO`: shift `0x2`, mask `0xFFFFFFFC`
  - `ADDR_HI__MSG_ADDR_HI`: full 32-bit high address
  - `MSG_DATA__MSG_DATA`: full 32-bit message data
  - `CONTROL__MASK_BIT`: bit 0 mask control
- `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`: pending bit array registers, each exposing full 32-bit `MSIX_PENDING_BITS`.
- `PCIEP_PORT_CNTL`, `PCIE_TX_*`, `PCIE_RX_*`: PCIe port, requester ID, vendor-specific DLLP/TLP controls, replay/ACK timing, outstanding request limits, and flow-control credit fields.
- `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, `PCIE_RX_CNTL3`: error reporting, ECRC/LCRC injection/drop behavior, completion timeout handling, PASID-related UR ignore controls, and RX error filtering.
- `PCIEP_ERROR_INJECT_PHYSICAL` and `PCIEP_ERROR_INJECT_TRANSACTION`: masks for deliberate physical/transaction-layer error injection.
- `PCIEP_SRIOV_PRIV_CTRL`: SR-IOV VF mapping/save behavior fields.
- `PCIE_LC_*` and `PSWUSP0_PCIE_LC_*`: link control, training, width, speed negotiation, link-state history, bandwidth change reporting, CDR, lane status, equalization, and recovery controls.

Dependencies are purely preprocessor-level in this chunk. The constants are standalone, but their practical use depends on matching register address definitions and MMIO/register access helpers elsewhere. The file path places it under AMD DRM ASIC register headers, so its integration role is to let driver code construct and decode NBIO/PCIe register values without hard-coded bit positions.

Risks:

- These constants are hardware ABI-like data. Incorrect masks or shifts can cause broken PCIe link training, interrupt routing, SR-IOV behavior, or error handling.
- The MSI-X vector block is highly repetitive; manual edits are error-prone and should be treated as generated register data unless proven otherwise.
- Error-injection fields are especially sensitive: accidental writes to `PCIEP_ERROR_INJECT_*` masks could intentionally corrupt PCIe physical or transaction-layer behavior.
- Several masks use high bits such as `0x80000000L`; callers must preserve unsigned/register-width semantics when composing values.
- Because this chunk starts and ends mid-file, nearby guard macros, copyright/license text, includes, and adjacent register definitions are not visible.

Study notes:

- Naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives the low bit index, and `REGISTER__FIELD_MASK` gives the already-shifted bit mask.
- Full-width fields commonly use shift `0x0` and mask `0xFFFFFFFFL`.
- Multi-bit fields should be encoded by shifting the raw value by `_SHIFT` and then applying `_MASK`.
- The visible address blocks transition from MSI-X table/PBA definitions into PCIe port/link-control definitions, suggesting this header covers a broad NBIO PCIe register surface rather than one narrow subsystem.
