## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Purpose: this chunk is a generated-style AMD NBIO/PCIe register bitfield header. It defines `#define` constants for register field shifts and masks, primarily for BIFPLR2 tail registers and a large BIFPLR3 PCIe configuration/address block.

Important symbols/configuration:
- Per-lane margining control/status fields for BIFPLR2 lanes 10-15 and BIFPLR3 lanes 0-2 visible at the end: receiver number, margin type, usage model, payload, and matching status fields.
- BIFPLR2 CCIX/ESM capability and control fields:
  - `BIFPLR2_PCIE_CCIX_*`
  - `BIFPLR2_PCIE_CCIX_ESM_*`
  - 20GT/25GT ESM lane equalization presets for lanes 0-15.
- BIFPLR3 PCI/PCIe config-space fields:
  - Standard PCI identity/control/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, bus numbering, I/O and memory base/limit.
  - Power management: `PMI_CAP`, `PMI_STATUS_CNTL`.
  - PCIe capability: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root/device/link v2 fields.
  - MSI and subsystem/vendor capabilities.
  - Enhanced capabilities: vendor-specific, VC, device serial number, AER, ACS, multicast, L1 PM substates, DPC, ESM, DLF, 16GT PHY, margining.
- Error-reporting definitions are extensive:
  - AER uncorrectable/correctable status, mask, severity.
  - Root error command/status/source ID.
  - DPC status/control/error source.
  - RP PIO status/mask/severity/system-error/exception and header/prefix logs.

Dependencies: no includes or functions are visible in this chunk. The constants are intended to be consumed by C code or macro helpers that read/write MMIO/config registers using `*_MASK` and `*_SHIFT` pairs.

Integration role: this file provides ABI-like register layout knowledge for AMD GPU DRM NBIO support. Driver code can compose, extract, mask, and shift fields without hardcoding bit positions. The BIFPLR3 block appears to model a PCIe root/bridge configuration space plus advanced PCIe features.

Risks:
- This is pure register metadata; correctness depends on exact hardware documentation. A wrong mask or shift can silently corrupt hardware programming.
- Names are mechanically repetitive across lanes and blocks, so copy-generation errors are plausible and hard to spot manually.
- Several fields use reserved full-register masks, which should generally be treated as opaque unless corresponding hardware docs say otherwise.
- The chunk starts mid-definition and ends mid-line, so surrounding include guards, prior register definitions, and continuation after `BIFPLR3_LANE_2_MARGINING_LANE_STATUS...` are unavailable here.

Study notes:
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Multi-bit field extraction should use `(value & MASK) >> SHIFT`; field insertion should clear with `~MASK` and OR shifted values masked back into place.
- Lane families are indexed in macro names rather than parameterized, so users normally pick the exact lane macro or build higher-level mapping elsewhere.
- The visible BIFPLR3 section is useful for studying PCIe capability layout: it mirrors standard capability structures while preserving AMD-specific block prefixes.
