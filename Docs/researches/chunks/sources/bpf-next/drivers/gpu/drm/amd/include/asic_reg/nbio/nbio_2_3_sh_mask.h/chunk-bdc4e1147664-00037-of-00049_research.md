## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a hardware bitfield definition header for AMD NBIO 2.3 PCIe/BIF register programming. It contains only preprocessor constants, organized by register name and `addressBlock` comments, with the standard pattern `__FIELD__SHIFT` plus `__FIELD_MASK` for packing/unpacking register values.

Important visible symbol groups:
- `PSWUSCFG0_1_PCIE_ESM_CAP_[5-7]`: dense bit-per-rate capability maps for ESM support at 20G/21G/22G/.../28G variants.
- `PSWUSCFG0_1_PCIE_DLF_*`, `DATA_LINK_FEATURE_*`: Data Link Feature capability/status fields.
- `PSWUSCFG0_1_PCIE_PHY_16GT_*`, `LINK_*_16GT`, `LANE_[0-15]_EQUALIZATION_CNTL_16GT`: 16 GT/s PCIe PHY/equalization status and per-lane preset controls.
- `PSWUSCFG0_1_PCIE_MARGINING_*`, `LANE_[0-15]_MARGINING_*`: PCIe lane margining capability, port status, per-lane control/status payload layout.
- `PSWUSCFG0_1_PCIE_CCIX_*`, `PCIE_CCIX_ESM_*`, `ESM_LANE_[0-15]_EQUALIZATION_CNTL_[20GT|25GT]`: CCIX and ESM-specific capabilities, control, status, and per-lane presets for higher data rates.
- `BIF_BX_PF0_MM_*`: MM index/data window fields for indirect register access.
- `BIF_CFG_DEV0_SWDS1_*`: a large PCI/PCIe config-space model for a bridge/downstream port, including base IDs, command/status, PM, MSI, SSID, VC, AER, ACS, DLF, 16GT PHY, equalization, and margining.
- `BIF_CFG_DEV0_EPF0_1_*`: endpoint-function config-space definitions begin here, but the chunk ends mid-macro.

Dependencies and integration role:
- This header does not implement logic; it is consumed by low-level AMDGPU/NBIO code that reads/writes registers and composes field values using these masks/shifts.
- It implicitly depends on matching register offset/address headers elsewhere; this file only defines field layout, not register addresses.
- Naming mirrors PCIe/CCIX capability structures, so driver code can map hardware register words onto standard protocol concepts like AER, MSI, ACS, VC, equalization, and margining.

Risks:
- The file is highly repetitive and lane-expanded, so copy/paste or generation errors are hard to spot manually.
- Consumers must apply masks/shifts exactly; off-by-one or wrong-register use will silently program incorrect hardware behavior.
- Some fields are marked `RESERVED`; writing nonzero values there would be risky in hardware-facing code.
- The chunk is partial, so any conclusions about completeness of a register block or endpoint definitions should be avoided.

Study notes:
- Treat `addressBlock` comments as the main structure.
- Read one register family vertically: capability header -> cap/control/status -> per-lane controls.
- The `SWDS1` block is especially important because it models bridge-facing PCIe config space in detail, including AER/ACS/VC/16GT/margining extensions.
- Repeated `LANE_[0-15]` definitions show the hardware exposes explicit per-lane tuning and diagnostics rather than a compact array abstraction.
