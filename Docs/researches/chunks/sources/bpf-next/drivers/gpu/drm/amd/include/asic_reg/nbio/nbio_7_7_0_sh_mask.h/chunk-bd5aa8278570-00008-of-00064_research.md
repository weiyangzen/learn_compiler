## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated AMDGPU NBIO 7.7.0 register field mask/shift header. It defines C preprocessor constants for PCIe/NBIO configuration-space bitfields, with each register field represented as `...__SHIFT` and `..._MASK`. The visible region starts mid-definition in `BIFPLR0` lane margining and transitions into the `nbio_pcie0_bifplr1_cfgdecp` address block.

Important visible symbol groups:

- `BIFPLR0_LANE_{6..15}_MARGINING_LANE_{CNTL,STATUS}`: per-lane PCIe margining command/status fields for receiver number, margin type, usage model, and payload.
- `BIFPLR0_PCIE_CCIX_*`: CCIX capability/header/status support, including ESM mode support, required data-rate support, calibration status, and 20GT/25GT ESM lane equalization presets.
- `BIFPLR1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/header/BIST/BAR/bus/window registers: standard PCI/PCIe bridge configuration field definitions.
- `BIFPLR1_PMI_*`, `PCIE_CAP*`, `DEVICE_CNTL*`, `LINK_CAP`, `LINK_STATUS`, `SLOT_*`, `ROOT_*`: power management and PCIe capability/control/status fields.
- `BIFPLR1_PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_HDR_LOG*`, `PCIE_TLP_PREFIX_LOG*`: AER reporting, masking, severity, and logged TLP/header fields.
- `BIFPLR1_PCIE_LANE_{0..15}_EQUALIZATION_CNTL` and `BIFPLR1_LANE_{0..15}_EQUALIZATION_CNTL_16GT`: per-lane preset/hint fields for PCIe equalization.
- `BIFPLR1_PCIE_ESM_*`: ESM capability/control/status fields, including dense bit-per-rate capability maps from `8P0G` through `28P0G` in this chunk.
- `BIFPLR1_PCIE_DPC_*`, `RP_PIO_*`: Downstream Port Containment and Root Port PIO error status/mask/severity/syserror/exception/log fields.
- `BIFPLR1_DATA_LINK_FEATURE_*`, `PCIE_PHY_16GT_*`, `PCIE_MARGINING_*`: data-link feature exchange, 16GT PHY status, and margining support.

Dependencies are purely preprocessor-level: this file supplies constants to AMDGPU/NBIO register access code elsewhere. It likely pairs with an address/offset header for register addresses; this chunk only provides field positions and masks, not accessors or register offsets.

Integration role is hardware ABI mapping. Driver code can compose or decode register values using `(value & MASK) >> SHIFT` or by shifting field values into place. The constants must match the ASIC register specification exactly; they are not business logic.

Risks and study notes:

- This is generated, repetitive hardware-definition code. Manual edits are high risk unless confirmed against the ASIC register source.
- Several fields intentionally produce names like `...MASK_MASK` because the hardware field itself is named `MASK`.
- Literals use `L` suffix and include full-width masks such as `0xFFFFFFFFL`; consumers should avoid signedness surprises when mixing with narrower integer types.
- The chunk is partial: it begins in the middle of a `BIFPLR0` margining definition and ends mid-`BIFPLR1_LANE_13_MARGINING_LANE_CNTL`, so file guards, includes, and later lane/status definitions are not visible here.
- For compiler or parser study, this is a useful stress case for macro lexing: very long identifiers, dense repeated `#define`s, hex constants, comments used as register group markers, and no semantic C declarations in the visible region.
