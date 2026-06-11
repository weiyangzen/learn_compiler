## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.2.0. It defines C preprocessor constants for register field shifts and masks, with no functions, types, or executable logic. The visible region covers PCIe/CCIX, lane margining, equalization, root-complex configuration space, MSI, AER, ACS, virtual channel, data-link feature, and 16GT PHY capability fields.

Important symbol families:

- `BIFPLR6_1_LANE_{0..15}_MARGINING_LANE_{CNTL,STATUS}`: per-lane PCIe margining control/status field definitions. Each lane repeats receiver number, margin type, usage model, and payload fields with masks like `0x0007L`, `0x0038L`, `0x0040L`, `0xFF00L`.
- `BIFPLR6_1_PCIE_CCIX_*`: CCIX enhanced capability fields, including capability headers, ESM capability/status/control, supported ESM data rates, optimized TLP format support, and per-lane 20GT/25GT equalization presets.
- `BIF_CFG_DEV0_RC1_*`: PCI/PCIe root-complex config-space fields for device 0, including vendor/device ID, command/status, bridge windows, power management, PCIe capability, link/device/slot/root controls, MSI, subsystem ID, vendor-specific capabilities, VC, serial number, AER, ACS, DLF, 16GT PHY, and margining.
- `BIF_CFG_DEV1_RC1_*`: starts the same root-complex config-space field pattern for device 1; the chunk ends mid-definition in `BIF_CFG_DEV1_RC1_LINK_CAP`.

Dependencies are implicit preprocessor use only. This header depends on consumers knowing the corresponding register addresses from companion address/header files; this file only supplies masks and bit shifts. The naming convention suggests it is paired with address definitions and used by AMDGPU low-level register access macros to compose, extract, or test register fields.

Integration role: this file is ABI/binary-tooling relevant because these constants encode hardware register layouts. Callers likely use these masks to read/write MMIO or PCI config registers safely without hard-coded bit positions. The repeated per-lane definitions support code that configures or diagnoses PCIe link training, margining, equalization, and error reporting across x16 links.

Risks:

- Any incorrect mask or shift silently corrupts hardware programming or status interpretation.
- The chunk begins in the middle of a symbol group (`ATUS` appears as a fragment), so context before this chunk is unavailable.
- Repeated lane blocks are mechanically similar; copy-generation mistakes would be hard to detect by review alone.
- Several fields are named `RESERVED`; consumers should avoid treating those as stable programmable bits.
- The `L` suffix makes constants signed/long-width dependent in C expressions; this is conventional in these headers but can matter in static analysis or non-C tooling.

Study notes: read this as a register schema, not implementation. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For extraction, consumers generally apply `value & MASK` then shift by `SHIFT`; for writes, they shift the field value and mask it into the register. The visible register families map closely to PCIe capability structures, so PCIe spec knowledge is useful when interpreting names like AER, ACS, VC, MSI, DLF, link capability, and equalization.
