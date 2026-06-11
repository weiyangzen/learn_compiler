## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO register bitfield header. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible range starts mid-definition for `BIF_CFG_DEV0_EPF7_0_*`, then transitions at `// addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` into `BIF_CFG_DEV1_EPF0_0_*`. The chunk ends mid-macro, so the file view is incomplete.

Important symbols are all `#define` macros following the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset of a field.
- `REGISTER__FIELD_MASK`: mask for the field in the register value.

Visible register groups cover PCI/PCIe configuration space for AMD NBIO endpoints: vendor/device IDs, PCI command/status, revision/class/header/BIST, BARs, subsystem IDs, capability pointers, power management, PCIe capabilities, link capabilities/control/status, MSI/MSI-X, vendor-specific enhanced caps, advanced error reporting, BAR enhanced caps, power budget, DPA, ACS, PASID, ARI, LTR, DLF, 16GT PHY, lane equalization, and margining controls/status.

The `BIF_CFG_DEV0_EPF7_0_*` portion includes PCIe capability, device/link control and status, MSI/MSI-X, AER, BAR sizing/control, power budget, DPA, ACS, PASID, and ARI fields. The `BIF_CFG_DEV1_EPF0_0_*` portion repeats much of the same PCIe config-space structure and adds visible groups for virtual channels, secondary PCIe capability/link equalization, 16GT PHY status/presets, data link feature support, LTR, and per-lane margining controls/status.

Dependencies are purely preprocessor-level in this chunk: no includes, types, functions, or data structures are visible. Consumers must supply register reads/writes and combine these masks/shifts with actual register addresses from elsewhere. The `L` suffix on masks means these constants are C long integer constants; callers should still use appropriately sized unsigned register types to avoid sign/width surprises.

Integration role is hardware ABI description. These macros let DRM/AMD GPU code extract and update NBIO PCIe config fields without hard-coded bit positions. Because many names encode device/function/address-block identity, correctness depends on using the macro family matching the target endpoint, such as `DEV0_EPF7_0` versus `DEV1_EPF0_0`.

Main risks are mechanical: wrong mask/shift pairs can silently corrupt adjacent hardware fields; using a 16-bit field mask on a 32-bit register or vice versa can lose data; reserved fields such as `DEVICE_STATUS2__RESERVED` and `LINK_CAP_16GT__RESERVED` should not be treated as meaningful capability bits. The repeated per-lane and per-BAR patterns also make copy/paste errors hard to spot.

Study notes: read these macros as a register map, not as logic. Group by the comment immediately above each block, then pair each `__SHIFT` with its same-named `_MASK`. For field extraction, the intended pattern is `(reg & MASK) >> SHIFT`; for insertion, clear with `~MASK` and OR the shifted value masked back into place.
