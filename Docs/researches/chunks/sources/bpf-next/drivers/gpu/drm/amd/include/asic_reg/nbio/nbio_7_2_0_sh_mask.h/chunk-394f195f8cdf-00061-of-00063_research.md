## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a register bitfield-definition header for AMD NBIO 7.2.0 PCIe/BIF config space. It contains only preprocessor macros of the form `...__FIELD__SHIFT` and `...__FIELD_MASK`, used to pack/unpack hardware register fields without hardcoding bit positions in driver logic.

Visible content is organized by `addressBlock` comments and endpoint prefixes:
- Tail of `BIF_CFG_DEV1_EPF0_1`: `PCIE_TPH_ST_TABLE_*`, Data Link Feature capability, PCIe PHY 16GT capability/status, per-lane 16GT equalization controls, and per-lane margining control/status for lanes 0-15.
- Full `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`: standard PCI config header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs), PCIe capability/device/link registers, MSI/MSI-X, vendor-specific extended caps, AER (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, header logs), BAR sizing caps, power budgeting, DPA, ACS, PASID, ARI, and TPH requester state tables `0..63`.
- Start of `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, showing the same config/capability schema repeated for another device/function block.

Important symbols/configuration:
- TPH state tables are consistently encoded as two 8-bit entries per register: `TPH_ST_LOWER_ENTRY` at shift `0`, `TPH_ST_UPPER_ENTRY` at shift `8`, masks `0x00FFL` / `0xFF00L`.
- Capability headers use the standard extended-cap layout pattern: `CAP_ID`, `CAP_VER`, `NEXT_PTR`.
- PCIe link/equalization fields expose training state and per-lane presets, e.g. `LINK_STATUS_16GT__EQUALIZATION_*`, `LANE_n_EQUALIZATION_CNTL_16GT`.
- Margining registers follow a regular lane-local schema: receiver number, margin type, usage model, payload.
- AER and advanced PCIe features are represented as raw masks only; semantics must come from the PCIe spec or consuming code.

Dependencies and integration role:
- This header has no executable logic; it depends on external register access code and bitfield helper idioms elsewhere in the driver.
- It is ABI/hardware-contract relevant: these constants encode exact register layouts for specific NBIO instances/endpoints, so other code can safely read/write config-space capabilities.
- The repeated endpoint prefixes (`DEV1_EPF0`, `DEV1_EPF1`, `DEV2_EPF0`) show that the same PCIe capability model is instantiated per function/address block rather than abstracted.

Risks:
- High copy/paste density makes wrong-prefix use easy: mixing `EPF0`/`EPF1`/`DEV2` constants would target the wrong function’s config space.
- Many fields are marked `RESERVED`; writing nonzero values through generic bit twiddling would be hazardous.
- Repeated tables and per-lane registers are manual-index heavy; off-by-one lane/table selection is an obvious maintenance risk.
- `MASK` values are mostly `...L` 32-bit literals; consumers need correct integer types and masking/shifting order to avoid truncation/sign issues.
- This header does not define register offsets, only field layouts, so it must be paired correctly with address definitions from elsewhere.

Study notes:
- Read by capability family, not linearly: standard PCI header, PCIe capability, MSI/MSI-X, AER, power-management/features, then TPH/equalization/margining.
- The `addressBlock` comments are the main boundary markers for hardware instances.
- The repetitive structure strongly suggests generated source; if auditing or extending, compare whole capability families across `EPF1` and `DEV2_EPF0` rather than editing individual macros in isolation.
