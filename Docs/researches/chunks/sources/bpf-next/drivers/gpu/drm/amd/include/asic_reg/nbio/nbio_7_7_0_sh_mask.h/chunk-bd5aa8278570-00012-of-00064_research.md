## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, with no functions, structs, includes, or executable logic visible. The chunk starts mid-definition and ends mid-line, so it is only a partial view.

Important symbol groups:

- `BIFPLR5_*`: PCIe/BIF physical-layer/root-port-like register fields for PCI config space capabilities, including bridge/window fields, power management, PCIe capability/status, slot/root control, MSI, VSEC, VC, serial number, AER, DPC, ESM, CCIX, DLF, 16GT PHY, margining, and per-lane equalization/margining controls.
- Repeated capability list layouts use common fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` with masks like `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`.
- Error reporting fields cover uncorrectable/correctable PCIe status, masks, severity, TLP header logs, root error commands, DPC status, and RP PIO status/mask/severity/system-error/exception.
- Per-lane macros exist for lanes `0..15` across PCIe equalization, 16GT presets, ESM 20GT/25GT presets, and margining control/status.
- `BIF_BX_PF0_*` and `BIF_BX0_*`: indirect MMIO/PCIe index-data access registers, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt control bits, and GFX MMIO register CAM remap/control fields.
- `RCC_STRAP0_RCC_BIF_STRAP*`: strap/fuse/ROM configuration bitfields for PCIe generation disabling, VGA/BIOS ROM behavior, error-ignore behavior, margining, DLF/16GT enablement, LTR, power/link behavior, and access restrictions.

Dependencies are purely textual: consumers must include this header and combine `__SHIFT` and `__MASK` constants with register reads/writes. The visible chunk provides bit positions only; actual register addresses are not present here and are presumably supplied by companion address headers or generated register definitions.

Integration role: this is hardware ABI surface for the AMD DRM driver. Driver code can use these macros to extract, set, or validate individual NBIO/PCIe configuration bits without hardcoding numeric masks at call sites. Because these constants describe device registers, their correctness directly affects PCIe link setup, error handling, power management, interrupt behavior, and low-level GPU MMIO routing.

Risks and cautions:

- Treat as generated hardware description. Manual edits are high risk because one incorrect shift/mask silently changes register programming.
- Some names intentionally produce doubled suffixes, e.g. `...ERR_MASK__DLP_ERR_MASK_MASK`, because the field itself is named `*_MASK`; this is awkward but likely mechanically generated.
- Many fields are replicated per lane and per feature generation. Copy/paste or generator drift could create lane-specific mismatches that are hard to detect by review alone.
- Constants use `L`-suffixed literals. Code using them should keep unsigned-width expectations clear when combining with 32-bit register values.
- The chunk is truncated at `RCC_STRAP0_RCC_BIF_STRAP2__STRAP_PCIESWUS_INDEX_APER_RANGE_MASK`, so the final mask value and later fields are not visible.

Study notes: read this as a register map, not as algorithmic code. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For field extraction, consumers typically apply the mask and shift; for writes, values must be shifted into position and masked. The most ABI-relevant areas in this chunk are PCIe capability/AER/DPC definitions, link/equalization/margining controls, indirect index-data accessors, and strap fields that gate hardware features.
