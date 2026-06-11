## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Partial view of an AMDGPU NBIO 7.7.0 register shift/mask header. This chunk is entirely preprocessor constants: each register field gets a `__SHIFT` and `MASK` macro for extracting, setting, or testing bitfields in memory-mapped PCIe/NBIO configuration registers. The chunk begins mid-definition, so the first visible line is truncated.

Important symbol groups visible:

- `BIF_CFG_DEV1_RC0_*` and `BIF_CFG_DEV2_RC0_*`: PCIe root-complex/device configuration-space field definitions.
- Per-lane PCIe equalization controls for lanes `0..15`, both 8GT-style fields and `16GT` fields.
- PCIe extended capability blocks: ACS, DLF, PHY 16GT, margining, device serial number, AER, VC, vendor-specific capabilities.
- PCI/PCIe config fields: vendor/device ID, command/status, BARs, bus numbers, bridge control, MSI, PM, slot/root/link/device capabilities and controls.
- AER fields for correctable/uncorrectable status, masks, severity, root error command/status, TLP header/prefix logs.
- `BIF_BX_PF1_MM_INDEX/DATA/INDEX_HI`: indexed MMIO access fields.
- `BIF_BX1_PCIE_INDEX/DATA` and scratch registers: indirect PCIe access and BIOS/SBIOS scratch storage.
- `BIF_BX1_BIF_{RLC,VCE,UVD}_INTR_CNTL`: interrupt-control bit masks for command completion, hang recovery, FLR-needed, VM-busy transitions.
- `BIF_BX1_GFX_MMIOREG_CAM_*`: MMIO register CAM address/remap/control/completion constants.
- `RCC_STRAP1_RCC_BIF_STRAP0/1`: boot/fuse/strap configuration bits for PCIe generation disable/kill, VGA/ROM, error-ignore modes, margining, DLF, PHY 16GT, aperture settings, and reset behavior.

Dependencies are implicit C preprocessor use only. This file does not define functions, storage, or types in the visible chunk. It depends on consumers knowing the corresponding register addresses from companion ASIC register offset headers and applying the masks/shifts consistently, typically through AMDGPU register read/write helpers.

Integration role: this header is ABI/binary-tooling relevant because the constants encode hardware register layout. Driver code can include it to avoid hard-coded bit positions when programming PCIe capabilities, reading status/error registers, configuring link features, or decoding strap state. The macro naming mirrors register block hierarchy, so it also serves as generated hardware documentation.

Risks and caveats:

- Values are raw hardware contracts; an incorrect mask or shift would silently corrupt register programming or status decoding.
- Many groups repeat across lanes and devices, making copy-generation errors plausible and hard to spot manually.
- Some field names include `MASK` twice, such as `...UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; this appears naming-derived rather than necessarily erroneous.
- Reserved fields are exposed with full-width masks in some registers; consumers must still avoid writing reserved bits unless hardware documentation permits it.
- The chunk is partial, so include guards, generation provenance, register offsets, and nearby related macros are not visible.

Study notes: read these macros as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. To set a field, clear `MASK`, then OR `(value << SHIFT) & MASK`. To test a one-bit field, mask directly. The repeated lane sections are useful for recognizing PCIe Gen3/Gen4 equalization and margining patterns across x16 links.
