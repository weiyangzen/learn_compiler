# Chunk Research: chunk_17943a2b2870_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 14850-17768

## Scope

This chunk is a generated-style NBIF 6.3.1 register field mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,016 `#define` entries for bit positions and masks. Macro names follow the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit index, and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these macros with matching register address macros from `nbif_6_3_1_offset.h`.

## APIs And Data Defined

The first and largest part of the chunk exports MSI-X table field metadata for `PCIEMSIX_VECT54_CONTROL` and vectors `PCIEMSIX_VECT55` through `PCIEMSIX_VECT255`. For each complete vector in this chunk, the API exposes:

- `*_ADDR_LO__MSG_ADDR_LO`: low message-address bits, shifted by 2 and masked with `0xFFFFFFFC`.
- `*_ADDR_HI__MSG_ADDR_HI`: high 32 message-address bits.
- `*_MSG_DATA__MSG_DATA`: full 32-bit MSI-X message data.
- `*_CONTROL__MASK_BIT`: bit 0 mask control for the MSI-X vector entry.

After vector 255, the chunk defines several non-vector address blocks:

- `nbif_rcc_pfc_usb_RCCPFCDEC` and `nbif_rcc_pfc_pd_controller_RCCPFCDEC`: identical PFC field layouts for USB and PD-controller blocks. These cover LTR snoop and non-snoop latency value/scale/requirement fields, PME restore enable/status/sent flags, sticky restore status bits for PCIe errors, restored TLP header/prefix payload words, and auxiliary power override fields.
- `nbif_pciemsix_0_usb_MSIXPDEC`: `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`, each exposing a full 32-bit `MSIX_PENDING_BITS` field. Together these describe the pending-bit-array view for 256 MSI-X vectors.
- `nbif_rcc_shadow_reg_shadowdec`: shadow command, BAR, bridge-control, and SUC indexed-data fields: `SHADOW_COMMAND`, `SHADOW_BASE_ADDR_1`, `SHADOW_BASE_ADDR_2`, `SHADOW_IRQ_BRIDGE_CNTL`, `SUC_INDEX`, and `SUC_DATA`.
- `nbif_bif_swus_SUMDEC`: `SUM_INDEX`, `SUM_DATA`, and `SUM_INDEX_HI` fields for indexed SUM access.
- `nbif_rcc_strap_rcc_strap_internal`: `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `RCC_STRAP1_RCC_DEV0_PORT_STRAP14`, comment-only placeholders for DEV1/DEV2 port straps, and the first shift definitions for `RCC_STRAP1_RCC_BIF_STRAP0`.

The DEV0 strap macros describe hardware-configured PCIe capability and identity fields: device/subsystem/vendor IDs, ARI/ACS/AER enablement, completion-abort and error-reporting policy, max payload/link width, ECRC, extended tag and format support, generation compliance/enables through Gen5, L0s/L1 latency, LTR/MSI/power-management/OBFF capability, lane equalization presets for 16 GT/s and 32 GT/s, ACS P2P behavior, power-budget table bytes, routing and reset timing, alternate protocol data, DOE/CTO/correctable-error capabilities, and downstream bus/device/function numbering.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow only indirectly through code that includes this header and conditionally programs, reads, or decodes hardware registers.

Typical consuming flow:

1. NBIF 6.3.1 code includes `nbif_6_3_1_offset.h` for register offsets and `nbif_6_3_1_sh_mask.h` for field masks/shifts.
2. Driver code uses register helper macros or explicit mask/shift operations to assemble MMIO register values.
3. Hardware state is read, written, or decoded via the corresponding NBIF register address.

The MSI-X vector and PBA blocks would usually be consumed as indexed table-like hardware state. The PFC, shadow/SUC/SUM, and strap blocks are regular register field descriptions with no visible sequencing in this file.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. It describes mutable hardware state:

- MSI-X vector state: message address, message data, and per-vector mask bit for vectors 54-255, plus PBA pending bits for all 256 vectors.
- PFC state: latency tolerance reporting, PME restore state, restored PCIe error-status bits, captured TLP header/prefix words, and auxiliary power override state for USB and PD-controller NBIF blocks.
- Shadow/SUC/SUM state: command/BAR/bridge shadow fields and indexed access windows whose actual side effects depend on the register access path outside this chunk.
- Strap state: latched PCIe identity, feature, link, error-handling, reset, ACS, power-budget, and protocol capability configuration for RCC DEV0 plus the beginning of BIF-wide strap definitions.

Because this is compile-time macro data, local memory safety is not a concern. The practical failure mode is hardware misprogramming or decode mistakes in consumers when a mask, shift, suffix, or paired offset is wrong.

## Dependencies

- The matching address and base-index constants live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`. For this slice, that file supplies offsets such as `regPCIEMSIX_VECT255_*`, `regRCC_PFC_USB_RCC_PFC_*`, `regSHADOW_COMMAND`, `regSUM_INDEX_HI`, `regRCC_STRAP1_RCC_DEV0_PORT_STRAP*`, and `regRCC_STRAP1_RCC_BIF_STRAP0`.
- Consumers depend on AMDGPU/NBIF register access helpers that expect the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling.
- The MSI-X vector macros depend on the repeated table layout established in earlier chunks for vectors 0-54; this chunk continues that pattern through vector 255.
- The PFC USB and PD-controller blocks duplicate the same field layout under different register prefixes. Any generated-code validation should compare values across those prefixes while preserving the distinct register names.
- Similar PFC, MSI-X, shadow, SUM/SUC, and strap blocks appear in other ASIC-generation headers, but these NBIF 6.3.1 values are hardware-specific and should not be normalized against another generation without the register database.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong mask or shift can silently target the wrong hardware bit.
- Macro spelling is part of the API. Token-pasting helpers and generated register tables can break if a register or field suffix is renamed even when the numeric value is unchanged.
- Repeated MSI-X vector definitions must remain instance-aligned. Vectors 55-255 share the same four-register layout; vector 54 is only partially present in this chunk because the line range starts at its control mask.
- `ADDR_LO` masks intentionally exclude bits 0-1 via shift `0x2` and mask `0xFFFFFFFC`, while `ADDR_HI` and `MSG_DATA` are full-width fields. Consumers should not treat all vector fields as low-bit flags.
- PBA pending-bit registers are full 32-bit bitmaps. PBA register number maps to 32 MSI-X vector pending bits; using the wrong PBA index would report or clear the wrong vector group.
- Strap fields are latched hardware configuration. Treating strap macros like ordinary runtime controls may be misleading unless the consuming code knows the register is writable or shadowed for this ASIC.
- The chunk ends mid-register for `RCC_STRAP1_RCC_BIF_STRAP0`, so chunk-local completeness checks must not report missing masks as an internal inconsistency.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the heading and earlier field definitions for `PCIEMSIX_VECT54_CONTROL`; this chunk starts at only `PCIEMSIX_VECT54_CONTROL__MASK_BIT_MASK`.
- Earlier chunks define MSI-X vectors 0-54 and likely the start of the `nbif_pciemsix_0_usb_MSIXTDEC` address block. This chunk only completes the tail of that table.
- Lines after this chunk complete `RCC_STRAP1_RCC_BIF_STRAP0`, adding the remaining shift entries and all mask entries for the register, then continue into later BIF strap registers.
- The absolute MMIO offsets and base indices are not in this file; they must be resolved through `nbif_6_3_1_offset.h`.
- Comment-only placeholders for `RCC_DEV1_PORT_STRAP0` through `RCC_DEV2_PORT_STRAP14` have no field macros in this chunk. It is unresolved whether those device strap registers are intentionally empty, reserved, or defined elsewhere.
- Runtime users of these exact field macros were not identified in this chunk. The visible direct cross-reference is the generated companion offset header rather than C call sites.
