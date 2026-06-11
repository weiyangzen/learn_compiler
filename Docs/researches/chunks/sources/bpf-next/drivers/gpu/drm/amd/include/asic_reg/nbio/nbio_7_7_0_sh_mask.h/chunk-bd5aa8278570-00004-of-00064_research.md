## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a partial view of an AMD GPU NBIO register field-mask header. It defines C preprocessor constants for bit shifts and masks, mostly for PCI/PCIe configuration-space registers under `BIF_CFG_DEV0_EPF*` address blocks. The visible portion covers the tail of `EPF1`, complete-looking blocks for `EPF2` and `EPF3`, and the beginning of `EPF4`.

Important symbols are all `#define` register-field helpers of the form:

- `...__FIELD__SHIFT`
- `...__FIELD_MASK`

The visible `EPF1` area includes PCIe lane equalization and margining controls/status for lanes 0-15, plus VF resizable BAR capability/control masks. Lane equalization fields split DSP/USP 16GT TX presets into low/high nibbles. Margining lane control/status uses receiver number, margin type, usage model, and payload fields.

The `EPF2` and `EPF3` blocks repeat a PCIe endpoint-function configuration layout: vendor/device IDs, command/status, revision/class/header/BIST, BARs, subsystem IDs, ROM base, interrupts, PM capability/status, PCIe capability, device/link capability/control/status, MSI/MSI-X, SATA capability/IDP registers, vendor-specific extended capability, AER status/mask/severity/header logs, resizable BAR capability/control, power budget, DPA, ACS, PASID, and ARI. Masks use `L` integer suffixes and encode 8-, 16-, and 32-bit register fields.

Dependencies are implicit: consumers must include this header alongside the matching address-offset header for `nbio_7_7_0`, because this file only exposes field masks/shifts, not register addresses or accessors. It is intended for low-level AMD DRM driver code that reads/writes MMIO or PCI configuration registers using generated symbolic bit definitions.

Integration role: this header provides ABI/hardware-contract constants between driver code and NBIO hardware register layouts. It lets driver code construct values and extract fields without hard-coded literals. Because names include endpoint function numbers (`EPF2`, `EPF3`, etc.), callers select the correct function-specific register macro rather than sharing one generic definition.

Risks and caveats:

- This is generated-style hardware description code; manual edits are high risk because one wrong shift or mask silently corrupts register programming.
- Many blocks are near-identical across endpoint functions, so copy/paste or generator errors can be hard to detect by review alone.
- The chunk begins mid-definition and ends mid-`EPF4_COMMAND`, so file guards, includes, earlier address blocks, and later definitions are not visible.
- Some masks define fields named `...MASK_MASK` where the field itself is named `...MASK`; this is intentional naming but easy to misread.
- Register width matters: some fields are 16-bit PCI config fields while others are full 32-bit extended capability registers.

Study notes: read the macro name right-to-left: block/function, register, field, then whether it is a shift or mask. For extracting a field, use `(value & FIELD_MASK) >> FIELD__SHIFT`; for setting one, shift first and mask to avoid leaking bits. Compare repeated `EPF2`/`EPF3` blocks when learning the layout, since the repetition reveals the standard PCIe capability structure.
