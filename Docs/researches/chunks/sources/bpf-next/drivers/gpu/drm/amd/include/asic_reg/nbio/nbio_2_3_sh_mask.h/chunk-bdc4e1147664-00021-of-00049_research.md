## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Partial header chunk containing AMD NBIO 2.3 register field definitions. The visible content is entirely C preprocessor constants: `__SHIFT` bit positions and `_MASK` bit masks for PCIe/BIF configuration-space and MSI-X table fields.

Important symbols are grouped by register block comments. The chunk starts at the tail of `BIF_CFG_DEV0_EPF0_VF28_*`, then defines complete-looking repeated PCIe config macros for `VF29` and `VF30`, including vendor/device IDs, PCI command/status, BARs, PCIe capability/control/status, MSI/MSI-X capability fields, vendor-specific enhanced capability fields, AER uncorrectable/correctable error status/mask/severity, header/TLP prefix logs, ATS, and ARI capability/control. It then switches to `nbio_nbif0_pciemsix_0_usb_MSIXTDEC`, defining MSI-X vector table fields for `PCIEMSIX_VECT0` through a partial `PCIEMSIX_VECT103`: low/high message address, message data, and per-vector mask control.

Dependencies are implicit rather than expressed in this chunk. The file is intended for inclusion by AMDGPU/NBIO register access code that needs stable symbolic names for packed hardware bitfields. The masks encode PCIe ABI/hardware layout, for example MSI-X address low fields start at bit 2 with `0xFFFFFFFC`, vector control exposes `MASK_BIT`, and PCIe AER fields map named error classes to fixed bit positions.

Integration role: this header is a generated or mechanically maintained register description layer. It does not implement logic; it gives other C code the constants needed to read, write, mask, and shift NBIO/PCIe config registers for SR-IOV virtual functions and MSI-X vectors.

Risks: the repetition makes copy/paste or generator defects hard to spot, especially across `VF29`/`VF30` where many definitions are identical except the VF index. Hardware-facing masks must exactly match the ASIC register spec; a single wrong shift or mask could corrupt PCIe capability handling, interrupt routing, AER reporting, ATS/ARI behavior, or FLR/link control. The visible chunk is partial at both ends, so header guards, includes, naming conventions, and the completion of `PCIEMSIX_VECT103` cannot be verified here.

Study notes: read these macros as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers typically extract with `(value & FIELD_MASK) >> FIELD_SHIFT` and prepare writes by shifting then masking. The VF blocks mirror PCI/PCIe config-space concepts, while the later `PCIEMSIX_VECT*` block represents repeated MSI-X table entries.
