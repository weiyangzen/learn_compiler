## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

Partial generated-style AMD GPU NBIO 6.1 register bitfield header. This chunk contains only preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, includes, or executable logic visible.

Purpose: provide symbolic bit positions and masks for low-level PCIe/NBIO register access. Each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, enabling callers to pack, extract, or update hardware register fields without embedding numeric bit constants.

Important symbol groups visible:
- `BIF_CFG_DEV0_EPF0_VF15_1_*`: PCIe config-space fields for virtual function 15, including Device Capabilities/Control 2, Link Capabilities/Control/Status 2, MSI/MSI-X capabilities, vendor-specific extended capability, AER status/mask/severity, ATS, and ARI fields.
- `PCIEMSIX_VECT0` through `PCIEMSIX_VECT31`: MSI-X table entry fields for address low/high, message data, and per-vector mask bit.
- `PCIEMSIX_PBA`: MSI-X pending bit array mask.
- `PCIEP_*`, `PSWUSP0_PCIE_*`, `PCIE_LC_*`: PCIe port/link-controller controls for TX/RX behavior, link training, width/speed negotiation, equalization, ASPM/L1 substates, error injection, SR-IOV behavior, lane status, and link-management interrupts/status.
- `PCIE_*`: broader PCIe directory/control registers for NAK counters, config controls, tracking address/status, bandwidth/performance counters, RX/TX attribute overrides, SDP controls, physical-layer status, and last-TLP logging.

Dependencies/integration role: this header is intended to be consumed by AMDGPU/NBIO register-access code together with corresponding register-address headers. The visible macros define bit layout only; they depend on driver code to combine masks/shifts with MMIO/config-space read-modify-write helpers. The `L` suffix makes masks long integer constants, matching common C macro usage in kernel register headers.

Risks:
- These constants are hardware ABI: incorrect values can silently corrupt PCIe configuration, interrupt routing, link training, power management, or error handling.
- Many registers expose destructive or diagnostic controls, including link reset, error injection, masking of PCIe errors, and speed/width renegotiation fields.
- Repeated MSI-X vector macro blocks are mechanically patterned; manual edits risk off-by-one or copy/paste inconsistencies.
- The chunk starts and ends mid-file, so header guards, comments, generation metadata, and adjacent register definitions are not visible.

Study notes:
- Treat this file as generated register metadata, not policy logic.
- Read field names by hierarchy: register name before `__`, field name between `__`, suffix indicates `SHIFT` or `MASK`.
- For multi-bit fields, use both mask and shift; for single-bit fields, mask alone is often sufficient.
- Cross-reference with the matching address-definition header before using any macro, since this chunk provides field layout but not register offsets.
