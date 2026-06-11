## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD NBIO 4.3.0 PCIe/NBIF configuration space. It contains only preprocessor constants, no functions or executable logic. The visible definitions map hardware register fields to `__SHIFT` bit positions and `__MASK` values for use by low-level AMDGPU/NBIO code when reading or writing memory-mapped or PCI configuration registers.

Important symbol families:

- `PSWUSCFG0_1_*`: PCIe capability, MSI, SSID, vendor-specific extended capability, VC, AER, ACS, multicast, LTR, ARI, Data Link Feature, 16GT/32GT PHY, equalization, and margining bitfields.
- `BIF_CFG_DEV0_RC1_*`: root-complex / bridge-style PCI config fields for vendor/device IDs, command/status, bus numbering, BARs, memory and I/O windows, ROM, PMI, PCIe capability, slot control/status, MSI, VC, AER, ACS, and lane equalization.
- Per-lane definitions are repeated for lanes `0` through `15`, covering 8GT, 16GT, 32GT equalization presets and PCIe margining lane control/status.
- A visible address block marker, `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, begins the `BIF_CFG_DEV0_RC1_*` group.

Dependencies are implicit: consumers must combine these masks/shifts with matching register address headers and AMDGPU register access helpers. This file itself depends only on the C preprocessor. The `L` suffix on constants indicates long integer literals, typical for generated ASIC register headers.

Integration role: this header is ABI/binary-tooling-relevant because the numeric masks define exact hardware register layouts. Any driver code using these constants can extract or modify fields such as PCIe link speed/width, AER status, MSI configuration, ACS isolation controls, LTR latency values, equalization state, and root-port windowing. Correctness depends on these constants matching the ASIC specification exactly.

Risks and sharp edges:

- The file is likely generated; manual edits are risky and hard to review.
- Many repeated lane/register families differ only by prefix, so copy/paste or generator errors can silently target the wrong bitfield.
- Some names encode policy-sensitive PCIe controls, especially ACS, AER masking/severity, MSI enable/data, link retraining, completion timeout, and power-management bits.
- The chunk begins mid-definition and ends mid-token (`#de`), so this is not a complete parseable view of the header.
- Similar-looking groups are not always identical: for example visible VC resource masks differ in at least one place between `PSWUSCFG0_1_PCIE_VC1_RESOURCE_CAP__MAX_TIME_SLOTS_MASK` and `BIF_CFG_DEV0_RC1_PCIE_VC1_RESOURCE_CAP__MAX_TIME_SLOTS_MASK`.

Study notes: read this as a hardware schema, not conventional code. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; driver code usually applies `(value & MASK) >> SHIFT` for reads or `(field << SHIFT) & MASK` for writes. When tracing behavior, first identify the register address from the companion address header, then use this file to decode fields.
