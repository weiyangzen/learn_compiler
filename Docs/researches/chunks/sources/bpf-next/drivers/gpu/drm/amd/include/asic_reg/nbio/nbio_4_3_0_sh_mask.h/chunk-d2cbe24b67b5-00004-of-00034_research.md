## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register field mask/shift header. It defines C preprocessor constants for bit positions and masks used to access NBIO 4.3.0 PCIe/config-space registers. There are no functions or types here, only `#define` symbols mapping register fields to `__SHIFT` and `_MASK` constants.

Important visible symbol groups:

- `RCC_DEV0_EPF0_VF15_GFXMSIX_*`: MSI-X vector table and pending-bit-array fields for VF15 graphics MSI-X entries, including message address low/high, message data, mask bit, and pending bits.
- `PSWUSCFG0_0_*`: PCIe switch/upstream configuration-space register fields under `addressBlock: nbio_pcie0_pswuscfg0_cfgdecp`. This includes standard PCI/PCIe config items such as vendor/device ID, command/status, class codes, BARs, bridge bus numbering, IO/memory windows, ROM BAR, capability pointers, PM, PCIe capability, MSI, SSID, VSEC, VC, AER, ACS, multicast, LTR, ARI, data-link feature, PHY 16GT/32GT, lane equalization, and lane margining fields.
- `BIF_CFG_DEV0_RC0_*`: root-complex BIF config-space fields under `addressBlock: nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`. It mirrors many PCIe config definitions from the PSWUSCFG block, with additional slot capability/control/status fields visible in this chunk.

Dependencies are implicit: consumers need the companion register address header or other ASIC register definitions to pair these masks/shifts with actual register offsets. This file likely integrates through AMDGPU register access helpers that perform read-modify-write operations using these constants.

The integration role is low-level ABI/hardware-description support. Driver code can use these constants to encode/decode PCIe capabilities, link state, AER status/masks/severity, MSI/MSI-X programming, ACS controls, VC mapping, and high-speed PHY equalization/margining state without hard-coding bit numbers.

Risks and caveats:

- The chunk starts mid-token (`HIFT 0x0`) and ends mid-symbol (`BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST_`), so file boundaries and include guards are not visible.
- These constants must exactly match hardware specification; a single bad mask or shift can corrupt config-space programming or misreport PCIe/AER state.
- Many field names repeat across blocks with different prefixes. Call sites must use masks from the matching address block, not just a similarly named PCIe field.
- Some masks use 16-bit-looking values and others 32-bit values with `L` suffixes; consumers should preserve expected register width and avoid sign-extension assumptions.
- Reserved fields are explicitly exposed in a few places, but writing reserved bits remains risky unless the consuming code preserves existing values.

Study notes: read this as a register map, not as executable logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; field extraction is typically `(value & MASK) >> SHIFT`, and field insertion is typically `(field << SHIFT) & MASK`. The most important conceptual clusters in this chunk are PCIe capability negotiation/control, error reporting via AER, interrupt delivery through MSI/MSI-X, and per-lane PCIe Gen3/Gen4/Gen5 equalization or margining controls.
