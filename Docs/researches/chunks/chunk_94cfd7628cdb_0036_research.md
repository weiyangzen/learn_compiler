# Chunk Research: chunk_94cfd7628cdb_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 86287-88769

## Scope

This chunk is a generated-style NBIO 2.3 register bitfield header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The exported macro convention is the standard AMD register-header contract: `REGISTER__FIELD__SHIFT` gives the field's low bit position and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these with matching register address macros from `nbio_2_3_offset.h` and common register access helpers.

The range starts in the tail of the VF27 RCC virtual-function block, covers complete VF28 and VF29 register-field blocks, most of VF30, and then enters the `PSWUSCFG0_1` PCIe config-space block. It ends partway through `PSWUSCFG0_1_PCIE_ESM_CAP_5`.

## APIs And Data Defined

The chunk defines compile-time field metadata for several register families:

- Tail of `RCC_DEV0_EPF0_VF27`: `RCC_CONFIG_RESERVED` mask completion and `RCC_IOV_FUNC_IDENTIFIER` fields for function identifier and IOV enable.
- `BIF_BX_DEV0_EPF0_VF27` BIF PF/VF decoder fields: BME status, atomic error logging and clear bits, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP0-CP9 and SDMA0-SDMA1, transaction-pending flags, GFX address LUT bypass, VM/HV mailbox buffers/control/interrupts, and compact VMHV mailbox signaling fields.
- `RCC_DEV0_EPF0_VF27` MSI-X table fields: four GFX MSI-X vectors with address low/high, message data, per-vector mask bit, and PBA data.
- Repeated VF28, VF29, and VF30 blocks with the same visible structure: system PF/VF MM index/data registers, RCC error/doorbell/memsize/reserved/IOV fields, BIF BME/atomic/doorbell/HDP/mailbox fields, and four-vector GFX MSI-X metadata.
- `PSWUSCFG0_1` PCIe config-space fields: vendor/device identifiers, command/status, revision/class/header/BIST, bridge bus and base/limit windows, interrupt/bridge controls, capability-list headers, power-management fields, PCIe capability/device/link control and status fields, MSI/SSID/MSI-map fields, vendor-specific and VC enhanced capability fields, device serial number, AER status/mask/severity/capability/header/TLP prefix logging, secondary PCIe link-control and per-lane equalization fields, ACS, multicast, LTR, ARI, L1 PM substate, and ESM capability/header/status/control fields.
- PCIe ESM capability bitmaps: `PSWUSCFG0_1_PCIE_ESM_CAP_1` through the visible part of `CAP_5`, mapping per-speed or per-profile bits named `ESM_5P0G` through `ESM_21P7G` in this chunk.

Many register families are repeated by virtual-function number and vector/lane/capability index. That repetition is part of the public macro API because token-pasting field helpers and generated register tables depend on exact spelling and suffixes.

## Control Flow

There is no runtime control flow in this header chunk. The constants indirectly participate in driver control flow when C code selects a register, builds a value with a mask/shift pair, writes it through MMIO/config accessors, or reads hardware state and decodes fields.

Typical consuming flow:

1. NBIO 2.3 code includes `nbio_2_3_offset.h` for register addresses and `nbio_2_3_sh_mask.h` for field layouts.
2. Driver code uses `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions against these macros.
3. The resulting values configure SR-IOV VF behavior, doorbell aperture routing, HDP flush handshakes, mailbox signaling, MSI/MSI-X delivery, PCIe bridge/capability state, AER reporting, link control/status, and power-management capabilities.

The visible macros do not enforce sequencing. Sequencing requirements, such as polling HDP flush done after setting flush request, acknowledging mailbox valid bits, clearing sticky error logs, or programming MSI-X address/data before unmasking a vector, live in consuming code and hardware documentation outside this chunk.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware-visible state:

- SR-IOV virtual-function configuration state for VF27-VF30, including function identity, IOV enablement, per-VF memory size/reserved configuration, BME status, unsupported atomic request logging, and BIF transaction-pending flags.
- Doorbell and address-routing state through per-VF doorbell aperture enable/base/mode/size fields and GFX address LUT bypass bits.
- Cache/coherency handshake state through HDP register/memory coherency flush controls and GPU HDP flush request/done fields for command processor and SDMA clients.
- VM/HV communication state through mailbox transmit/receive data buffers, valid/ack handshake bits, and interrupt enables.
- Interrupt delivery state through MSI-X vector address/data/mask fields and PBA bits in each visible VF block, plus MSI capability fields in the `PSWUSCFG0_1` PCIe config-space region.
- PCIe configuration and capability state for command/status, link/device controls, AER, VC, ACS, multicast, LTR, ARI, L1 PM substates, and ESM capability bitmaps.

Because this is macro data, local memory-safety risk is not present in the file itself. The practical risk is hardware misprogramming if a shift, mask, or macro name is wrong or if a consumer applies a field macro to the wrong VF instance or register address.

## Dependencies

- Direct includes of `nbio/nbio_2_3_sh_mask.h` in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- The matching address and base-index constants are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. This chunk supplies only field shifts and masks, not absolute addresses.
- Register operations depend on AMDGPU helper conventions that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- PCIe field semantics depend on the PCI/PCIe config-space layout and AMD NBIO-specific generated register database. The `PSWUSCFG0_1` block includes standard-looking PCIe capability fields but should still be treated as ASIC-specific generated data.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit mask or shift error can silently program a neighboring hardware field, clear the wrong sticky status bit, or decode link/error/capability state incorrectly.
- Macro spelling is an API. Renaming or reformatting register/field tokens can break token-pasting consumers even when the numeric value is unchanged.
- VF blocks must remain aligned by instance. VF28, VF29, and VF30 have nearly identical layouts; copy/paste or generation drift can compile successfully while targeting the wrong virtual function.
- Handshake fields are easy to misuse in consumers. Mailbox valid/ack, HDP flush request/done, BME-low clear, and atomic error clear bits describe stateful protocols even though this chunk only exposes bit positions.
- Full-width masks such as data buffers, message data, reserved config words, and address high/low payloads are legitimate fields. Consumers should not assume every mask is a small control bit.
- Some visible registers contain reserved or capability-list metadata. Preserving reserved bits and respecting read-only/write-one-to-clear semantics must be handled by callers.
- The chunk starts and ends mid-register-family, so local completeness checks must account for definitions immediately outside this line range.

## Unresolved Cross-Chunk References

- Lines before 86287 contain the beginning of the VF27 RCC PF/VF block, including the heading and shift definition for `RCC_DEV0_EPF0_VF27_RCC_CONFIG_RESERVED`; this chunk starts at its remaining mask entry.
- Lines after 88769 complete `PSWUSCFG0_1_PCIE_ESM_CAP_5`, then continue with later ESM capability registers such as `PSWUSCFG0_1_PCIE_ESM_CAP_6` and beyond.
- The full header's include guard, earlier NBIO register families, later register families, and final `#endif` are outside this chunk.
- Absolute MMIO/config addresses, base-index values, and `cfg...` aliases are in `nbio_2_3_offset.h`, not in this chunk.
- Runtime uses of these exact VF and `PSWUSCFG0_1` fields are not visible in this header slice. The include search identifies likely consumers, but the operational policy for SR-IOV VF setup, MSI-X programming, PCIe link handling, AER handling, and ESM interpretation is implemented outside this chunk.
