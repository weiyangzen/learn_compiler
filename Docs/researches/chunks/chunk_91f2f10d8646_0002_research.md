# Chunk Research: chunk_91f2f10d8646_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 2470-4904

## Scope

This chunk is a middle slice of the generated AMD NBIF 6.3.1 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, include-guard boundaries, or closing `#endif` are visible in this range.

The range defines 2,145 `#define` entries for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_VF*`. The naming convention is the generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed mask for that field. The matching register-address constants live in `nbif_6_3_1_offset.h` with `cfg...` names.

## APIs And Data Defined

The chunk exports compile-time field metadata for virtual-function PCI/PCIe configuration blocks:

- It starts inside the `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS` register, containing the trailing uncorrectable-error status masks for receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned TLP egress blocked.
- It completes the rest of the visible VF0 advanced error reporting tail: uncorrectable error mask, uncorrectable error severity, correctable error status/mask, advanced error capability/control, header log dwords 0-3, TLP prefix log dwords 0-3, ARI enhanced capability list, ARI capability, and ARI control.
- It contains complete repeated address blocks for `nbif_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, `nbif_bif_cfg_dev0_epf0_vf2_bifcfgdecp`, and `nbif_bif_cfg_dev0_epf0_vf3_bifcfgdecp`.
- Each complete VF1/VF2/VF3 block defines PCI configuration header fields: vendor/device IDs, command/status, revision/class/prog interface, cache line, latency, header type, BIST, BARs 1-6, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Each complete VF1/VF2/VF3 block defines PCIe capability fields: capability list header, PCIe capability, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, MSI, MSI-X, vendor-specific extended capability fields, AER fields, header/TLP-prefix logs, and ARI fields.
- It starts the `nbif_bif_cfg_dev0_epf0_vf4_bifcfgdecp` block and reaches only through the first three `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP` shift definitions.

The full repeated VF1/VF2/VF3 blocks are structurally identical in this range: each has 622 macro definitions. The chunk also contains 162 VF0 macros from the tail of a prior block and 117 VF4 macros from the beginning of the next block.

## Control Flow

There is no runtime control flow in this chunk. The only visible structure is ordered generated macro data grouped by comment headers and address-block comments.

Typical consuming flow is indirect:

1. NBIF 6.3.1 implementation code includes `nbif_6_3_1_offset.h` for register offsets and this header for field masks/shifts.
2. Driver code uses AMDGPU field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or `WREG32_FIELD*` with exact macro names produced by token pasting.
3. The helper expands the selected `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros to construct, update, or decode register values before MMIO/config-space access.

The specific VF configuration macros in this chunk are data contracts for virtual-function PCIe configuration and error-reporting registers; the chunk itself does not decide when a VF is enabled, reset, exposed, masked, or reported.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware-visible PCI/PCIe configuration state for NBIF virtual functions:

- PCI command/status bits cover IO, memory, bus mastering, SERR, interrupt disable, device readiness, abort/error status, parity, and class/header identity fields.
- BAR, ROM, adapter ID, and capability-pointer masks describe the layout of address and identity fields exposed through VF configuration space.
- PCIe capability fields describe payload/read request sizing, FLR capability/initiation, error-reporting enables, link speed/width/training/status, ASPM and clock power management, completion timeout controls, atomic operation capability/control, LTR, OBFF, emergency power reduction, and related feature bits.
- MSI and MSI-X fields describe capability list pointers, message control bits, 32-bit and 64-bit message address/data fields, masks, pending bits, table BIR/offset, and PBA BIR/offset.
- AER fields describe uncorrectable/correctable error status, masks, severities, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- ARI fields describe enhanced capability list links, next function number, function-group capabilities, enables, and function-group selection.

Errors in these macros do not corrupt local memory in this header. The practical effect of an incorrect value is that consumers can program or decode the wrong hardware bit, which can misrepresent VF PCIe capabilities, mask or surface the wrong error condition, or configure an interrupt/address/control field incorrectly.

## Dependencies

- Direct C inclusion in this tree is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`, which includes both `nbif/nbif_6_3_1_offset.h` and `nbif/nbif_6_3_1_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, supplies the `cfgBIF_CFG_DEV0_EPF0_VF*_*` register offsets for the registers whose field layouts are defined here. This chunk alone cannot locate the registers.
- Register access depends on AMDGPU register helper macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings. The macro names are therefore part of the compile-time API, not just documentation.
- The values are generated ASIC contract data for NBIF 6.3.1. Similar VF PCI/PCIe configuration blocks appear elsewhere in this same file and in other ASIC-generation headers, but those are separate hardware maps and should not be assumed interchangeable.
- No specific direct reference to the VF1/VF2/VF3/VF4 field names was found in the brief consumer search beyond inclusion of the header; these constants may be available for generated tables, future consumers, diagnostics, or token-pasted access paths not visible as literal macro names.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can silently modify or decode an adjacent PCIe configuration bit.
- Macro spelling is an API. Renaming a register or field macro can break token-pasting consumers even if the numeric value is unchanged.
- The repeated VF blocks must remain aligned. VF1, VF2, and VF3 repeat the same field layout; accidental drift between instances would compile but make one virtual function expose or consume a different configuration contract than the others.
- Field widths vary from single bits to full 32-bit payloads. Consumers must not assume all masks are narrow control bits; examples include BARs, message addresses, masks/pending bitmaps, header logs, and TLP prefix logs.
- Several PCIe fields have write-sensitive semantics in hardware, such as status, error, FLR, interrupt, MSI/MSI-X, and AER fields. The header cannot encode access type, write-one-to-clear behavior, reset values, or privilege/virtualization policy.
- This is generated-style hardware data. Manual edits risk diverging from the authoritative register database and from `nbif_6_3_1_offset.h`.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS`, including its comment header and all `__SHIFT` definitions plus the first several masks. This chunk starts at line 2470 with the remaining masks for that same register.
- Earlier chunks also contain the beginning of the VF0 address block, including VF0 PCI header, PCIe capability, MSI/MSI-X, vendor-specific, and AER capability list fields. This chunk only captures VF0's AER/ARI tail.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP`, adding `INT_MESSAGE_NUM__SHIFT` and all masks, then continue through the rest of the VF4 PCIe capability, MSI/MSI-X, AER, and ARI groups.
- Later file chunks continue with additional VF address blocks beyond VF4; the full count and shape of all virtual-function blocks cannot be established from this chunk alone.
- Absolute register addresses, base indices, and config-space routing are outside this chunk in the matching offset header and in NBIF driver code.
