## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.2.0 register bitfield header. It contains only preprocessor `#define` constants for register field shifts and masks, primarily for PCIe/CCIX/ESM capabilities under `BIFPLR3_0` and `BIFPLR4_0`.

Purpose: provide symbolic bit positions and masks for low-level AMD GPU driver code that reads, writes, or decodes NBIO PCIe configuration/register space. The visible section transitions from `BIFPLR3_0` enhanced-speed/CCIX-related fields into `BIFPLR4_0` PCI bridge/device capability fields.

Important symbols/configuration:
- `BIFPLR3_0_PCIE_ESM_CAP_3` through `_CAP_7`: ESM support bitmaps for granular data rates from roughly `14P0G` through `28P0G`.
- `BIFPLR3_0_DATA_LINK_FEATURE_*`: local/remote data link feature support and validity bits.
- `BIFPLR3_0_LINK_STATUS_16GT`, `LANE_*_EQUALIZATION_CNTL_16GT`: PCIe 16GT equalization status and per-lane DSP/USP TX preset fields for lanes 0-15.
- `BIFPLR3_0_MARGINING_*`: PCIe margining capability, readiness, and per-lane margining control/status fields for lanes 0-15.
- `BIFPLR3_0_PCIE_CCIX_*`: CCIX enhanced capability headers, ESM capability/control/status, 20GT/25GT per-lane equalization presets, and optimized TLP format support.
- `BIFPLR4_0_*`: a new address block comment, `nbio_pcie0_bifplr4_cfgdecp`, defining standard PCI/PCIe config fields: vendor/device IDs, command/status, class/revision, bridge bus/window registers, power management, PCIe capabilities, MSI, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, RP PIO logs, and ESM capability fields.

Dependencies are implicit: this header is consumed by C code using register access helpers elsewhere. It does not include functions, types, includes, or compile-time conditionals in the visible chunk. The macro naming convention encodes register, field, and whether the constant is a `__SHIFT` or `_MASK`.

Integration role: driver code can combine these masks and shifts with MMIO/config-space reads and writes to extract or set hardware bitfields. The `BIFPLR4_0` definitions mirror PCIe capability layout closely, so they likely support PCIe bridge/root-port programming, error reporting, link training/equalization, power management, ACS isolation, DPC handling, and ESM/CCIX feature control for AMD GPU NBIO blocks.

Risks:
- These constants are hardware ABI: incorrect mask/shift values can silently corrupt register programming or misdecode hardware state.
- Many repeated lane definitions increase copy/paste risk, especially lane number mismatches.
- Some field names end in duplicated suffixes, e.g. `BIFPLR4_0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; this appears mechanically generated and should not be “cleaned up” casually because consumers may depend on exact macro names.
- Numeric constants use `L` suffix and mixed 16/32-bit masks; callers must use suitably wide unsigned types to avoid sign or promotion surprises.
- This chunk ends mid-definition at `BIFPLR4_0_PCIE_ESM_CA`, so the visible view is incomplete.

Study notes:
- Treat this as register schema, not executable logic.
- Read macros in pairs: `FIELD__SHIFT` gives the bit offset; `FIELD_MASK` gives the selected bits before shifting down.
- Repeated structures are organized by capability block, then by register, then by field.
- `BIFPLR3_0` focuses on higher-speed PCIe/ESM/CCIX and lane tuning; `BIFPLR4_0` restarts a full PCIe config/capability map for another BIFPLR block.
