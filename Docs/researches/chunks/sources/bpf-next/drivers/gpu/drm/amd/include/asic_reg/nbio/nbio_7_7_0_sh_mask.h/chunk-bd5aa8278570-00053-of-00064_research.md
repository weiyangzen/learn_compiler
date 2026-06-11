## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a C preprocessor register-field mask/shift header for AMD NBIO PCIe configuration/decode blocks. It contains no executable logic; its purpose is to provide symbolic bit positions and masks for low-level driver code that reads or writes NBIO/PCIe registers.

Important symbol groups visible here:

- `BIFPLR2_2_*`: tail end of PCIe ESM capability and 16GT/32GT link capability/control/status masks.
- `BIFPLR3_2_*`: large block for `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, covering PCI config-space style fields:
  - identity/header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class/subclass/interface, cache/latency/header/BIST.
  - bridge windows: bus numbers, I/O base/limit, memory base/limit, prefetchable memory base/limit and upper dwords.
  - capabilities: PMI, PCIe, MSI, SSID, MSI map, vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC.
  - link management: `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `LINK_CAP_16GT`, `LINK_STATUS_16GT`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, `LINK_STATUS_32GT`.
  - error handling: uncorrectable/correctable AER status/mask/severity, root error command/status/source ID, DPC status/control, RP PIO status/mask/severity/sys-error/exception/header/prefix logs.
  - equalization: per-lane `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`.
  - ESM: headers, status/control, and capability bitmaps from `8P0G` through `28P0G`.
- `BIFPLR4_2_*`: beginning of the next `addressBlock: nbio_pcie0_bifplr4_cfgdecp`, repeating the same PCI/PCIe configuration field pattern as `BIFPLR3_2_*`; the chunk cuts off in `BIFPLR4_2_DEVICE_CAP`.

The naming convention is consistent: each field has a `__SHIFT` constant and a corresponding `_MASK`. Consumers are expected to combine these with register reads/writes, usually by masking and shifting values. Masks use `L` suffix integer literals, mostly 16-bit or 32-bit widths.

Dependencies are implicit rather than expressed in this chunk. The header depends on C preprocessor inclusion by AMDGPU/NBIO driver implementation files and on matching address/register offset headers elsewhere. This file only describes field layout; it does not define register addresses, accessors, types, or helper macros.

Integration role: this is ABI/hardware-contract material for the AMD DRM driver. It lets driver code manipulate PCIe root/bridge capabilities, link training/equalization, power management, MSI, AER/DPC, ACS, multicast, and ESM capability fields without hard-coded bit constants.

Risks and cautions:

- Values must match the hardware specification exactly; a one-bit mask or shift error can corrupt PCIe configuration behavior.
- The file appears generated or mechanically derived. Manual edits are risky unless synchronized with the source register database.
- Repeated blocks such as `BIFPLR3_2_*` and `BIFPLR4_2_*` look structurally identical but refer to different hardware instances; replacing one prefix with another mechanically can still be dangerous if later blocks diverge.
- Reserved fields such as `LINK_CAP_16GT__RESERVED_MASK 0xFFFFFFFFL` should not be treated as safe writable bits without external register semantics.
- The chunk is partial: it starts mid-definition and ends mid-`BIFPLR4_2_DEVICE_CAP`, so include guards, file-level comments, address definitions, and later fields are not visible.

Study notes: read this as a bitfield map, not as driver behavior. The most relevant concepts are PCI/PCIe config-space layout, PCIe capability chains, AER/DPC error reporting, link speed/equalization states, and AMD NBIO block instance naming.
