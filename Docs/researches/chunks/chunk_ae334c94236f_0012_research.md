# Chunk Research: chunk_ae334c94236f_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 27083-29542

## Scope

This chunk is a generated-style slice of the NBIO 7.7.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, storage objects, include directives, conditionals, or executable statements are visible in this range.

The visible API surface is made of register-field metadata macros. `REGISTER__FIELD__SHIFT` gives the low bit position for a field, and `REGISTER__FIELD_MASK` gives the corresponding packed bit mask. This range contains 2,155 `#define` entries, including 1,081 shift definitions and 1,111 mask definitions, across 295 visible register or address-block comments.

## APIs And Data Defined

The chunk starts at the final mask definitions for `BIFPLR5_IO_BASE_LIMIT_HI`, then defines most of the `BIFPLR5` PCI/PCIe configuration and extended capability field map:

- Standard PCI configuration and bridge fields: capability pointer, interrupt line and pin, extended bridge control, vendor-specific capability list, subsystem IDs, PCI power-management capability and status/control, PCIe capability, device/link/slot/root control and status, MSI, SSID, and MSI mapping capability fields.
- PCIe virtual-channel and resource fields: VC enhanced capability list, port VC capabilities/control/status, and VC0/VC1 resource capability/control/status fields.
- PCIe AER fields: advanced error reporting capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command, error source ID, and TLP prefix logs.
- PCIe secondary, ACS, multicast, LTR, ARI, DPC, RP PIO, ESM, data-link feature, 16 GT/s PHY, margining, and CCIX capability fields.
- Repeated lane-specific fields for equalization and margining: lane 0 through lane 15 for PCIe secondary equalization, 16 GT/s equalization, margining control/status, and CCIX ESM 20 GT/s and 25 GT/s equalization presets.
- Indirect and scratch register fields after the `nbio_nbif0_bif_bx_*` address blocks: `BIF_BX_PF0_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `RSMU_INDEX`, `RSMU_DATA`, `BIF_BX0_PCIE_INDEX/DATA` and `INDEX2/DATA2`, SBIOS and BIOS scratch registers 0-15, RLC/VCE/UVD interrupt control fields, and GFX MMIO register CAM address/remap/control/completion fields.
- Strap fields in `nbio_nbif0_rcc_strap_BIFDEC1`: complete visible definitions for `RCC_STRAP0_RCC_BIF_STRAP0` and `RCC_STRAP0_RCC_BIF_STRAP1`, plus the first part of `RCC_STRAP0_RCC_BIF_STRAP2`.

The largest visible repeated groups are `BIFPLR5_PCIE_ESM_CAP_1` through `BIFPLR5_PCIE_ESM_CAP_7`, which expose bitmaps for ESM data-rate support ranges; `BIFPLR5_PCIE_UNCORR_ERR_*`, which repeat the same AER uncorrectable-error bit layout across status, mask, and severity registers; and the per-lane equalization/margining blocks.

## Control Flow

There is no local runtime control flow. The only ordering is generated register-map order:

1. Continue the `BIFPLR5` PCI bridge/config-space field block from the previous chunk.
2. Walk through PCIe base capabilities and extended capabilities.
3. Define repeated per-lane PCIe equalization and margining field layouts.
4. Enter later NBIO/BIF address blocks for indirect indexes, data ports, scratch registers, interrupts, CAM remapping, and strap registers.
5. End in the middle of the `RCC_STRAP0_RCC_BIF_STRAP2` field definitions.

Runtime control flow lives in AMDGPU NBIO consumers that include this header and combine these masks with register offsets. A typical consuming path reads a register with `RREG32_SOC15` or an indirect PCIe-port accessor, isolates a field with a mask/shift or `REG_GET_FIELD`, modifies it with `REG_SET_FIELD` or explicit bit operations, then writes it back with `WREG32_SOC15` or a matching write helper.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state surfaces that consumers can read or program:

- PCIe configuration state: interrupt routing, power management, device/link/slot/root controls and status, MSI/MSI mapping, virtual channels, LTR, ARI, DPC, ACS, multicast, data-link feature, PHY 16 GT/s, margining, ESM, and CCIX capability fields.
- Error and recovery state: AER correctable and uncorrectable status/masks/severity, root error command/source identifiers, DPC status/error source, RP PIO status/mask/severity/system-error/exception fields, and TLP/header log payloads.
- Low-level NBIO access and firmware communication state: BIF MMIO/RSMU indirect index/data ports, PCIE index/data windows, BIOS/SBIOS scratch registers, and RLC/VCE/UVD interrupt control bits.
- Address-remap/CAM state: GFX MMIOREG CAM address/remap entries 0-7, CAM enable bits, and completion payload registers.
- Strap-derived policy state: PCIe generation disable/kill bits, VGA/BIOS ROM and memory aperture straps, error-ignore straps, reset/link-down behavior, DLF/PHY/margining/slot-power straps, SWUS aperture configuration, and power-break/vlink timing straps.

Because these are compile-time constants, local failure modes are not memory-safety bugs in this file. The practical failure mode is silent hardware misprogramming if a consumer uses a wrong mask, mismatched shift, or macro from a neighboring ASIC family.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes `nbio/nbio_7_7_0_offset.h` and `nbio/nbio_7_7_0_sh_mask.h`. That file uses NBIO register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, and `REG_SET_FIELD`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, supplies the `reg...` address macros for fields defined here. This chunk alone does not include addresses or base indices.
- AMDGPU register-helper macros depend on exact macro spelling. Field helpers expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention and use token pasting to find these constants.
- Neighboring NBIO/NBIF generation headers contain similar names, for example `RCC_STRAP0_RCC_BIF_STRAP2` appears in `nbif_6_3_1_sh_mask.h` with a similar but not identical field set. Consumers must include the ASIC-specific header that matches the offset map.
- The hardware register database or generated source that produced this file is an external dependency. The local C header does not prove access type, reset value, write-one-to-clear semantics, or reserved-bit behavior.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit error in a `SHIFT` or `_MASK` macro can change PCIe link, error-reporting, strap, interrupt, or aperture behavior while still compiling cleanly.
- Shift and mask pairs must stay synchronized. Many fields have identical names across status, mask, severity, control, and lane-instance registers, so copy/paste or generation drift can be hard to detect by inspection.
- Repeated lane blocks must remain aligned by suffix. The lane 0-15 equalization and margining groups expose nearly identical field layouts; an instance-number error would direct consumers to the wrong lane.
- Some macros intentionally cover full 32-bit payloads, such as header logs, TLP prefix logs, scratch registers, CAM completion values, and reserved fields. Consumers must not assume every mask is a narrow field.
- Error registers include status, masking, severity, system-error, and exception surfaces. Confusing those register families can either hide real PCIe faults or escalate nonfatal conditions incorrectly.
- Strap fields can encode boot-time or fuse/ROM strap policy. Runtime writes to strap registers, when supported by hardware, need read-modify-write care to avoid disturbing unrelated strap bits.
- The chunk crosses generated address-block boundaries. Any chunk-local completeness checker must treat the `BIFPLR5` block, indirect BIF blocks, and `RCC_STRAP0` strap block as separate register-map regions.
- This generated-style header should remain synchronized with `nbio_7_7_0_offset.h`. A correct mask applied to an incorrect register offset is still a hardware programming bug.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `BIFPLR5_IO_BASE_LIMIT_HI` heading and its shift definitions. This chunk begins only with the two remaining masks for `IO_BASE_31_16` and `IO_LIMIT_31_16`.
- Earlier lines in the same file define the start of the `BIFPLR5` PCI configuration block, including vendor/device/class/header/base-address fields that precede this slice.
- The chunk ends at line 29542 after `RCC_STRAP0_RCC_BIF_STRAP2__STRAP_SWUS_SEC_LVL_OVRD_EN_MASK`. The remaining `RCC_STRAP0_RCC_BIF_STRAP2` masks continue immediately after the range, including masks for `STRAP_GMI_DNS_SDP_CLKREQ_TOGGLE_DIS`, `STRAP_ACS_MSKSEV_EP_HIDE_DIS`, `STRAP_CFG_PG_FW_INTERLOCK_EXIT_EN`, `RESERVED_BIF_STRAP2`, `STRAP_LTR_IN_ASPML1_DIS`, `STRAP_GFXAZ_POWERSTATE_INTERLOCK_EN`, `STRAP_PWRBRK_DEGLITCH_CYCLE`, `STRAP_PWRBRK_DEGLITCH_BYPASS`, and `STRAP_VLINK_PMETO_LDN_EXIT_BY_LNKRST_DIS`.
- Later chunks continue with `RCC_STRAP0_RCC_BIF_STRAP3` and subsequent strap registers. The full strap policy surface cannot be reconstructed from this chunk alone.
- The file-level license, include guard, earlier NBIO register groups, later register groups, and final `#endif` are outside this requested range.
- Absolute register addresses, base-index information, register access paths, and actual programming sequences are outside this shift/mask chunk and require the matching offset header plus consumer code such as `nbio_v7_7.c`.
