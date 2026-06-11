## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.7.0 BIF/PCIe configuration space. It defines C preprocessor constants for register field shifts and masks, with names following:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The visible chunk covers the tail of `BIF_CFG_DEV1_RC1_*` and a large part of `BIF_CFG_DEV2_RC1_*`, both under BIF configuration/root-complex style register blocks.

Important symbol groups:

- `BIF_CFG_DEV1_RC1_*`: PCIe capability and extended capability fields for device/root complex 1, including Device Control 2, Link Cap/Control/Status 2, MSI, SSID, VSEC, VC, AER, ACS, DLF, 16GT PHY, lane equalization, and lane margining.
- `BIF_CFG_DEV2_RC1_*`: starts at `// addressBlock: nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` and repeats a similar PCI/PCIe config model for device/root complex 2.
- PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, bus numbering, I/O and memory windows, interrupt line/pin, bridge control.
- Power management: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe base capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root control/status.
- PCIe extended capability fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI fields: capability list, message control, address low/high, data, extended data, and 64-bit data variants.
- AER fields: uncorrectable/correctable error status, masks, severity, header logs, root error command/status/source ID, TLP prefix logs.
- Link training/equalization: per-lane 8GT equalization controls for lanes 0-15 and 16GT equalization/status/parity macros.
- ACS/DLF/margining: Access Control Services capability/control, Data Link Feature capability/status, and per-lane margining control/status.

Dependencies are purely preprocessor-level. This chunk does not include functions, structs, includes, enums, or executable logic. It is intended to be consumed by AMDGPU driver code that reads, writes, masks, or shifts hardware MMIO/config-register values.

Integration role: these macros are ABI-adjacent hardware interface definitions. Driver code can use them to construct register values and decode hardware state without hard-coding bit positions. The companion address/header files, not shown here, likely provide register offsets; this file provides only field layout.

Risks and maintenance notes:

- These constants must match silicon/register documentation exactly; a wrong mask or shift can silently program the wrong PCIe/NBIO behavior.
- Many fields repeat across `DEV1` and `DEV2`; copy-generation mistakes are plausible and hard to spot manually.
- Several masks use 16-bit and 32-bit widths with `L` suffixes. Consumers should use appropriately sized unsigned types to avoid sign/width surprises.
- Reserved fields are defined with full masks, but reserved bits generally should not be written unless hardware documentation explicitly allows it.
- The chunk is partial: it begins after an incomplete preceding line and ends mid-symbol at `BIF_CFG_DEV2_RC1_LA`, so surrounding include guards, file generation comments, offsets, and the remaining lane definitions are not visible.

Study notes:

- Treat this file as hardware schema, not algorithmic code.
- Read paired `*_SHIFT` and `*_MASK` definitions together; field extraction usually follows `(reg & MASK) >> SHIFT`.
- The `DEV1` and `DEV2` sections are structurally similar, which helps compare capabilities but also makes manual edits risky.
- For compiler or tooling research, this is useful as a stress case for macro-heavy C headers, long identifiers, generated register maps, and bitfield constant indexing.
