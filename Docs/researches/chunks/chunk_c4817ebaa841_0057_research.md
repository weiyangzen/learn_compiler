# Chunk Research: chunk_c4817ebaa841_0057

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 135294-137728

## Scope

This chunk is a slice of the generated NBIO 7.7.0 register field shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in the requested range.

The range contains 2,141 `#define` entries: 1,068 `__SHIFT` constants and 1,073 `_MASK` constants. The dominant naming pattern is `REGISTER__FIELD__SHIFT` for the low bit position and `REGISTER__FIELD_MASK` for the field mask. These macros are the field-layout side of the NBIO/BIF register API; matching register address macros live in `nbio_7_7_0_offset.h`.

## APIs And Data Defined

The chunk exports PCIe/BIF configuration-space field metadata for two root-complex device instances:

- It starts inside `BIF_CFG_DEV1_RC1_DEVICE_CNTL2`, providing the trailing masks for ID-based ordering completion, LTR, emergency power reduction request, 10-bit tag requester enable, OBFF enable, and end-to-end TLP prefix blocking.
- It continues through the remainder of many `BIF_CFG_DEV1_RC1_*` PCIe capability blocks: Device Status 2, Link Cap/Control/Status 2, slot capability/control/status placeholders, MSI and MSI extended data fields, SSID, MSI mapping, vendor-specific enhanced capability headers and scratch registers, virtual channel capability/control/status/resource fields, device serial number, advanced error reporting, secondary PCIe enhanced capability, per-lane 8 GT/s equalization controls for lanes 0-15, ACS, data link feature, PHY 16 GT/s capability/status/parity, per-lane 16 GT/s equalization controls for lanes 0-15, and PCIe margining capability/status plus lane margining control/status for lanes 0-15.
- At line 136396 the chunk crosses an `addressBlock` marker, `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, and begins `BIF_CFG_DEV2_RC1_*`.
- The `BIF_CFG_DEV2_RC1_*` portion repeats the PCI/PCIe root port layout from the beginning of the device configuration space: vendor/device ID, command/status, class/revision, BARs, bridge bus and window registers, bridge control, power management capability, PCIe capability registers, Device/Link/Slot/Root Capabilities and Control, Device/Link/Slot version 2 registers, MSI/SSID/MSI-map/vendor-specific/VC, AER, secondary PCIe, lane equalization, ACS, DLF, 16 GT/s PHY status/parity/equalization, and margining capability/status.
- The range ends inside `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS`; it includes both shift constants and only the `MARGINING_READY_MASK`, while `MARGINING_SOFTWARE_READY_MASK` is outside the requested line range.

These definitions are a public compile-time API for AMDGPU NBIO code and any generated tables that use exact macro token names. The visible constants describe bitfields such as PCI command enables, bridge window bases/limits, interrupt pin/line values, PCIe power management state, link width/speed, AER error status/mask/severity bits, ACS controls, DLF support, 8 GT/s and 16 GT/s equalization status, and margining controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the header, grouped by register comments.

Typical consuming control flow is indirect:

1. NBIO code includes `nbio_7_7_0_offset.h` for `reg...` address constants and `nbio_7_7_0_sh_mask.h` for field shifts/masks.
2. Driver code reads or builds a register value using helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `REG_SET_FIELD`, or `REG_GET_FIELD`.
3. The helper token-pastes the register and field names to this header's `__SHIFT` and `_MASK` macros to encode or decode the field.

Within the visible repository search, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header and its matching offset header. That source uses the standard AMDGPU register helpers heavily, although the specific `BIF_CFG_DEV1_RC1_*` and `BIF_CFG_DEV2_RC1_*` macros in this chunk were not directly referenced by name in the limited search for this report.

## State And Data Effects

The chunk itself has no mutable state and performs no memory or MMIO access. Its constants describe hardware state that can be read or written elsewhere:

- PCI bridge configuration state: command/status bits, memory and I/O aperture base/limit fields, subordinate bus numbers, bridge control, IRQ line/pin, and ROM/BAR fields.
- PCIe link and device state: completion timeout, relaxed ordering, no-snoop, max payload/read request, link speed/width, slot/root status, link equalization, 16 GT/s status, and crosslink/DRS presence fields.
- Interrupt and identification state: MSI message control/address/data fields, subsystem IDs, serial number dwords, and MSI mapping capability bits.
- Reliability/isolation state: AER uncorrectable/correctable status, masks, severity controls, root error command/status/source ID, TLP prefix logs, ACS capability/control bits, DLF capability/status, and parity mismatch status.
- Per-lane tuning and diagnostics: 8 GT/s equalization presets/hints, 16 GT/s DSP/USP transmit presets, and lane margining control/status payload fields.

If these constants are wrong, the local header does not fail at runtime by itself; the failure appears in consumers as incorrect hardware programming or incorrect decoding of hardware-reported state.

## Dependencies

- Matching register addresses are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. Examples in the requested range correspond to `regBIF_CFG_DEV1_RC1_DEVICE_CNTL2`, `regBIF_CFG_DEV1_RC1_LINK_STATUS2`, `regBIF_CFG_DEV1_RC1_PCIE_UNCORR_ERR_STATUS`, `regBIF_CFG_DEV1_RC1_PCIE_ACS_CNTL`, `regBIF_CFG_DEV1_RC1_MARGINING_PORT_STATUS`, and their `DEV2_RC1` counterparts.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes both `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
- Common AMDGPU register helpers are required to make practical use of these masks and shifts. Their token-pasting behavior depends on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- The constants are ASIC-specific generated contract data. Similar `BIF_CFG_DEV*_RC1_*` layouts also appear in other NBIO generations, but values and offsets must not be assumed interchangeable.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently set, clear, or preserve the wrong PCIe configuration bit.
- Macro names are API surface. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Repeated instance blocks must remain aligned. `DEV1_RC1` and `DEV2_RC1` use highly parallel layouts; lane-indexed groups for lanes 0-15 also rely on consistent suffixes and field names.
- Some registers are represented as reserved full-width fields. Consumers should not infer semantic safety from a `RESERVED_MASK`; reserved fields often require hardware-specific preserve/write behavior.
- AER and ACS fields are security and reliability sensitive. Wrong masks can affect PCIe error reporting, isolation, peer-to-peer forwarding, or translated request behavior.
- The chunk starts and ends mid-register-group, so local completeness checks that expect paired shift/mask definitions must account for adjacent chunks.
- Manual edits to this generated-style header risk divergence from the hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines 135275-135293 before this chunk contain the `BIF_CFG_DEV1_RC1_DEVICE_CNTL2` heading, all shift constants, and the first masks through `IDO_REQUEST_ENABLE_MASK`. This chunk starts with the remaining masks for that same register.
- Lines after 137728 complete `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS` with `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS__MARGINING_SOFTWARE_READY_MASK`, then continue into `BIF_CFG_DEV2_RC1_LANE_0_MARGINING_LANE_CNTL` and subsequent lane margining blocks.
- Earlier chunks contain the start of the `BIF_CFG_DEV1_RC1_*` device configuration-space layout, including Device Capabilities 2 immediately before `DEVICE_CNTL2`.
- Later chunks contain the rest of `DEV2_RC1` margining lane control/status groups and any subsequent NBIO register field groups plus the file closing guard.
- Absolute register addresses, base indices, default values, and programming call sites are outside this chunk.
