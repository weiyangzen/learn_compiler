# Chunk Research: chunk_821369ec6230_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 17225-19650

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It is data-only C preprocessor content: there are no structs, functions, enums, inline helpers, storage definitions, or executable statements.

The range begins in the middle of the `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT` group, continues through the tail of BIFPLR0 20GT lane equalization fields, covers all BIFPLR0 25GT lane equalization groups for lanes 0-15, and then enters `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. Most of the chunk defines `BIFPLR1_*` PCI/PCIe configuration-space field shifts and masks, including conventional PCI header fields, bridge window controls, PCI PM/MSI/SSID capabilities, PCIe base/device/link/slot/root capabilities, advanced error reporting, secondary PCIe features, access control services, multicast, L1 PM substate, DPC, root-port PIO logging, ESM supported-rate capability maps, data-link feature capability, 16GT PHY/equalization fields, lane margining fields, and the start of CCIX capability fields.

The chunk ends at `BIFPLR1_PCIE_CCIX_HEADER_1__CCIX_CAP_REV__SHIFT`, so the rest of `BIFPLR1_PCIE_CCIX_HEADER_1` and later CCIX definitions are outside this range.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The range contains 2,171 `#define` lines: 1,086 visible `__SHIFT` constants and 1,123 visible `_MASK` constants. The mismatch is caused by the requested boundaries starting and ending mid-register group, plus a few groups with only one side visible in this chunk.
- Shift constants specify field bit positions, for example BIFPLR1 command bits at shifts 0-10, PCIe capability-list fields at shifts 0, 16, and 20, and lane-margining payload fields at shift 8.
- Mask constants specify the corresponding bit windows, generally with `L` suffixes such as `0x00000001L`, `0x0000FFFFL`, or `0xFFF00000L`.
- BIFPLR0 lane equalization definitions at the start expose downstream/upstream transmitter preset nibbles for 20GT lanes 13-15 and 25GT lanes 0-15. These consistently use DSP shift 0/mask `0x0F` and USP shift 4/mask `0xF0`.
- BIFPLR1 conventional PCI/bridge definitions include vendor/device IDs, command/status bits, revision/class fields, header/BIST, bus numbers, I/O and memory base/limit windows, prefetchable windows, ROM base, interrupt line/pin, bridge controls, and extension controls.
- BIFPLR1 capability definitions cover vendor capability, adapter ID, power-management capability/status/control, PCIe capability structures, MSI message control/address/data, subsystem ID, MSI map, vendor-specific enhanced capability, virtual channel resources, device serial number, AER, ACS, multicast, L1 PM substate, DPC, data-link feature, 16GT PHY, lane equalization, lane margining, and the beginning of CCIX.
- The ESM capability maps are broad bitmaps of supported explicit speed mode rates. `BIFPLR1_PCIE_ESM_CAP_1` maps 8.0G-10.9G, `CAP_2` maps 11.0G-13.9G, `CAP_3` maps 14.0G-15.9G, `CAP_4` maps 16.0G-18.9G, `CAP_5` maps 19.0G-21.9G, `CAP_6` maps 22.0G-24.9G, and `CAP_7` maps 25.0G-28.0G.
- Repeated lane groups are intentionally regular: PCIe lane equalization for lanes 0-15 uses downstream/upstream port transmit preset and preset-hint fields, 16GT equalization uses DSP/USP transmit preset nibbles, and margining lane control/status uses receiver number, margin type, usage model, and payload fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register-access code and macro helpers elsewhere.

The typical consuming flow is:

1. A C source includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field placement.
2. Code reads a register through SOC15/NBIO helpers or PCIe-port helpers.
3. Field helper macros such as `REG_SET_FIELD` or direct mask/shift expressions use these definitions to isolate or update bitfields.
4. The modified value is written back to the same hardware register, or decoded fields are used to decide feature availability, error state, link state, power-management state, or lane-training state.

No in-tree C reference to these specific `BIFPLR1_*` symbols was visible in the checked AMD driver paths, but `amdgpu/nbio_v7_2.c` includes this header for the NBIO 7.2 implementation and uses the same shift/mask convention for related NBIO fields. These definitions therefore remain part of the generated ABI-like macro surface for token-pasting, debug, and out-of-tree consumers even when not directly referenced by current source text.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to interpret and modify hardware state in NBIO PCIe configuration and capability registers.
- State affected by consumers can include PCI command/status enables, bridge aperture programming, interrupt routing, MSI setup, PCIe device/link/slot/root controls, AER status/masks/severity, root-port PIO error reporting, DPC control/status, L1 PM substate controls, ACS/multicast policy, lane equalization presets, lane margining commands/status, explicit-speed-mode capability reporting, and CCIX capability discovery.
- Mask/shift pairs must agree exactly. For example, a field shifted to bit 20 must pair with a mask covering the same field width at bits 20 and above; otherwise read-modify-write helpers can corrupt adjacent hardware bits.
- Repeated lane fields encode per-lane hardware state. A copy/paste or generation error in a lane number would compile but would make symbolic diagnostics or token-pasted access target the wrong lane field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header and the matching offset header for the NBIO 7.2 implementation.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies register offsets; this chunk supplies only field shifts and masks.
- Register access depends on AMDGPU helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, and `REG_SET_FIELD`.
- NBIO dispatch comes through `nbio_v7_2_funcs`, selected from discovery and platform code for matching NBIO IP versions.
- Display resource files for DCN 3.0.1 and DCN 3.1 include the NBIO 7.2 offset header; field-level use of this exact BIFPLR1 slice was not visible in the checked display paths.
- Neighbor generated NBIO headers, especially `nbio_7_4_sh_mask.h`, contain closely related PCIe/ESM capability shapes. They can help compare generated patterns but are separate ASIC contracts.

## Risks And Invariants

- This file is generated hardware contract data. Manual edits to a mask, shift, field name, lane number, or register prefix can silently change hardware programming or break token-pasting consumers.
- The chunk starts mid-group: the `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT` comment and some shift definitions are outside the requested range, so local pair-count checks must not treat the partial group as a source defect.
- The chunk ends mid-group at `BIFPLR1_PCIE_CCIX_HEADER_1`; the remaining shifts and masks are in the next chunk, so this requested range is not complete enough for standalone validation of that register.
- Several fields are multi-bit windows rather than single bits, including bus numbers, aperture base/limit values, payloads, ESM timing values, and capability-list pointers. Consumers must not treat every mask as boolean.
- PCIe status and AER fields often have write-one-to-clear or hardware-updated semantics in actual registers. Using these masks in generic write paths without preserving hardware semantics can clear latched errors or acknowledge events unintentionally.
- Lane equalization, ESM, 16GT, 20GT, 25GT, and margining definitions are tightly tied to PCIe/CCIX link-training behavior. Wrong presets, payloads, or status decoding can destabilize link training or produce misleading diagnostics.
- Prefixes matter. Similar field names exist under BIFPLR0, BIFPLR1, and later BIFPLR instances in the same large header; copying a mask from another prefix can compile while addressing a different port or function.

## Unresolved Cross-Chunk References

- Lines before 17225 contain the beginning of the BIFPLR0 20GT lane equalization set, including earlier lanes and the start of lane 13's group.
- Lines after 19650 contain the rest of `BIFPLR1_PCIE_CCIX_HEADER_1`, `BIFPLR1_PCIE_CCIX_HEADER_2`, CCIX capability/control/status fields, and later BIFPLR1 groups.
- Absolute register addresses and address blocks require the matching `nbio_7_2_0_offset.h`; this chunk alone only gives bitfield layout.
- Default/reset values require `nbio_7_2_0_default.h` or another generated source if present; they are not encoded in this shift/mask range.
- Actual hardware side effects require consumer paths in NBIO, PCIe, firmware, and platform initialization code. This chunk does not reveal which of these BIFPLR1 fields are programmed on each ASIC revision.
