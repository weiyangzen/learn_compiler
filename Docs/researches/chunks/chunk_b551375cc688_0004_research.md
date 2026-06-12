# Chunk Research: chunk_b551375cc688_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 12896-16998

## Scope and Role

This chunk is a middle slice of the AMD BIF 5.1 register shift/mask header. The visible range contains only C preprocessor constants for register bitfields: 4,103 `#define` entries, with no functions, structs, enums, conditionals, include directives, or executable control flow.

The macros follow the generated AMD register-header convention:

- `<REGISTER>__<FIELD>_MASK` gives the unshifted register mask in the 32-bit register value.
- `<REGISTER>__<FIELD>__SHIFT` gives the right-shift amount for that field.

The chunk spans three PCIe function/register-prefix groups:

- `D2F5`, lines 12896-14402: tail of device/function 2:5 bitfields, beginning mid-register in `D2F5_PCIE_LC_CNTL3`.
- `D3F1`, lines 14403-16340: a complete visible block for device/function 3:1, from `D3F1_PCIE_PORT_INDEX` through `D3F1_PCIE_MC_OVERLAY_BAR1`.
- `D3F2`, lines 16341-16998: start of device/function 3:2 bitfields, ending after the first two `D3F2_PCIE_LC_SPEED_CNTL` definitions.

There are 2,051 visible `_MASK` macros and 2,052 visible `__SHIFT` macros. The extra shift is caused by the line-range boundary: `D2F5_PCIE_LC_CNTL3__LC_AUTO_SPEED_CHANGE_ATTEMPTS_ALLOWED_MASK` is on line 12895, just before this chunk, while its shift is line 12896.

## Visible API Surface

This chunk exports compile-time bitfield names for BIF 5.1 PCIe/link and PCI configuration registers. The constants are intended to be paired with register index/address macros from the sibling `bif_5_1_d.h` header, such as `ixD2F5_PCIE_LC_CNTL3`, `ixD3F1_PCIE_LC_CNTL`, and `ixD3F2_PCIE_LC_SPEED_CNTL`.

Major visible groups include:

- PCIe link-control fields: `PCIE_LC_CNTL`, `PCIE_LC_CNTL2`, `PCIE_LC_CNTL3`, `PCIE_LC_CNTL4`, `PCIE_LC_CNTL5`, `PCIE_LC_CNTL6`, `PCIE_LC_BW_CHANGE_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_CDR_CNTL`, `PCIE_LC_LANE_CNTL`, equalization coefficient registers, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5`.
- PCIe port, transaction, flow-control, receive, error-injection, and debug fields: `PCIEP_PORT_CNTL`, `PCIE_TX_*`, `PCIE_RX_*`, `PCIE_FC_*`, `PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_PHYSICAL`, and `PCIEP_ERROR_INJECT_TRANSACTION`.
- PCI/PCIe configuration-space fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, bus and memory base/limit registers, interrupt/power-management capabilities, PCIe capability registers, link/device/slot/root capability and control registers, MSI and SSID fields, vendor-specific fields, virtual-channel fields, device serial number fields, advanced error reporting fields, ACS fields, and multicast capability fields.
- Per-lane equalization fields for `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`.

The `D3F1` portion appears structurally complete for this function within the range. The `D2F5` portion begins after earlier `PCIE_LC_CNTL3` fields, and the `D3F2` portion stops immediately after `LC_GEN2_EN_STRAP` in `PCIE_LC_SPEED_CNTL`, so those two prefixes require adjacent chunks for full register coverage.

## Control Flow

There is no runtime control flow in this chunk. It contributes preprocessor symbols that consumers can use during compilation to build, mask, shift, read, or update register field values.

The effective control flow lives in AMDGPU driver code outside this header. Typical use is a read-modify-write sequence: read a register through MMIO or indexed-register helpers, clear or extract a field using `<REGISTER>__<FIELD>_MASK`, shift by `<REGISTER>__<FIELD>__SHIFT`, then write the updated register value back. In this tree, `bif_5_1_sh_mask.h` is included by BIF 5.1 interrupt-handler sources such as `iceland_ih.c`, `tonga_ih.c`, and `cz_ih.c`; direct references to the exact macros in this chunk are not visible outside generated headers in a simple source search.

## State and Data Model

The chunk models hardware register state, not software-owned mutable state. Every macro is a numeric constant describing a field position in a 32-bit BIF/PCIe register.

The PCIe link-control fields represent state and controls for link power management, link reset and training, link width and speed negotiation, equalization, receiver/PHY commands, low-power states, retry/failure status, lane disable/corruption bits, and link-state machine diagnostics. Examples include masks for ASPM/L1 behavior, speed-change initiation and failure, advertised/current data rates, dynamic lane power state, N-FTS counts, receiver detection, EQ presets, and LC state registers.

The PCI/PCIe capability fields represent standard configuration-space state: command/status bits, bridge windows, MSI information, device/link/slot/root capabilities and control, advanced error reporting status/mask/severity, lane error/equalization reporting, ACS, virtual channels, and multicast registers. These are plain field constants; access ordering, side effects, clear-on-write behavior, and read-only versus writeable semantics are defined by hardware and consumer code, not by this header.

## Dependencies

- The file is protected by `BIF_5_1_SH_MASK_H` and is a standalone generated-style mask/shift header.
- Register address/index pairing depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`; this chunk does not define `mm*` or `ix*` register addresses.
- Consumers depend on AMDGPU register access helpers and field helper macros, such as `RREG32`/`WREG32`-style accessors and `REG_SET_FIELD`/`REG_GET_FIELD`-style bitfield operations, defined elsewhere in the driver tree.
- Correct hardware interpretation depends on the BIF 5.1 ASIC register specification. This header gives numeric masks and shifts only; it does not encode permissions, reset values, side effects, or sequencing constraints.
- Several visible prefixes mirror each other across PCIe functions (`D2F5`, `D3F1`, `D3F2`). Whole-function reasoning depends on adjacent chunks that contain the rest of each repeated register set.

## Risks and Invariants

- Manual edits are high risk. A wrong mask, wrong shift, or swapped field name would still compile but could silently read or write the wrong PCIe hardware bit.
- Mask/shift pairs are an invariant. Consumers generally expect both `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to exist. This chunk starts with a shift whose mask is outside the range and ends inside a register whose remaining fields continue after the range.
- Similar repeated prefixes make copy/paste mistakes easy. For example, `D3F1_*` and `D3F2_*` fields often have identical masks and shifts but apply to different PCIe function register indices.
- The macros are untyped integer constants. The compiler cannot prevent using a mask for the wrong register, combining a `D2F5` field with a `D3F1` address, or treating a status bit as a writeable control bit.
- Some fields likely have hardware side effects or special write semantics, especially error status, speed-change, reset, hot-plug, link-training, and error-injection fields. This chunk cannot express those semantics.
- The range includes standard PCIe capability and error-reporting fields where reserved bits and write-one-to-clear behavior are common. Callers must preserve reserved bits and follow register-specific access rules from the hardware specification.

## Unresolved Cross-Chunk References

- Lines before 12896 contain the beginning of `D2F5_PCIE_LC_CNTL3`, including `LC_AUTO_SPEED_CHANGE_ATTEMPTS_ALLOWED_MASK` on line 12895 and earlier `D2F5` link-control fields.
- Lines after 16998 contain the rest of `D3F2_PCIE_LC_SPEED_CNTL`, starting with `LC_GEN3_EN_STRAP_MASK` on line 16999, plus later `D3F2` register families.
- Full `D2F5`, `D3F1`, and `D3F2` register address mappings must be merged from `bif_5_1_d.h`; this chunk provides field layout only.
- Actual runtime use of these fields is outside the chunk in AMDGPU BIF/interrupt and register-access code. This report cannot establish which visible fields are exercised on each supported ASIC without those call sites.
