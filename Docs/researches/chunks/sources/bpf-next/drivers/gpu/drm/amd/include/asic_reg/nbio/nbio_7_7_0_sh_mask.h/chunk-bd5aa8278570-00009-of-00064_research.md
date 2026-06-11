## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield header. It defines only preprocessor constants: `__SHIFT` positions and `_MASK` values for PCIe/NBIO configuration registers. There are no functions, types, includes, or executable logic visible.

Important visible symbol families:

- `BIFPLR1_*`: tail end of BIFPLR1 definitions, covering lane 13-15 PCIe margining controls/status, CCIX capability headers/status, and ESM lane equalization controls for 20GT and 25GT across lanes 0-15.
- `BIFPLR2_*`: begins a new visible address block, `nbio_pcie0_bifplr2_cfgdecp`, with PCI configuration-space style fields:
  - Basic PCI IDs/control/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST/BAR/bus-window fields.
  - Capability list structures: vendor, PMI, PCIe, MSI, SSID, VSEC, VC, serial number, AER, ACS, MC, LTR, ARI, DPC, DLF, PHY 16GT, margining, CCIX, ESM.
  - Link/device/slot/root control and status fields such as `BIFPLR2_DEVICE_CNTL`, `BIFPLR2_LINK_CAP`, `BIFPLR2_SLOT_STATUS`, `BIFPLR2_ROOT_STATUS`.
  - Error-reporting fields for AER and DPC, including uncorrectable/correctable status, masks, severity, header logs, TLP prefix logs, and RP PIO status/mask/severity/system-error/exception sets.
  - Per-lane equalization and margining macros for lanes 0-15.
  - ESM capability bitmaps spanning rates from visible `8P0G` through `28P0G`.
- The chunk starts mid-definition (`ARGIN_PAYLOAD_MASK`) and ends mid-line at `BIFPLR2_ESM_LANE_7_EQUALIZATION_CNTL_20G`, so it is not a complete view of the file.

Dependencies are implicit: consumers need the companion register-address definitions and the usual AMDGPU register access helpers elsewhere. This file supplies field encoding metadata only; it does not define register offsets or perform reads/writes by itself.

Integration role: this header lets low-level AMDGPU/NBIO code construct, mask, extract, and update PCIe/NBIO register fields without hard-coded bit positions. It is ABI/binary-tooling relevant because these constants describe hardware register layouts; changing them changes how the driver interprets device configuration and status.

Risks and study notes:

- Treat the macros as hardware contract data. A one-bit shift or mask error can silently misprogram PCIe capabilities, link training, error reporting, power management, or lane equalization.
- Repeated lane patterns are intentional but easy to audit poorly; compare whole families mechanically if validating changes.
- Names like `BIFPLR2_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` look awkward but follow the generator convention: register field name plus `_MASK`.
- Several masks use high bits such as `0x80000000L`; consumers should preserve unsigned-width expectations when combining or shifting values.
- Reserved fields such as `*_RESERVED_MASK` should generally not be repurposed from this header alone; the visible source gives no semantics beyond the bit range.
