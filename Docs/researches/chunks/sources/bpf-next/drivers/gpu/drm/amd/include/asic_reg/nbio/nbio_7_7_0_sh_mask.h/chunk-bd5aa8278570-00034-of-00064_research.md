## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 7.7.0 register bitfield mask/shift header. It defines C preprocessor constants for PCIe/BIF port register fields, mostly as paired `__SHIFT` and `_MASK` macros for extracting or composing 32-bit MMIO register values.

Important visible symbol families:

- `BIFP2_0_*`: tail end of the BIFP2 PCIe block, covering link-control straps, L1 power-management substates, equalization coefficients, TX replay/credits, and flow-control credit registers.
- `BIFP3_0_*`: full visible block for `addressBlock: nbio_pcie0_bifp3_pciedir_p`, including port control, requester ID, lane status, RX/TX control, error injection, link training, link width/speed, equalization, L1 PM substates, save/restore, clock gating overrides, and FC credit accounting.
- `BIFP4_0_*`: beginning of `addressBlock: nbio_pcie0_bifp4_pciedir_p`, structurally repeating the same register layout for another PCIe port instance.

The macros encode hardware ABI details: field positions such as `BIFP3_0_PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE__SHIFT`, bit masks such as `BIFP3_0_PCIE_LC_SPEED_CNTL__LC_GEN5_EN_STRAP_MASK`, and full-register fields like scratch/reserved or FCH target address masks using `0xFFFFFFFFL`. The repeated BIFP2/BIFP3/BIFP4 prefixes indicate per-port register instances with nearly identical fields.

Dependencies are implicit rather than source-level: this header provides constants to AMD DRM driver code that reads/writes NBIO/PCIe registers through register access helpers elsewhere. It has no functions, types, includes, or runtime logic in the visible chunk.

Integration role: this file is part of the low-level ASIC register interface. Driver code can combine these masks/shifts with register addresses from companion headers to configure PCIe link training, ASPM/L1 substate behavior, speed negotiation up to Gen5/32GT, lane width negotiation, replay/ACK behavior, error reporting/injection, flow-control credits, and equalization settings.

Risks and maintenance notes:

- The constants are hardware-contract data; a wrong bit mask or shift can silently misprogram PCIe link behavior.
- Many fields are status/control mixed in the same register families, so callers must preserve unrelated bits when updating one field.
- Several masks occupy high bits, including `0x80000000L`; call sites should use unsigned-width-safe operations.
- The chunk starts mid-definition and ends mid-`BIFP4_0_PCIE_RX_CNTL3`, so surrounding include guards, register address definitions, and complete BIFP4 coverage are not visible here.

Study notes: read these macros as a register map, not normal application code. The pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values are intended for `(reg & MASK) >> SHIFT` extraction or `(value << SHIFT) & MASK` composition. The repeated port blocks are useful for comparing per-port consistency and spotting generated-table anomalies.
