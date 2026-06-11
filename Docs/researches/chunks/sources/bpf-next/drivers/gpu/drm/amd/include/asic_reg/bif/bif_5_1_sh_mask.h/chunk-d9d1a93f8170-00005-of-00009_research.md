### `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h` (chunk notes)

This chunk is a pure register bitfield-definition header: a dense set of `#define` macros giving `*_MASK` and `*__SHIFT` values for PCIe/BIF registers. The visible slice covers mostly `D3F2_*`, `D3F3_*`, and `D3F4_*` namespaces, suggesting repeated register layouts for multiple PCIe device/functions or logical functions within the BIF block. The chunk begins mid-definition, so it is only a partial view.

Important symbol families visible here:
- Link/speed control: `PCIE_LC_SPEED_CNTL`, `PCIE_LC_CNTL*`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_BW_CHANGE_CNTL`.
- Equalization/tuning: `PCIE_LC_FORCE_COEFF`, `PCIE_LC_BEST_EQ_SETTINGS`, `PCIE_LC_FORCE_EQ_REQ_COEFF`, `PCIE_LANE_*_EQUALIZATION_CNTL`, `PCIE_LC_CDR_CNTL`.
- PCI/PCIe config-space capability layout: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `PMI_*`, `PCIE_*`, `MSI_*`, `SSID_*`, `ACS_*`, `MC_*`, AER-related `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_*`.
- Port/flow-control/debug: `PCIEP_PORT_CNTL`, `PCIE_TX_*`, `PCIE_RX_*`, credits/FC registers, `PCIEP_ERROR_INJECT_*`, `PCIEP_HW_DEBUG`.

Dependencies and integration role:
- This header is data-only; it does not define register addresses, types, or access helpers.
- Driver code elsewhere will combine these masks/shifts with raw register reads/writes to pack and unpack hardware fields.
- The repeated namespace structure makes it a low-level ABI surface between the AMD DRM driver and the hardware register layout.

Risks:
- High copy/paste/autogen sensitivity: the `D3F2`/`D3F3`/`D3F4` blocks are nearly identical, so any manual edit risks desynchronizing functions.
- Because fields are split into separate `MASK` and `SHIFT` macros, callers must apply them consistently; misuse silently corrupts register programming.
- Some macros expose destructive/debug behavior (`RESET_LINK`, `ERROR_INJECT_*`, `GO_TO_RECOVERY`, `FORCE_*`), so incorrect writes can destabilize link training or error handling.
- The chunk truncates at `D3F4_STATUS__FAST_BACK_CAP...`, confirming this is not a complete logical section.

Study notes:
- Treat this file as a hardware schema, not logic.
- Start from the higher-signal groups: link bring-up (`LC_*`), standard PCIe capability blocks, then AER/equalization/error injection.
- When tracing runtime behavior, pair the field names with the driver code that reads/writes them; the macro names are descriptive enough to map directly to PCIe concepts like ASPM, equalization, hotplug, MSI, ACS, and AER.
- The lane equalization macros (`LANE_0`..`LANE_15`) show explicit x16-width support in the visible slice.
