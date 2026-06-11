## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.11.0. It exposes `#define` constants for register field shifts and masks, mostly PCIe/NBIO configuration, endpoint/downstream RCC port decode blocks, strap fields, and BIF reset/interrupt/D-state controls. It contains no functions or executable logic; integration is via C preprocessor symbols consumed by AMD DRM driver code when composing, extracting, or testing MMIO/config-space register values.

Important symbol groups visible here:

- `BIF_CFG_DEV2_EPF6_0_*`: PCIe capability/configuration fields for device 2 endpoint function 6. Covers link capability/control/status, device capability/control/status, MSI/MSI-X, SATA capability/IDP, vendor-specific extended capability, AER status/mask/severity, BAR capability/control, power budgeting, DPA, ACS, PASID, ARI, and RTR data.
- `RCC_EP_DEV{0,1,2}*`: endpoint-side PCIe private controls. Includes scratch registers, error reporting toggles, interrupt enable/status, hidden config decode enables for Gen2-Gen5, LTR transmit controls, DPA capability/control/substate power allocation, PME timer, requester ID, TX/RX behavior overrides, TPH disable bits, PASID-related ignore behavior, and completion timeout suppression.
- `RCC_DWN_DEV{0,1,2}*`: downstream-side PCIe private controls. Includes write locks, UR reporting disable, extended tag override, FLR extend mode, immediate PMI disable, AER completion-timeout read-ordering control, and hidden config decode enables.
- `RCC_DWNP_DEV{0,1,2}*`: downstream port controls for error handling, RX ignore behavior, link-control notification disable bits, and LTR message capture.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0` and `RCC_DEV0_EPF5_STRAP4`: strap-derived device/function capability fields such as device ID, revision IDs, function enable, D1/D2 support, atomic support, FLR enable, PME support, interrupt pin, and AUX power support.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`: BIF reset controls for endpoint/downstream config/private reset domains, sticky reset domains, core reset, SDP port resets, driver reset modes, link reset timing, auto-clear behavior, and reset transition-idle status.
- `DEV*_PF*_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, `BIF_PF_FLR_INTR_*`: per-device/per-function FLR reset enable, sticky, grace timeout, dummy response, status, mask, and trigger fields.
- `BIF_*DSTATE*`, `DEV*_PF*_D3HOTD0_RST_CTRL`, `BIF_POWER_INTR_*`: D-state, D3hot-to-D0, PME turnoff, and power-state interrupt status/mask/value fields.

Dependencies are implicit: consumers need corresponding register address definitions from adjacent AMD ASIC register headers, plus AMDGPU register access helpers that use these `_SHIFT` and `_MASK` constants. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the low bit position, while `REGISTER__FIELD_MASK` gives the already-positioned mask.

Integration role is hardware ABI-facing. These constants are part of the driver’s contract with the NBIO register layout for this ASIC generation. Correctness depends on exact bit positions matching silicon documentation or generated register databases.

Risks:

- The chunk starts mid-token (`MASK 0x00400000L`) and ends mid-define, so this view is incomplete and cannot validate file guards, includes, address constants, or full register coverage.
- Many fields are duplicated across devices/functions with subtle naming differences; copy/paste or generator errors would compile but affect wrong hardware bits.
- Masks use `L` suffix and 32-bit-looking values; consumers should use suitably unsigned register types to avoid signedness surprises around high-bit masks such as `0x80000000L`.
- Reserved fields are exposed as masks in some places; writing reserved bits can be hardware-sensitive unless the consuming code preserves read-modify-write semantics.

Study notes: read these symbols as a map of PCIe/NBIO behavior rather than normal application code. The most important patterns are capability/control/status triplets, interrupt status/mask pairs, and repeated per-device/per-function reset/D-state fields. When tracing driver behavior, search for a register base name, not just a field name, because the same fields recur across `DEV0`, `DEV1`, `DEV2`, endpoint, downstream, and downstream-port variants.
