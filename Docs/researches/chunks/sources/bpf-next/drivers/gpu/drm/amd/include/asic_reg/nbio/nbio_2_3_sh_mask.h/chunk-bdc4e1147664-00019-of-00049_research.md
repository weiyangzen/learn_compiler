## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD DRM/NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `BIF_CFG_DEV0_EPF0_VF22`, `VF23`, `VF24`, and the beginning of `VF25`, with the tail of `VF21` ARI fields at the start. There are no functions, types, includes, or executable logic visible.

Important symbols are consistently named as:

- `...__FIELD__SHIFT`: bit offset of a field.
- `...__FIELD_MASK`: bit mask for extracting/updating that field.
- Repeated address blocks: `nbio_nbif0_bif_cfg_dev0_epf0_vf22_bifcfgdecp`, `vf23`, `vf24`, `vf25`.

The covered register groups mirror PCI/PCIe configuration space for each VF-like block: vendor/device IDs, command/status, class/revision/header/BIST, BARs, subsystem IDs, ROM base, capability pointers, interrupt line/pin, PCIe capability/control/status, MSI/MSI-X, vendor-specific enhanced capabilities, AER status/mask/severity/control/header logs, ATS, and ARI. Masks use hex literals with `L` suffix and range from byte/word fields (`0xFFL`, `0xFFFFL`) to full 32-bit fields (`0xFFFFFFFFL`).

Dependencies are implicit rather than declared: consumers elsewhere likely include this header to compose register reads/writes using these masks and shifts. This file’s integration role is ABI/hardware-interface critical: it maps symbolic names to fixed hardware bit positions for AMD NBIO PCIe configuration registers. Incorrect values would affect low-level PCIe capability reporting, error handling, MSI/MSI-X setup, ATS/ARI control, or VF configuration.

Risks and gotchas:

- The content is highly repetitive across VF numbers; copy-generation errors would be hard to spot manually.
- Some names intentionally produce doubled suffixes such as `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because both the register and field contain “MASK”.
- Field widths must be interpreted with both `SHIFT` and `MASK`; many fields are multi-bit, not booleans.
- The chunk is partial: it starts after earlier `VF21` definitions and ends mid-`VF25_DEVICE_CNTL2` at `ATOMICOP_REQUEST_EN_MASK`, so this view is not enough to validate the full header or guard structure.

Study notes: treat this as generated hardware metadata, not hand-written driver logic. The useful pattern is register block repetition by VF index, with identical PCIe field layouts per VF. When studying consumers, look for macros that combine `*_MASK` and `*_SHIFT` for read-modify-write operations and verify the selected VF index matches the intended PCIe function.
