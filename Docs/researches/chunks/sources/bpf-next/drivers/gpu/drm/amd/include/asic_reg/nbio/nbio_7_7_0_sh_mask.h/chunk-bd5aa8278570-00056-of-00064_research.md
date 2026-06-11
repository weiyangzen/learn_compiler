## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.7.0. It defines `_SHIFT` and `_MASK` macros used to encode/decode PCIe/NBIO configuration registers, especially BIF/PCIe root-complex capability, link, error-reporting, equalization, CCIX, and lane margining fields.

Important visible macro families:

- `BIFPLR5_1_*`: PCIe/CCIX and high-speed link definitions, including lane margining for lanes 14-15, CCIX capability/header/control/status, ESM data-rate support, 20GT/25GT equalization presets for lanes 0-15, 32GT link capability/control/status, and optimized TLP controls.
- `BIF_CFG_DEV0_RC1_*`: PCI config-space style fields for device 0 root complex 1. Covers vendor/device IDs, command/status, bridge bus/window registers, power management, PCIe capability, device/link/slot/root controls, MSI, vendor-specific enhanced capability, VC resources, serial number, AER, secondary PCIe capability, ACS, DLF, 16GT PHY capability, 16GT equalization, and lane margining for lanes 0-15.
- `BIF_CFG_DEV1_RC1_*`: starts an almost identical register-map namespace for device 1 root complex 1. The visible portion reaches through `DEVICE_CAP2` and is truncated mid-definition.

Dependencies are implicit: this header supplies constants to C code that performs register reads/writes using AMDGPU register access helpers elsewhere. No functions, structs, includes, or executable logic appear in this chunk. The macro naming convention encodes register block, register name, field name, and whether the value is a shift or mask.

Integration role: these constants are ABI/binary-tooling relevant because they describe exact hardware bit layouts. Driver code can combine them with register offsets from companion headers to set fields such as PCIe link speed, equalization state, MSI configuration, AER masks/severity, ACS controls, and lane margining payload/status without hard-coding bit positions.

Risks:

- Off-by-one or stale masks would directly corrupt hardware register programming; many fields are repeated per lane and per device, making copy-generation errors hard to spot manually.
- Some names contain repeated suffixes like `*_MASK_MASK` for mask-register fields, which is awkward but likely intentional naming from the generator; consumers must use the exact macro names.
- Several registers expose interrupt, error-reporting, reset, link retrain, ACS, and power-management controls. Incorrect writes could affect PCIe stability, isolation, or error handling.
- The chunk begins and ends mid-file, so header guards, includes, companion address macros, and later `DEV1` definitions are not visible here.

Study notes:

- Treat this as hardware schema, not algorithmic code.
- Pattern is consistent: field value extraction is usually `(reg & FIELD_MASK) >> FIELD_SHIFT`; writes require clearing `FIELD_MASK` and OR-ing `(value << FIELD_SHIFT) & FIELD_MASK`.
- Repeated lane blocks show common layouts: 8GT uses downstream/upstream TX preset and RX hint fields; 16GT/20GT/25GT blocks use DSP/USP TX preset nibbles.
- PCIe capability blocks mirror standard PCIe config-space concepts: device/link/slot/root capability and control, AER status/mask/severity, MSI, ACS, DLF, and margining.
