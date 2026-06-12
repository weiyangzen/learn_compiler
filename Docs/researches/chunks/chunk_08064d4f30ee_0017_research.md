# Chunk Research: chunk_08064d4f30ee_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 39083-41512

## Scope

This chunk is a generated-style slice of the NBIO 2.3 shift/mask header. It contains only C preprocessor constants for PCI/PCIe configuration-space bitfields on NBIF0 device 0 endpoint function 0 virtual functions. There are no functions, structs, enums, storage objects, include directives, conditionals, loops, or executable statements in the requested range.

The range covers the tail edge of the `VF15_VENDOR_ID` definition, nearly all of `BIF_CFG_DEV0_EPF0_VF15`, complete `BIF_CFG_DEV0_EPF0_VF16` and `BIF_CFG_DEV0_EPF0_VF17` address blocks, and the beginning of `BIF_CFG_DEV0_EPF0_VF18` through part of `LINK_CAP2`. Within the requested lines there are 2,147 `#define` entries: 1,075 `__SHIFT` constants and 1,072 `_MASK` constants. The imbalance is a chunk-boundary effect: line 39083 includes `VF15_VENDOR_ID__VENDOR_ID_MASK` while its matching shift is on line 39082, and the chunk ends after only the first three `VF18_LINK_CAP2` masks.

## APIs And Data Defined

The exported API is the AMDGPU register-field macro naming convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position for a field.
- `REGISTER__FIELD_MASK` gives the bit mask for the field, usually with an `L` suffix.
- Consumers pair these definitions with matching config-space offset macros from `nbio_2_3_offset.h` and token-pasting helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`.

The visible register families repeat a PCIe virtual-function configuration layout:

- `VF15`: starts in this chunk with `VENDOR_ID` mask only, then defines `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, BARs 1-6, CIS pointer, subsystem adapter ID, ROM base address, interrupt line/pin, min grant/max latency, PCIe capability registers, MSI and MSI-X capability registers, vendor-specific enhanced capability registers, AER registers, header/TLP-prefix logs, ATS capability/control, and ARI capability/control.
- `VF16`: complete address block in this range, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF17`: complete address block in this range, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF18`: begins at its address block and continues through conventional PCI config fields, PCIe capability registers, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, and the first part of `LINK_CAP2`. The rest of `LINK_CAP2` and later VF18 capability registers are outside the requested range.

Key field groups include:

- PCI command/status controls: I/O, memory, bus mastering, SERR, interrupt disable, capability-list presence, parity and abort status, and DEVSEL timing.
- Identity/classification fields: vendor ID, device ID, revision, program interface, subclass, base class, header type, and BIST bits.
- Addressing fields: six base-address registers, ROM base, CardBus CIS pointer, subsystem vendor/device ID, MSI address/data/mask/pending fields, MSI-X table and PBA fields.
- PCIe capability fields: device type, slot implemented flag, interrupt message number, max payload support/size, extended tag, phantom function, no-snoop, relaxed ordering, FLR, link speed/width, ASPM/PM support, clock power management, link retrain/disable/status, link bandwidth notifications, link status 2 equalization flags, and PCIe 2.0+ device/link control fields.
- Error-reporting fields: AER enhanced capability list, uncorrectable error status/mask/severity bits, correctable error status/mask bits, advanced error capability/control, ECRC generation/check controls, multiple-header logging, completion timeout logging, and header/TLP prefix log data.
- Virtualization/IOMMU related capability fields: ATS capability/control fields such as invalidation queue depth, page-aligned request, global invalidate support, STU, and ATC enable; ARI capability/control fields for MFVC/ACS groups, next function number, and ARI function group.

## Control Flow

There is no local runtime control flow. This header only contributes compile-time constants used by other C code to construct masks, extract fields, or encode writes to PCI/PCIe configuration registers.

Typical consuming flow:

1. A NBIO 2.3 consumer includes `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
2. The caller names a register and field through a helper macro or direct bit operation.
3. The helper token-pastes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this header.
4. The resulting value is used with the matching `cfg...` offset macro and the driver's MMIO or config-space access path.

This chunk can affect control decisions indirectly. Fields such as PCI command enable bits, status/error bits, AER status bits, link training/status bits, transactions-pending status, FLR initiation, ATS enable, ARI forwarding, MSI/MSI-X controls, and link bandwidth notifications may be used by driver code or firmware-mediated paths to decide whether to enable capabilities, mask errors, poll for state transitions, or report hardware faults.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants describe hardware-owned state layout.

Consumers using these definitions may read or modify PCIe virtual-function configuration state, including memory/bus-master enables, interrupt disable state, BAR contents, MSI/MSI-X delivery configuration, PCIe payload/read-request sizing, link power-management controls, link retrain/disable behavior, AER masks and severity routing, ATS translation behavior, and ARI function-group controls. Incorrect constants in this header would not fail locally; they would silently shift reads/writes to the wrong bit positions when the macros are consumed.

For `VF15`, `VF16`, and `VF17`, the chunk provides a mostly complete capability layout from conventional PCI config through ATS/ARI. For `VF18`, state coverage is intentionally incomplete at the end of the range, so any analysis of VF18 MSI/MSI-X, vendor-specific, AER, ATS, or ARI state must continue in the following chunk.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. It provides `cfgBIF_CFG_DEV0_EPF0_VF15_0_*`, `cfgBIF_CFG_DEV0_EPF0_VF16_0_*`, `cfgBIF_CFG_DEV0_EPF0_VF17_0_*`, and `cfgBIF_CFG_DEV0_EPF0_VF18_0_*` config offsets corresponding to these field layouts.
- Direct local include sites for this NBIO 2.3 shift/mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related AMDGPU config/MMIO helpers provide token-pasting and access behavior. This file only supplies field constants.
- PCI, PCI Express, SR-IOV, ATS, ARI, MSI/MSI-X, and AER architectural definitions are external semantic dependencies. The header names fields but does not specify legal sequencing, reset values, access permissions, write-one-to-clear behavior, or virtualization policy.
- The address-block comments identify NBIF0 VF blocks. Other instances and similarly named `_1` blocks appear elsewhere in the oversized generated file, so consumers must use the matching offset namespace and instance for the intended hardware block.

## Risks And Invariants

- Macro names are API. A typo, dropped underscore, suffix change, or mismatched register prefix can break token-pasting consumers at compile time or route a direct bit operation to a wrong constant.
- Each field's shift and mask must remain synchronized. A correct-looking mask with the wrong shift, or vice versa, can silently encode a different field.
- The repeated `VF15`, `VF16`, `VF17`, and `VF18` layouts are highly mechanical. Copy-generation mistakes are easy to miss because many fields share identical masks across functions.
- Boundary-local completeness checks must account for adjacent chunks. The requested range begins after `VF15_VENDOR_ID__VENDOR_ID__SHIFT` and ends before the remaining `VF18_LINK_CAP2` masks and following VF18 registers.
- Some fields have names that include `MASK` as part of the PCIe AER field name, producing constants such as `...PCIE_UNCORR_ERR_MASK__DL_PROTOCOL_ERR_MASK_MASK`. This double `MASK` spelling is intentional under the generator convention and should not be normalized by hand.
- Error and control fields can have side effects when written by consumers. Examples include AER status bits, FLR initiation, link retrain/disable, ATS enable, MSI/MSI-X enable/mask bits, and PCI command bits.
- Reserved or unusually named fields, such as `DRS_SUPPORTEDRESERVED`, should not be interpreted as safe to write solely from this header. Hardware documentation and existing driver sequences are required.
- Masks use `L`-suffixed integer constants, including full-width `0xFFFFFFFFL` values. Consumers should preserve the expected integer width/sign assumptions when porting or refactoring helper logic.

## Unresolved Cross-Chunk References

- Line 39082, immediately before the requested range, contains `BIF_CFG_DEV0_EPF0_VF15_VENDOR_ID__VENDOR_ID__SHIFT`; this chunk contains only the matching mask.
- Lines before 39083 also contain the `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp` marker and the end of the preceding `VF14` block.
- Lines after 41512 complete `BIF_CFG_DEV0_EPF0_VF18_LINK_CAP2` with `LOWER_SKP_OS_RCV_SUPPORT`, `RTM1_PRESENCE_DET_SUPPORT`, `RTM2_PRESENCE_DET_SUPPORT`, and `DRS_SUPPORTEDRESERVED` masks, then continue with `VF18_LINK_CNTL2`, `VF18_LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- The file-level license, include guard, earlier NBIO register families, later NBIO register families, and final `#endif` are outside this range.
- The offset header is required to map these field layouts to actual config offsets; this chunk alone cannot identify the numeric register address used by an access path.
- Runtime sequencing, polling timeouts, reset behavior, access restrictions, and hardware/firmware ownership rules are not represented in this macro-only slice.
