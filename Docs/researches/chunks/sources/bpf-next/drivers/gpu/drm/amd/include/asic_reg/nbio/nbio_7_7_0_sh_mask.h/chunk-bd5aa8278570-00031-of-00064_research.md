## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a partial view of an AMDGPU NBIO 7.7.0 ASIC register shift/mask header. It defines C preprocessor constants for bitfield extraction and programming of PCIe/NBIO configuration registers, using paired `__SHIFT` and `_MASK` macros. The visible region covers the end of `BIFPLR3_0` PCIe lane/CCIX definitions and a large portion of `BIFPLR4_0` PCIe root-port/config-space definitions.

Important symbol families include:

- `BIFPLR3_0_LANE_N_MARGINING_LANE_CNTL/STATUS`: per-lane PCIe lane-margining fields for lanes 2-15, with receiver number, margin type, usage model, and payload/status fields.
- `BIFPLR3_0_PCIE_CCIX_*`: CCIX capability, ESM capability/control/status, data-rate support, transport control, and per-lane 20GT/25GT equalization presets.
- `BIFPLR3_0_LINK_*_32GT`: PCIe 32GT capability/control/status masks for equalization, modified TS usage, precoding, and no-equalization signaling.
- `BIFPLR4_0_*`: PCI/PCIe configuration register fields for vendor/device ID, command/status, bridge bus windows, ROM BAR, interrupt line/pin, PM capability, PCIe capability, MSI, SSID, VSEC, VC, AER, ACS, multicast, L1 PM substates, DPC, RP PIO logging, and PCIe ESM capability fields.
- Repeated per-lane equalization controls appear for lanes 0-15, with downstream/upstream TX presets and RX preset hints.
- `BIFPLR4_0_PCIE_ESM_CAP_1` through visible start of `_CAP_7` encode many individual supported ESM data-rate bits such as `ESM_8P0G` through `ESM_28P0G`.

Dependencies are implicit: this header supplies constants to AMDGPU/NBIO code that reads or writes hardware registers through existing register access helpers elsewhere. It contains no functions, types, includes, or executable logic in the visible chunk. The ABI-relevant contract is the exact numeric value of every shift and mask; callers rely on these constants matching the hardware register specification.

Integration role: this file is part of the AMD DRM driver’s ASIC-specific register description layer. It likely pairs with address-definition headers and is consumed by low-level NBIO/PCIe setup, power management, error handling, link training, equalization, ACS/AER/DPC configuration, and diagnostic paths.

Risks and caveats:

- The chunk begins mid-token with `efine`, so the first visible macro is truncated and cannot be assessed as valid source from this slice alone.
- These macros are mechanically repetitive and error-prone if edited by hand; a single wrong mask/shift can silently corrupt hardware programming.
- Several fields are write/control or status/error related, including AER, DPC, ACS, MSI, link retrain/equalization, and power-management controls, so misuse can affect PCIe stability, isolation, interrupt delivery, or recovery behavior.
- Some masks use `L` suffix constants and cover full 32-bit fields such as `0xFFFFFFFFL`; consumers must use appropriately sized unsigned register types to avoid sign-extension or narrowing surprises.

Study notes: treat this as generated hardware metadata, not hand-authored business logic. Read names structurally: `REGISTER__FIELD__SHIFT` gives the bit position, and `REGISTER__FIELD_MASK` gives the field mask before shifting/extraction. For understanding behavior, map these definitions to call sites that use the same `BIFPLR3_0_` or `BIFPLR4_0_` prefixes rather than trying to reason from this header alone.
