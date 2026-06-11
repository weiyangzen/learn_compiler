## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a hardware register field mask/shift header for AMD NBIO 4.3.0 PCIe/BIF configuration space. It contains only preprocessor constants: each register block has `__SHIFT` and `__MASK` macros for extracting or composing bitfields.

Important symbol groups visible here:

- `BIF_CFG_DEV0_EPF3_1_LINK_*`: PCIe link status/capability/control fields such as negotiated width, link speed, training state, equalization, compliance, de-emphasis, and DRS/crosslink support.
- `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`: PCIe device capability/control fields for completion timeout, ARI, atomic ops, IDO, LTR, OBFF, ten-bit tags, emergency power reduction, and TLP prefix handling.
- `BIF_CFG_DEV0_EPF3_1_MSI*` and `MSIX*`: MSI/MSI-X capability fields, message address/data, masks, pending bits, table/PBA location fields.
- `BIF_CFG_DEV0_EPF3_1_PCIE_ADV_ERR_*`, `UNCORR_ERR_*`, `CORR_ERR_*`, `HDR_LOG*`, `TLP_PREFIX_LOG*`: Advanced Error Reporting status, masks, severity, header logs, and prefix logs.
- `BIF_CFG_DEV0_EPF3_1_PCIE_BAR*`: enhanced BAR capability/control fields for supported BAR sizes and selected BAR sizing.
- `BIF_CFG_DEV0_EPF3_1_PCIE_PWR_BUDGET_*`, `PCIE_DPA_*`: PCIe power budgeting and dynamic power allocation fields.
- `BIF_CFG_DEV0_EPF3_1_PCIE_ACS_*`, `PASID_*`, `ARI_*`, `RTR_*`: ACS isolation/control, PASID enablement, ARI capability/control, and readiness time reporting fields.
- `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL__LC_RX_L0S_STANDBY_EN_MASK`: a standalone LC receive recovery/standby control mask.
- The chunk ends with `#endif`, so it is the tail of a guarded header; the opening guard is outside the provided view.

Dependencies are purely preprocessor-level. No includes, types, functions, structs, or inline helpers are visible in this chunk. These constants are intended to be consumed by driver code that reads/writes PCIe/NBIO registers and needs stable bit positions.

Integration role: this header likely pairs with register offset/address headers and AMDGPU register access helpers. The macros encode the binary contract between the driver and hardware registers; changing a mask or shift changes compiled register programming behavior.

Risks and gotchas:

- The chunk begins mid-definition (`0xe`), so the first visible line is incomplete and cannot be interpreted alone.
- The `L` suffix makes masks long integer constants; callers should still use appropriately sized unsigned register types to avoid sign/width surprises.
- Some names intentionally repeat words, e.g. `...ERR_MASK__DLP_ERR_MASK_MASK`, because the register field itself is named `*_MASK`.
- These values are hardware-spec-derived; typo-level changes can silently break link training, interrupts, AER reporting, BAR sizing, PASID/ACS/ARI behavior, or power management.
- There is no executable logic or local validation here; correctness depends on generated/source spec accuracy and use-site testing on matching hardware.

Study notes: read these as register layout data, not as algorithms. For each field, use `value & MASK` then shift by `SHIFT` to extract, or shift then mask to compose. The repeated `BIF_CFG_DEV0_EPF3_1_` prefix identifies one device/function-specific PCIe config namespace.
