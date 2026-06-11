## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO/PCIe register bitfield header. It defines C preprocessor constants for register field shifts and masks, primarily for NBIO 7.2.0 PCIe bridge/function blocks. The visible content is declarative only: no functions, types, includes, or executable logic appear in this chunk.

Important symbol families:

- `BIFPLR0_0_*`: visible tail of PCIe link/register definitions for port/root block 0, including 16 GT lane equalization presets, PCIe margining capability/status/control fields, CCIX capability/control/status fields, and ESM lane equalization controls for 20 GT and 25 GT.
- `BIFPLR1_0_*`: begins a new `addressBlock: nbio_pcie0_bifplr1_cfgdecp`, defining PCI-compatible config-space fields for another PCIe bridge/root-port-like block.
- Common naming pattern:
  - `...__FIELD__SHIFT` gives the bit offset.
  - `...__FIELD_MASK` gives the raw bit mask.
  - Masks use `L` suffix integer constants, usually 16-bit or 32-bit wide.

Major visible register areas:

- PCI config identity/control: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BIST, bridge bus numbering, IO/memory/prefetchable windows, interrupt and bridge controls.
- PCI/PCIe capability lists: vendor, PMI, PCIe, MSI, SSID, MSI map, enhanced capabilities, VC, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC, ESM.
- PCIe device/link/slot/root capability and control fields: `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_*`, `ROOT_*`, `DEVICE_CAP2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- Equalization and lane controls:
  - Per-lane 8 GT PCIe equalization control fields for lanes 0-15 under `BIFPLR1_0_PCIE_LANE_N_EQUALIZATION_CNTL`.
  - Per-lane 16 GT, 20 GT, and 25 GT preset fields in the visible `BIFPLR0_0` area.
- Error handling:
  - AER uncorrectable/correctable status, mask, severity fields.
  - Header and TLP prefix log registers.
  - Root error command/status/source ID fields.
  - DPC status/control/error-source and RP PIO status/mask/severity/system-error/exception/log fields.
- Power management:
  - PMI fields.
  - Link ASPM/L1 PM substate capabilities and controls.
  - Emergency power reduction bits in `DEVICE_CAP2`, `DEVICE_CNTL2`, and `DEVICE_STATUS`.

Dependencies and integration role:

- This header is meant to be consumed by low-level AMD DRM/GPU driver code that reads or writes NBIO/PCIe hardware registers using matching register address definitions from other generated headers.
- The file supplies ABI-relevant hardware bit layouts. Callers combine these masks and shifts with register I/O helpers to extract, set, clear, or compare fields.
- The chunk itself has no visible dependency declarations; its practical dependency is consistency with companion address/register-name headers and the underlying ASIC register specification.

Risks:

- Off-by-one or stale mask/shift values would directly corrupt hardware register programming, especially for PCIe link training, AER/DPC handling, ACS isolation, MSI, and power-management controls.
- The repeated per-lane definitions are easy to mechanically misgenerate or copy incorrectly; lane index, speed suffix, and field names must stay aligned.
- Some fields are full-width masks like `0xFFFFFFFFL`; callers need to avoid shifting by field width or treating these as signed longs in inappropriate contexts.
- The chunk begins mid-definition and ends mid-register name, so this is not a complete view of the header or even of the surrounding ESM capability block.

Study notes:

- Read these macros as a hardware schema, not as logic.
- The `BIFPLR1_0` block mirrors standard PCI/PCIe config-space structure closely: base config header, conventional capabilities, then PCIe extended capabilities.
- The `*_CAP_LIST` and `*_ENH_CAP_LIST` groups expose capability ID/version/next-pointer fields, useful when mapping the device’s advertised PCIe capability chain.
- For driver work, pair each `*_MASK` with its matching `*_SHIFT`; do not infer field widths from names alone.
