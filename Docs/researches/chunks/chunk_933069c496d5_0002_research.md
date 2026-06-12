# Chunk Research: chunk_933069c496d5_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 2424-4878

## Scope

This chunk is generated AMDGPU NBIO 7.7.0 register offset data. It contains only preprocessor constants: no functions, structs, runtime branches, or executable state transitions. The public surface is a set of `#define` macro names that map PCIe/NBIO register identifiers to numeric offsets, plus paired `_BASE_IDX` selectors for many `reg*` MMIO-register macros.

The slice contains 2,383 macro definitions: 912 `cfg*` PCI configuration-space style offsets, 1,471 `reg*` register-offset entries, and 735 `_BASE_IDX` companion macros. It starts inside the prior `cfgBIFPLR2` block and ends inside the `regBIF_CFG_DEV2_RC0` block, so both boundaries depend on adjacent chunks for complete per-block context.

## APIs and Macro Families

- Lines 2424-2513 finish the visible tail of `cfgBIFPLR2`, covering lane 6-15 16GT equalization controls, PCIe margining controls/status for lanes 0-15, CCIX capability/control/status registers, 20GT/25GT ESM lane equalization controls, CCIX transport controls, and 32GT link capability/control/status offsets.
- Lines 2516-2793 define complete `nbio_pcie0_bifplr3_cfgdecp` constants with base address `0x0`, exposed as `cfgBIFPLR3_*`. This mirrors a PCI/PCIe configuration capability layout: vendor/device IDs, command/status, bridge windows, MSI, SSID/MSI map, vendor-specific capability, virtual channels, AER, secondary PCIe, lane equalization, lane margining, CCIX, and 32GT link registers.
- Lines 2794-3071 define complete `nbio_pcie0_bifplr4_cfgdecp` constants as `cfgBIFPLR4_*`, same shape and offsets as `BIFPLR3`.
- Lines 3072-3349 define complete `nbio_pcie1_bifplr5_cfgdecp` constants as `cfgBIFPLR5_*`, again same PCIe capability map.
- Lines 3350-3363 define `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` PF indirect MMIO index/data macros: `regBIF_BX_PF0_MM_INDEX`, `MM_DATA`, `RSMU_INDEX`, and `RSMU_DATA`, each with `_BASE_IDX 5`.
- Lines 3364-3461 define `nbio_nbif0_bif_bx_SYSDEC:1` system/PCIE indirect and scratch/CAM registers under `regBIF_BX0_*`, all using base index 5.
- Lines 3462-3549 define `nbio_nbif0_rcc_strap_BIFDEC1` strap registers under `regRCC_STRAP0_*`, including RCC/BIF straps, firmware-loaded flags, interrupt pin/line, device ID straps, subsystem IDs, and EP function strap registers.
- Lines 3550-3981 define RCC endpoint/downstream/device blocks under `regRCC_EP_DEV0_0_*`, `regRCC_DWN_DEV0_0_*`, `regRCC_DWNP_DEV0_0_*`, and `regRCC_DEV0_*`. These include PCIe scratch, reset/error controls, link/PM/LTR controls, interrupt/error status and masks, MSI-X tables/PBA offsets, and miscellaneous arbitration/doorbell or function identity registers.
- Lines 3982-4021 define `nbio_nbif0_gdc_GDCDEC` registers under `regGDC0_*`, with base address `0x1400000` and base index 5, covering NGDC SDP port control, doorbell-range and doorbell-request/ack state, multi-client isolation, ACK IDs, and program-stream control.
- Lines 4022-4395 define complete `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` register aliases under `regBIF_CFG_DEV0_RC0_*`, base address `0x10100000`, base index 5.
- Lines 4396-4769 define complete `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` register aliases under `regBIF_CFG_DEV1_RC0_*`, base address `0x10101000`, base index 5.
- Lines 4770-4878 start `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` aliases under `regBIF_CFG_DEV2_RC0_*`, base address `0x10102000`, base index 5. This chunk reaches only through `regBIF_CFG_DEV2_RC0_SLOT_STATUS2`; the rest of the block is in a later chunk.

## Control Flow

There is no runtime control flow in this chunk. Compilation behavior is simple textual substitution:

- `cfg*` constants represent byte offsets in PCI configuration capability blocks.
- `reg*` constants represent register offsets used by AMDGPU register access helpers.
- `_BASE_IDX` constants select the register aperture/base table index used by generated AMDGPU access macros.

Any actual read/write ordering, polling, masking, reset sequencing, or PCIe capability traversal lives in C users of these macros and in companion mask/header files, not in this offset-only chunk.

## State Model

The state represented here is hardware state, not C object state. Macro names identify externally visible hardware registers for:

- PCI/PCIe bridge configuration and capability state: vendor/device IDs, command/status, BAR/window registers, MSI, link/root/slot controls, AER logs, secondary PCIe capability, equalization, margining, CCIX, and 32GT link state.
- NBIF/BIF indirect MMIO and system decode state: index/data windows, scratch registers, remap and CAM programming registers.
- Strap and RCC endpoint/downstream state: device/function strap values, reset and error controls/status, link control, LTR/PM state, MSI-X table/PBA storage, interrupt handling, and miscellaneous arbitration/function identity.
- GDC state: SDP/doorbell control and request/ack fields.

Several names intentionally share the same numeric offset because they refer to separate fields within one config dword/word. Examples visible in this chunk include `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` sharing an offset in `cfgBIFPLR3/4/5`, and many `regBIF_CFG_DEV*_RC0_*` halfword/byte fields sharing a dword offset. Correct field extraction depends on companion shift/mask definitions.

## Dependencies

- The file-level include guard and copyright/header context are outside this chunk.
- Consumers depend on AMDGPU register access helpers that know how to combine `reg*` offsets with `_BASE_IDX` values. This chunk only provides the numeric constants.
- Bitfield interpretation depends on companion `*_sh_mask.h` files for masks and shifts. Offsets alone do not describe field width, access type, reset value, side effects, or write-one-to-clear behavior.
- The address block comments identify generated register namespaces and base addresses. For `reg*` blocks in this chunk, base index 5 is consistently emitted for the paired access macros.
- The `cfgBIFPLR3`, `cfgBIFPLR4`, and `cfgBIFPLR5` blocks duplicate a PCIe capability map across logical ports. Callers must select the right port/block prefix rather than assuming one prefix aliases all ports.

## Risks and Edge Cases

- Boundary risk: this chunk begins at `cfgBIFPLR2_LANE_6_EQUALIZATION_CNTL_16GT`, omitting the start of the `BIFPLR2` address block and lane 0-5 16GT definitions. Any merged report must join this with the previous chunk before describing `BIFPLR2` as complete.
- Boundary risk: this chunk ends at `regBIF_CFG_DEV2_RC0_SLOT_STATUS2` without its `_BASE_IDX` line or the rest of the `DEV2_RC0` PCIe capability map. Treat `DEV2_RC0` as partial here.
- Offset unit risk: `cfg*` values are byte offsets, while many `reg*` values are dword-style register offsets paired with a base index. Mixing these conventions in callers would target the wrong hardware address.
- Shared-offset risk: multiple macro names can resolve to the same offset when they identify subfields of the same register. Code must use masks/shifts or appropriately sized config accessors rather than assuming each macro is a unique dword.
- Generation consistency risk: the repeated `BIFPLR3/4/5` and `DEV0/DEV1/DEV2` layouts are highly regular. Manual edits or regenerated changes in one block but not its siblings would be suspicious and should be checked against upstream generated headers.
- Hardware side-effect risk: names such as error status, interrupt status, reset control, doorbell, LTR, PM, and AER log registers likely have access side effects, but this header does not encode them.

## Unresolved Cross-Chunk References

- The start of `cfgBIFPLR2` is before line 2424. Complete block identity, earlier PCIe capability offsets, and lane 0-5 16GT equalization definitions must be taken from the prior chunk.
- The remainder of `regBIF_CFG_DEV2_RC0_*` begins after line 4878, including at least the missing `_BASE_IDX` companion for `SLOT_STATUS2` and later MSI/AER/equalization/margining definitions if the block follows the `DEV0_RC0` and `DEV1_RC0` pattern.
- Companion bit masks and shifts for all offsets are outside this file or outside this chunk, so field-level semantics remain unresolved here.
- Runtime users that read or write these macros are outside this chunk; this report cannot confirm which of these generated constants are actively used by the driver versus present for generated completeness.
