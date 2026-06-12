# Chunk Research: chunk_d6b2752a4d05_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 36725-39169

## Scope

This chunk is a generated AMD NBIO 7.2.0 register bitfield-mask header slice. It contains C preprocessor constants only: no functions, structs, enums, include directives, include guards, or executable statements are visible in the requested range.

The visible API is a set of `#define` constants following the AMD register-header naming convention:

- `REGISTER__FIELD__SHIFT` gives the field's low bit position.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask for that field.

Consumers combine these field constants with matching register-address constants from `nbio_7_2_0_offset.h` and common AMDGPU helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`. This chunk describes fields only; it does not define register offsets, base indices, reset values, access width, or read/write policy.

The requested range starts in the middle of `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` and ends in the middle of `BIF_CFG_DEV2_RC0_DEVICE_CAP`.

## APIs And Data Defined

### DEV0 RC0 PCIe Extended Capabilities

The first part continues Root Complex 0 device 0 (`BIF_CFG_DEV0_RC0_*`) PCIe extended capability field maps:

- Tail of 8.0 GT/s lane equalization controls for lane 5, then complete lane 6 through lane 15 blocks. Each lane exposes downstream TX preset, downstream RX preset hint, upstream TX preset, and upstream RX preset hint fields with the repeated mask layout `0x000f`, `0x0070`, `0x0f00`, and `0x7000`.
- ACS enhanced capability list fields: capability ID, capability version, and next pointer.
- ACS capability and control fields: source validation, translation blocking, P2P request redirect, P2P completion redirect, upstream forwarding, P2P egress control, direct translated P2P, and egress control vector size.
- Data Link Feature enhanced capability list fields and local/remote DLF support fields, including DLF exchange enable and remote support valid bits.
- 16.0 GT/s PHY enhanced capability list fields, reserved link capability/control dwords, link status bits for equalization completion and phase success, and link equalization request.
- 16.0 GT/s local, RTM1, and RTM2 parity mismatch status bitmaps.
- Per-lane 16.0 GT/s equalization controls for lanes 0-15, with downstream and upstream port transmitter preset fields.
- PCIe margining enhanced capability list, margining port capability/status, and per-lane margining control/status for lanes 0-15. The lane control fields cover receive number, margin type, usage model, margin payload, and go bit; status fields expose software-ready, margin status, received number, and margin payload.

### DEV1 RC0 Configuration And PCIe Capabilities

The chunk then starts address block `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` and defines Root Complex 0 device 1 (`BIF_CFG_DEV1_RC0_*`) PCI/PCIe configuration-space fields.

The base PCI bridge/header area includes:

- Vendor/device IDs, command bits, and status bits.
- Revision ID, programming interface, subclass, base class, cache line, latency, header type, and BIST fields.
- BAR 1 and BAR 2 full-width base-address fields.
- Primary/secondary/subordinate bus numbers, secondary latency timer, I/O base/limit, secondary status, memory base/limit, prefetchable memory base/limit, prefetchable upper base/limit, high I/O base/limit, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.

The power-management and PCIe capability area includes:

- PM capability list, PM capability, and PM status/control fields for power state, no-soft-reset, PME enable/status, data select/scale, B2/B3 support, bus power enable, and PMI data.
- PCIe capability list and PCIe capability header fields: capability version, device type, slot implemented, and interrupt message number.
- Device capability/control/status fields covering max payload, phantom functions, extended tags, L0s/L1 acceptable latency, role-based error reporting, FLR, error-report enables, relaxed ordering, max payload size, extended tag enable, no-snoop, max read request size, bridge retry, transaction pending, and emergency power reduction detected.
- Link capability/control/status fields covering supported speed and width, ASPM, L0s/L1 exit latency, clock power management, surprise down error, data link active reporting, link bandwidth notification, ASPM optionality, target link speed, retrain/disable/common clock/extended sync controls, hardware autonomous width disable, link bandwidth interrupt enables, link status speed/width/training/slot-clock/data-link-active/bandwidth status, and related reserved fields.
- Slot, root, device capability 2, device control 2, device status 2, link capability 2, link control 2, link status 2, and second-generation slot fields. These fields map PCIe features such as completion timeout, ARI, atomic operations, IDO, LTR, TPH, ten-bit tags, OBFF, end-to-end TLP prefix, emergency power reduction, FRS, supported speed vector, crosslink, DRS, 8 GT/s equalization status, selectable de-emphasis, TX margin, compliance controls, and link equalization phase status.

The interrupt and extended capability area includes:

- MSI capability list, MSI message control, message address/data fields, and extended message data fields for 32-bit and 64-bit forms.
- SSID and MSI map capability fields.
- PCIe vendor-specific enhanced capability list/header and two vendor-specific dwords.
- Virtual Channel enhanced capability and VC0/VC1 resource capability/control/status fields.
- Device serial number enhanced capability and two serial-number dwords.
- Advanced Error Reporting enhanced capability fields: uncorrectable error status, mask, and severity; correctable error status and mask; AER capability/control; four TLP header log dwords; root error command/status/source ID; and four TLP prefix log dwords.
- Secondary PCIe enhanced capability fields, link control 3, lane error status, 8.0 GT/s per-lane equalization controls for lanes 0-15, ACS capability/control, DLF capability/status, 16.0 GT/s PHY fields, 16.0 GT/s per-lane equalization fields, margining capability/status, and per-lane margining control/status for lanes 0-15.

### DEV2 RC0 Configuration Start

The final section starts address block `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` and defines the beginning of Root Complex 0 device 2 (`BIF_CFG_DEV2_RC0_*`) PCI/PCIe configuration-space fields:

- Vendor/device IDs, command bits, status bits, revision/class fields, cache line, latency, header type, and BIST.
- BAR 1 and BAR 2 base-address fields.
- Bus numbering/secondary latency, I/O base/limit, secondary status, memory and prefetchable memory windows, prefetchable upper base/limit, high I/O base/limit, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- PM capability list, PM capability, and PM status/control fields.
- PCIe capability list and PCIe capability header fields.
- Start of `BIF_CFG_DEV2_RC0_DEVICE_CAP`, defining only the shift constants for max payload support, phantom function, extended tag, and L0s acceptable latency within this chunk.

## Control Flow

There is no executable control flow in this range. The chunk is declarative compile-time metadata used to encode and decode hardware register values.

The implicit consuming flow is:

1. An AMDGPU NBIO 7.2 implementation includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field positions and masks.
2. Runtime code reads or prepares a register value using the matching address macro.
3. Helper macros such as `REG_GET_FIELD` or `REG_SET_FIELD`, or direct mask/shift operations, use the constants from this header to isolate or set individual fields.
4. The resulting value is consumed by AMDGPU MMIO/config-space paths outside this header.

Programming order, synchronization, locking, error handling, and hardware access methods are not present in this chunk.

## State And Data Effects

This header has no mutable software state and performs no reads or writes. Its constants describe hardware state and control fields that other code may access.

Important hardware state classes represented here include:

- PCIe equalization and margining state for 8.0 GT/s and 16.0 GT/s lanes.
- ACS routing/isolation capability and control state.
- Data Link Feature exchange/support state.
- Link capability, control, and status state, including retraining, target speed, negotiated speed/width, bandwidth notifications, DRS, and equalization phase status.
- PCI bridge window/resource fields for I/O, memory, prefetchable memory, ROM, and BARs.
- Power-management and PME state.
- MSI message routing fields.
- Virtual Channel resource mappings and arbitration controls.
- Advanced Error Reporting status, masks, severities, logs, root error command/status, and source IDs.

The central invariant is bit-exactness. These macros are source-level hardware contracts; a wrong shift, mask, or register prefix would still compile but could cause consumers to read or program the wrong PCIe/NBIO bit.

## Dependencies

- Matching register-address macros are outside this chunk, normally in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- Runtime users are outside this header. In this repository, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both the NBIO 7.2 offset header and this shift/mask header.
- The constants depend on AMDGPU register helper conventions. Names are part of the API because helpers derive `__SHIFT` and `_MASK` token names from register and field identifiers.
- PCIe semantic dependencies are implicit: many fields mirror PCI Express concepts such as bridge configuration space, PM capability, MSI, AER, ACS, VC, DLF, link equalization, 16 GT/s PHY status, and margining.
- Repeated lane families depend on stable lane numbering from 0 through 15. The same bit layout is repeated across equalization, 16 GT/s presets, and margining lane control/status definitions.
- Repeated DEV0/DEV1/DEV2 RC0 naming depends on matching address-block offsets elsewhere. This file only defines field layout for those symbolic register names.

## Risks And Invariants

- This appears to be generated hardware-contract data. Manual edits risk divergence from the authoritative register database and from the matching offset/default headers.
- The chunk boundaries split two register definitions: the beginning omits the comment and earlier context for `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`, while the end includes only the first four shift constants of `BIF_CFG_DEV2_RC0_DEVICE_CAP`.
- The DEV1 and DEV2 RC0 blocks are large repeated PCI bridge/PCIe capability maps. Copy/paste or generation errors can be hard to notice because many fields have identical bit positions across devices.
- Per-lane definitions are high-risk for off-by-one errors. The lane number embedded in the register name must remain aligned with its neighboring lane blocks and with the address offsets in the matching offset header.
- AER fields are high-risk: incorrect masks can hide or misclassify correctable, nonfatal, or fatal PCIe errors and can corrupt root error source reporting.
- Link control, link status, equalization, 16 GT/s preset, and margining fields are high-risk because consumers may affect link training, retraining, diagnostics, or reported link health.
- PCI bridge window, BAR, and ROM fields use full-width or large masks. Consumers must preserve unrelated bits correctly when performing read/modify/write updates.
- Field names that themselves contain `MASK` produce generated names such as `*_MASK__SHIFT` and `*_MASK_MASK` in AER sections. These are intentional and should not be treated as duplicated suffix mistakes.
- Reserved or all-ones masks, such as DEV0 16 GT/s link capability/control reserved dwords, should be handled cautiously by runtime code even though this header only exposes bit positions and masks.

## Unresolved Cross-Chunk References

- Lines before 36725 contain the `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` heading and earlier context for the DEV0 RC0 lane equalization family. This chunk starts at lane 5 field definitions without the register comment.
- The DEV0 RC0 base PCI/PCIe capability and AER sections began before this range. This chunk only covers the later extended capability tail for DEV0 RC0.
- DEV1 RC0 starts in this chunk at line 37297 and is largely complete for the PCI/PCIe capability families visible here, but any prior DEV1 context in offset/default headers is outside this chunk.
- DEV2 RC0 starts in this chunk at line 38911 but continues past the requested end. Lines after 39169 complete `BIF_CFG_DEV2_RC0_DEVICE_CAP`, then define `BIF_CFG_DEV2_RC0_DEVICE_CNTL`, `DEVICE_STATUS`, link capability/control/status, and further PCIe extended capabilities.
- Absolute register addresses, base indices, reset values, access permissions, and hardware programming sequences cannot be determined from this chunk alone.
