# Chunk Research: chunk_269b5efe398d_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 21121-25051

## Scope

This chunk is a generated AMD BIF 5.1 register field mask/shift header slice. It contains only preprocessor constants, all in the `#define <REGISTER>__<FIELD>_MASK <hex>` and `#define <REGISTER>__<FIELD>__SHIFT <hex>` style. There are no C declarations, functions, structs, enums, variables, conditionals, or executable statements in the requested range.

The slice starts in the middle of the `D3F4_STATUS` field group and ends in the middle of the `PSX81_WRP_BIF_STRAP_MISC_PORT_D` field group. Within the requested lines there are 3931 `#define` lines: 1966 mask constants and 1965 shift constants. The mask/shift count is intentionally uneven for this chunk because line 25051 contains `PSX81_WRP_BIF_STRAP_MISC_PORT_D__STRAP_BIF_MC_ECRC_REGEN_SUPP_MASK`; the matching `__SHIFT` is on line 25052, outside this chunk.

## APIs And Data Surface

The public surface is macro-only and becomes visible to any C file including `bif/bif_5_1_sh_mask.h`. In this tree, the header is included by AMDGPU interrupt-handler code for BIF 5.1 era ASICs, including `iceland_ih.c`, `tonga_ih.c`, and `cz_ih.c`. This chunk's constants are also paired with the companion register-address header `bif_5_1_d.h`, where matching `ix...` register offsets are defined.

Major macro families visible in the chunk:

- `D3F4_*`: PCI/PCIe configuration-space and extended-capability field definitions for device/function 4. Covered groups include status/header fields, bridge windows, power management capability, PCIe device/link/slot/root capabilities and controls, MSI/MSI map, subsystem ID, vendor-specific capability, virtual channel, serial number, AER uncorrectable/correctable status/mask/severity, root error reporting, lane equalization, ACS, and multicast capability fields.
- `D3F5_*`: A larger device/function 5 block. It includes PCIe port indirect index/data macros, internal PCIEP debug/control/TX/RX/credit/error-injection/link-controller fields, then a full PCI/PCIe config-space set similar to `D3F4_*`: vendor/device/command/status, bridge windows, PM, PCIe caps, MSI, SSID, VC, AER, lane equalization, ACS, and multicast fields.
- `C_PCIE_INDEX` and `C_PCIE_DATA`: two generic PCIe indirect-access field definitions.
- `PSX80_WRP_*`: PCIe wrapper/strap/DTM/delay-line field definitions for wrapper instance 80. This includes BIF strap feature controls, per-port A-E link speed/ASPM/misc/training/sideband fields, lane counters, eFuse fields, wrapper scratch/misc controls, PIF/adapt controls, biostimer, deterministic timing module controls, dentist gate timing, and delay-line command/status fields.
- `PSX81_WRP_*`: analogous wrapper/strap definitions for wrapper instance 81. This chunk covers the common/core strap fields and per-port A-C plus most of port D, stopping before the port D misc group is complete.

These macros are not type-checked APIs. Callers are expected to combine `_MASK` and `__SHIFT` constants with AMD register read/modify/write helpers or manual bit operations.

## Control Flow

There is no direct control flow in this chunk. The operational flow is indirect:

1. A driver source includes `bif_5_1_d.h` for register offsets and `bif_5_1_sh_mask.h` for field masks/shifts.
2. Register access code selects an `ix...` register offset, reads or prepares a 32-bit register value, then uses the corresponding field mask and shift macro to extract, clear, or insert a field.
3. For control fields, the modified value is written back to hardware; for status fields, masked values are interpreted as PCIe capability, error, link-training, wrapper, or strap state.

The repeated `_MASK`/`__SHIFT` pairs encode the hardware bit layout. Any actual branch, polling loop, interrupt flow, or error-recovery policy is in consumers outside this header.

## State

The chunk represents immutable compile-time hardware metadata:

- No runtime memory is allocated and no mutable software state is introduced.
- The macros describe hardware register state, not software-owned state.
- Field groups cover both read-only/status bits and writable controls. Examples include PCIe error status/mask/severity bits, link speed/change controls, lane equalization presets, MSI fields, ACS controls, and wrapper strap fields.
- Correctness depends on exact numeric masks and shifts matching the BIF 5.1 register specification and the `ix...` offsets in `bif_5_1_d.h`.

## Dependencies

Visible and inferred dependencies:

- Header guard and file context from earlier lines: `BIF_5_1_SH_MASK_H`.
- Companion address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`, such as `ixD3F4_DEVICE_CNTL2`, `ixD3F5_PCIE_LC_SPEED_CNTL`, `ixPSX80_WRP_DTM_CNTL`, and `ixPSX81_WRP_BIF_STRAP_FEATURE_EN_1`.
- AMDGPU register helper conventions that consume `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` names for bitfield extraction and updates.
- PCI/PCIe architectural concepts: config-space command/status, bridge windows, PM capability, MSI, PCIe device/link/slot/root caps, AER, ACS, VC, multicast, lane equalization, link training, and link-speed negotiation.
- Hardware-specific BIF/PCIEP/PSX wrapper blocks. The names imply generated register docs for BIF 5.1 rather than hand-written driver logic.

## Risks

- Boundary incompleteness: this chunk starts after the first `D3F4_STATUS` fields and ends before the matching shift for the final `PSX81_WRP_BIF_STRAP_MISC_PORT_D` mask. A merged report must not treat this chunk alone as a complete register group.
- Macro typo risk is high. A one-digit error in a mask or shift silently changes hardware register programming or status interpretation.
- Naming regularity matters. Many consumers rely on token-pasting or local conventions around `REG__FIELD_MASK` and `REG__FIELD__SHIFT`; changing underscores or suffixes can break builds even if the numeric value is unchanged.
- Cross-header alignment is critical. A field macro used with the wrong `ix...` register offset from `bif_5_1_d.h` would target unrelated hardware bits.
- Several groups are security/stability sensitive, especially PCIe AER masks/status/severity, ACS controls, MSI/MSI map fields, link training/speed controls, error injection, and strap fields. Incorrect writes could affect interrupt delivery, PCIe topology isolation, link stability, or error reporting.
- Generated-header review is sparse by nature. The safest validation is comparison against the upstream generated header or AMD register database, plus compile coverage of consumers.

## Unresolved Cross-Chunk References

- Lines 21111-21120 before this chunk define earlier `D3F4_STATUS` fields: interrupt status, capability list, PCI 66 MHz, fast back-to-back capability, and master data parity error.
- Lines before 21121 also include the preceding `D3F4_COMMAND` group, so the final report should connect this slice with the complete D3F4 PCI config block.
- Line 25052 after this chunk defines the missing `PSX81_WRP_BIF_STRAP_MISC_PORT_D__STRAP_BIF_MC_ECRC_REGEN_SUPP__SHIFT` constant.
- Lines after 25052 continue the PSX81 port D training/sideband fields and port E wrapper/strap fields, so PSX81 is incomplete in this chunk.
- Register offsets are outside this file slice in `bif_5_1_d.h`; meaningful hardware access requires joining those offsets with the field masks and shifts documented here.
