## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, with no executable logic. The visible area covers PCIe capability/configuration fields for `BIFPLR4_0` and then begins the `addressBlock: nbio_pcie0_bifplr5_cfgdecp` definitions for `BIFPLR5_0`.

Important symbol families:

- `BIFPLR4_0_PCIE_ESM_CAP_[1-7]`: per-bit masks/shifts for ESM supported data-rate capability ranges, from roughly `8P0G` through `28P0G`.
- `BIFPLR4_0_DATA_LINK_FEATURE_*`: data link feature capability/status fields, including local/remote DLF support and valid/exchange-enable flags.
- `BIFPLR4_0_LINK_*_16GT`: 16 GT/s enhanced capability, status, parity mismatch, and lane equalization controls.
- `BIFPLR4_0_LANE_[0-15]_EQUALIZATION_CNTL_16GT`: repeated per-lane DSP/USP TX preset fields.
- `BIFPLR4_0_MARGINING_*` and `LANE_[0-15]_MARGINING_*`: PCIe margining capability, port status, and per-lane control/status payload fields.
- `BIFPLR4_0_PCIE_CCIX_*`: CCIX capability headers, ESM required/optional capability, ESM status/control, 20 GT/s and 25 GT/s per-lane equalization presets, and CCIX optimized TLP format control.
- `BIFPLR5_0_*`: PCI/PCIe config-space style fields for vendor/device IDs, command/status, bridge windows, PM capability, PCIe capability, MSI, VC, AER, ACS, multicast, L1 PM substate, DPC, and RP PIO status/mask.

Dependencies are purely preprocessor-level: consumers must include this header and combine masks/shifts with register reads/writes from elsewhere. The chunk itself imports nothing and declares no types. Naming convention encodes register block, register name, field name, and whether the constant is a `__SHIFT` or `_MASK`.

Integration role: this file is ABI/hardware-description glue for AMD GPU kernel code. Driver code can use these constants to extract, test, or compose fields in NBIO PCIe configuration registers without hard-coded bit positions. The `BIFPLR5_0` block mirrors many standard PCI/PCIe capability layouts, making it relevant to link training, power management, error reporting, MSI, ACS isolation, DPC containment, and lane equalization paths.

Risks:

- The chunk starts mid-definition and ends mid-definition, so the visible slice is incomplete.
- These constants must match hardware register specifications exactly; a wrong mask or shift can silently corrupt PCIe config behavior.
- Many repeated per-lane definitions are mechanically similar, so copy-generation errors are possible and hard to spot by review.
- Some field names include repeated words such as `*_MASK_MASK`, which appears intentional from the register field name but can be confusing in call sites.
- Literal suffixes vary by mask width but use `L`; consumers should avoid assuming signedness or native word size beyond normal kernel macro usage.

Study notes: read this as a register map, not as business logic. The key pattern is `value = (reg & FIELD_MASK) >> FIELD__SHIFT`; writes require clearing the mask first, then shifting the encoded value into place. For comprehension, group fields by capability: ESM/CCIX for high-speed link modes, equalization/margining for physical link tuning, AER/DPC/RP PIO for error handling, and ACS/VC/MC for routing/isolation features.
