## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly under PCIe root-complex configuration blocks for `BIF_CFG_DEV1_RC_*` and `BIF_CFG_DEV2_RC_*`. The file is declarative: no functions, structs, control flow, or runtime logic are visible.

Important symbols are the paired `__SHIFT` and `_MASK` macros. They describe bit positions and bit ranges for PCI/PCIe configuration-space fields: vendor/device IDs, command/status, bridge windows, PM capability, PCIe capability, MSI, virtual channels, AER, ACS, data-link feature, 8GT/16GT equalization, link margining, reset timing, and per-lane controls/status. The repeated lane macros cover lanes `0..15`, with nearly identical fields for 8GT equalization, 16GT TX presets, and margining lane control/status.

The visible integration role is low-level register access support for AMD GPU kernel code. Other AMDGPU/NBIO code can include this header and use these masks with read-modify-write helpers to extract or set fields in hardware registers. The naming convention encodes the register block, device instance, register name, field name, and whether the macro is a shift or mask.

Dependencies are implicit C preprocessor use only. The constants are plain integer literals, mostly hex with `L` suffix. This chunk does not show include guards, address offsets, accessor macros, or users of these definitions.

Notable configuration groups visible:
- `BIF_CFG_DEV1_RC_PCIE_*`: continuation of device 1 PCIe capability and extended capability fields, including VC, AER, ACS, DLF, PHY 16GT, margining, and reset timing.
- `BIF_CFG_DEV2_RC_*`: start of `addressBlock: nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, covering conventional PCI bridge config, PCIe capability, MSI, vendor-specific capability, VC, AER, ACS, DLF, PHY 16GT, and margining.
- AER fields expose correctable/uncorrectable status, mask, severity, root error command/status, header logs, and TLP prefix logs.
- Link training fields expose current speed/width, target speed, retraining, equalization status, 8GT lane presets, and 16GT lane presets.
- ACS fields expose P2P redirection, upstream forwarding, translation blocking, source validation, and direct translated P2P controls.

Risks are typical for hardware register headers: any incorrect mask or shift can silently program the wrong hardware bit. Repeated per-lane and per-device blocks are especially vulnerable to copy-generation mistakes, but this chunk appears intentionally repetitive. Some fields are marked `RESERVED` with full-width masks; callers should avoid treating those as safe writable fields unless surrounding code or hardware documentation explicitly requires it. The chunk begins and ends mid-file, so include guards, provenance comments, and the remaining `DEV2` margining definitions are not visible.

Study notes: read macro names from left to right as a hardware path. For example, `BIF_CFG_DEV2_RC_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK` identifies the `MAX_PAYLOAD_SIZE` field in the `DEVICE_CNTL` register for the `DEV2_RC` PCIe block. A typical extraction pattern would be `(reg & MASK) >> SHIFT`; a typical update pattern would clear `MASK` then OR `(value << SHIFT) & MASK`. For this file, understanding PCIe capability layout and AMD NBIO block naming is more useful than looking for algorithmic behavior.
