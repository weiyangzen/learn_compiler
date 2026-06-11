## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.2.0 register bitfield header for PCIe/BIF PLR configuration space. It contains only C preprocessor `#define` constants for field shifts and masks, with no executable code, types, functions, or local includes visible.

Important symbol families:

- `BIFPLR4_1_*`: tail of PLR4 lane margining and CCIX/ESM capability fields, including lane 15 margining control/status, CCIX capability headers, ESM data-rate support, ESM control/status, and per-lane 20GT/25GT equalization preset masks.
- `BIFPLR5_1_*`: start and large body of `addressBlock: nbio_pcie0_bifplr5_cfgdecp`, mapping PCI/PCIe config-space style registers for a bridge/root-port-like block.
- Standard PCI config fields are represented: vendor/device ID, command/status, class/revision, bus numbers, I/O and memory windows, bridge control, capability pointers, MSI, subsystem ID, PCIe capability, link/device/slot/root control and status.
- Advanced PCIe capability areas are represented: AER uncorrectable/correctable error status/mask/severity, header and prefix logs, secondary PCIe capability, ACS, multicast, L1 PM substate, DPC/RP PIO diagnostics, DLF, 16GT PHY capability, lane equalization, margining, and PCIe ESM capabilities.
- Repeated per-lane definitions use lane-indexed naming for lanes `0..15`; repeated ESM capability bitmap registers enumerate supported rates such as `8P0G` through `28P0G`.

Dependencies are implicit rather than expressed in this chunk. Consumers are expected to include this header alongside matching address/register-offset headers and use these masks/shifts with MMIO or PCI config access helpers elsewhere in the AMDGPU DRM driver. The macros encode ABI-relevant hardware register layouts: changing a mask, shift, or name would affect low-level register programming and diagnostics.

Integration role: this file is a hardware contract layer. Driver code can read/modify/write fields by combining `*_MASK` and `*_SHIFT` constants rather than hard-coding bit positions. The visible `BIFPLR5_1_*` region appears to describe one PCIe logical port/register block, while the preceding `BIFPLR4_1_*` tail describes the previous port/block.

Risks and caveats:

- The chunk starts mid-token (`_14_MARGIN_TYPE_STATUS__SHIFT`) and ends mid-definition for `BIFPLR5_1_LANE_7_MARGINING_LANE_STATUS`, so surrounding context, include guards, file provenance, and later lane fields are not visible.
- Because this is bitfield data, off-by-one shifts or mask mismatches are high impact and hard to catch with normal compilation.
- Many definitions are repetitive; generated headers can hide copy/paste or generator errors, especially in lane-indexed groups and status/mask naming like `*_MASK_MASK`.
- Register width varies by field group: some masks are 8/16-bit style, others full 32-bit. Consumers must use access widths matching the actual register definitions from companion address headers.

Study notes: read these macros as register schema, not behavior. For any field, the naming pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. A typical extraction is `(value & FIELD_MASK) >> FIELD_SHIFT`; a typical update must clear the mask before inserting the shifted value. The most useful landmarks in this chunk are PCIe capability/control/status fields, AER/DPC error reporting fields, per-lane equalization/margining fields, and ESM data-rate capability bitmaps.
