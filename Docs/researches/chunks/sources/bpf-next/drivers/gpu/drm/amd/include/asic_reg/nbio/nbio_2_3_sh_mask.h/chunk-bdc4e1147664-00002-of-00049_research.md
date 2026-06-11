## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD NBIO 2.3 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly following `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, structs, includes, or executable code visible here.

Purpose: provide bit positions for AMD GPU DRM code that reads or writes NBIO/PCIe configuration registers. The visible portion covers PCI/PCIe bridge and endpoint config fields, including power management, MSI, PCIe capabilities, virtual channels, advanced error reporting, lane equalization, ACS, multicast, LTR, ARI, L1 PM substates, ESM, data link feature, 16GT PHY, margining, and CCIX-related registers.

Important symbols/configuration:
- `PSWUSCFG0_0_*`: large block of PCI/PCIe config-space-like fields for a PSWUSCFG function, including `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_STATUS`, `DEVICE_CAP2`, AER status/mask/severity, lane equalization, ESM, CCIX, and margining fields.
- `BIF_CFG_DEV0_EPF0_0_*`: begins after `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, defining endpoint function 0 PCI config fields such as vendor/device ID, command/status, class code, BARs, ROM BAR, capability pointer, PM capability, PCIe capability, device/link controls.
- Repeated lane blocks exist for lanes `0..15`, with identical field layouts for equalization, 16GT equalization, ESM 20GT/25GT equalization, and margining control/status.
- Masks are already shifted into register position; extraction would typically be `(value & MASK) >> SHIFT`.

Dependencies and integration role: visible code has no direct dependencies, but it is intended to be included by AMDGPU/DRM hardware access code alongside matching register address definitions. It is ABI/binary-tooling relevant because these constants encode hardware register layouts; a wrong mask or shift changes actual MMIO/config-space behavior.

Risks:
- This appears generated; manual edits are risky and can silently break hardware programming.
- Some names intentionally look redundant, e.g. `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because both the register and field contain “MASK”.
- Widths vary between 8, 16, and 32-bit fields, but constants use `L`; callers must use the correct register access width.
- Reserved fields are exposed as masks in places, but writing reserved bits may be unsafe unless hardware docs explicitly allow it.
- This is a partial chunk: include guards, register address macros, and consumers are not visible.

Study notes: compare paired capability/control/status groups together. For example, `*_DEVICE_CAP` advertises supported features, while `*_DEVICE_CNTL` enables or configures them. The `PSWUSCFG0_0_DEVICE_CNTL` bit 15 is `BRIDGE_CFG_RETRY_EN`, while the later `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL` bit 15 is `INITIATE_FLR`, showing that similar PCIe layouts can diverge by block/function.
