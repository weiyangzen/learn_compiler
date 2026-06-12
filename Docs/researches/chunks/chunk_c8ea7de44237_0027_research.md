# Chunk Research: chunk_c8ea7de44237_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 64333-66794

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, conditionals, or executable statements. The visible API is a large set of `#define` constants that describe PCIe/NBIO register field bit positions and masks.

The range starts inside the `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST` register, with the three mask definitions whose matching shift definitions are in the prior chunk. It then covers the tail of the `BIF_CFG_DEV0_RC1` PCIe root-complex capability area, transitions at line 64967 into `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, and ends inside `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` after two shift definitions.

## APIs And Data Defined

- The public API surface is generated macro constants named like `BIF_CFG_DEV0_RC1_*__FIELD__SHIFT`, `BIF_CFG_DEV0_RC1_*__FIELD_MASK`, `BIF_CFG_DEV0_EPF0_1_*__FIELD__SHIFT`, and `BIF_CFG_DEV0_EPF0_1_*__FIELD_MASK`.
- This chunk contains 2,117 visible `#define` directives: 1,058 `__SHIFT` constants and 1,059 `_MASK` constants. The extra mask comes from the start boundary cutting into a register after its shifts.
- Register comment anchors identify 342 register groups plus one `addressBlock` comment. They are not C symbols, but they structure the generated field definitions and show which shifts and masks belong together.
- All visible definitions are compile-time constants. They do not allocate storage and do not carry reset values, access permissions, write-one-to-clear semantics, or programming order.
- The matching offset API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, where the same register names appear as `cfgBIF_CFG_DEV0_*` config-space offsets. For example, `cfgBIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`, `cfgBIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL`, and `cfgBIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` correspond to field macros in this slice.

Major visible register families include:

- `BIF_CFG_DEV0_RC1` PCIe Data Link Feature, 16 GT/s PHY, margining, 32 GT/s PHY, alternate protocol, and routing-table capability fields.
- `BIF_CFG_DEV0_RC1` per-lane controls for 16 GT/s equalization, per-lane margining command/status, and 32 GT/s equalization across lanes 0-15.
- `BIF_CFG_DEV0_RC1` link status fields for equalization completion, phase success, link-equalization requests, parity mismatch status, modified training-sequence data, AP data/select masks, and RTR data.
- `BIF_CFG_DEV0_EPF0_1` conventional PCI configuration fields: vendor/device ID, command/status, revision/class, cache line, latency, header type, BIST, BARs, CardBus CIS pointer, subsystem/adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- `BIF_CFG_DEV0_EPF0_1` PCI PM capability fields: PM capability list, power-management capabilities, PME support/status, power state, and data scale/select.
- `BIF_CFG_DEV0_EPF0_1` PCIe base capability fields: PCIe capability header, device/link capabilities, device/link control, device/link status, device/link capability/control/status version 2, target link speed, equalization status, ASPM/L1 fields, and miscellaneous capability bits.
- `BIF_CFG_DEV0_EPF0_1` MSI and MSI-X fields: MSI enable/multiple-message control, 32-bit and 64-bit address/data/mask/pending fields, MSI-X enable/function mask/table/PBA fields.
- `BIF_CFG_DEV0_EPF0_1` extended PCIe capability fields: vendor-specific, virtual channel, device serial number, advanced error reporting, resizable BAR, power budgeting, dynamic power allocation, secondary PCIe, ACS, PASID, multicast, LTR, ARI, SR-IOV, Data Link Feature, 16 GT/s PHY, margining, and the start of VF resizable BAR definitions.
- Error-reporting fields include uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- Virtualization-related fields include ACS request/completion redirect controls, PASID enable/execution/privileged-mode controls, ARI next-function/function-group fields, SR-IOV enable/VF enable/VF migration/ARI-capable hierarchy controls, VF count/stride/device/page-size fields, VF BAR base address fields, and the beginning of VF resizable BAR capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor replaces macro names with integer constants during compilation.

The typical consuming flow is:

1. A NBIO 4.3.0 consumer includes both `nbio_4_3_0_offset.h` and this `nbio_4_3_0_sh_mask.h` header.
2. Register helper macros combine an offset macro such as `cfgBIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL` with field macros such as `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL__VF_EN__SHIFT` and `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL__VF_EN_MASK`.
3. The driver reads, writes, or read-modify-writes the PCI configuration or NBIO register through AMDGPU/SOC15 register access helpers.
4. Hardware state changes or status extraction occur in the consuming code, not in this header.

This chunk can still influence runtime behavior indirectly. If a mask or shift is wrong, otherwise valid code can test the wrong status bit, write the wrong PCIe capability field, fail to preserve reserved bits, or expose incorrect PCIe/SR-IOV/interrupt/error-reporting behavior.

## State And Data Effects

- The chunk has no mutable software state and performs no IO by itself.
- The constants describe hardware-visible state layouts for PCIe root-complex and endpoint-function configuration registers under NBIO 4.3.0.
- `RC1` state represented here includes Data Link Feature support/status, 16 GT/s and 32 GT/s link equalization, parity mismatch reporting, margining readiness and per-lane margin commands/status, alternate protocol control/data, and routing-table data.
- `EPF0_1` state represented here includes standard PCI configuration identity/control/status fields, BAR decode fields, PM/PCIe/MSI/MSI-X capability state, advanced error reporting state, virtual-channel resource state, resizable BAR state, power-budget/DPA state, lane equalization controls, access-control services, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, and margining state.
- Many fields are status-like and should only be read or interpreted by consumers. Others are control-like and may be written by PCI core, AMDGPU, firmware-mediated flows, or hardware initialization code.
- Several register families have repeated per-lane or per-BAR layouts. The repeated naming pattern is part of the API contract: lane 0-15 and BAR 1-6 fields are distinct symbols even when their masks and shifts are identical.
- Reserved fields are still represented by masks in some registers, especially simple full-register reserved definitions. Consumers should preserve reserved bits unless authoritative hardware programming documentation says otherwise.

## Dependencies

- Direct include sites found in this repository are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`
- Each direct include site also includes `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which supplies the register/config offsets that pair with this shift/mask header.
- Runtime access depends on AMDGPU register helper infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD`. Those helpers are outside this chunk and decide the actual register access method.
- The chunk belongs to a generated ASIC register family. Neighboring generated NBIO headers such as `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_6_1_sh_mask.h` contain related field names and can be comparison points, but this file is the NBIO 4.3.0 contract for the direct consumers above.
- Plain-text searches in `amdgpu/` and `pm/swsmu/smu13/` did not show direct use of the exact `RC1` and `EPF0_1` PCIe capability symbols from this slice. They may be included for generated header completeness, for token-pasted helper use, or for compatibility with code paths not visible through simple literal references.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any change to a `__SHIFT` or `_MASK` value can silently corrupt register programming while preserving compilation.
- Macro names are API. Consumers and generated helper patterns can depend on exact register prefixes, field names, instance names, lane numbers, BAR numbers, and suffix forms.
- Shift/mask pairs must remain consistent. A field with mask `0x00003F00L` and shift `0x8`, for example, is expected to describe a contiguous field starting at bit 8. Boundary checks must account for this requested chunk starting and ending mid-register.
- PCIe capability header fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` recur across many enhanced capability blocks. Copying a mask from a similar-looking block is only safe if the exact generated field names and bit positions match.
- Status, mask, severity, and clear-like fields are not interchangeable. AER uncorrectable/correctable error status, mask, and severity registers intentionally share many bit names but represent different hardware semantics.
- Link training and margining fields are sensitive hardware controls/status. Incorrect lane index, preset, receiver number, margin type, usage model, or payload handling can make diagnostics misleading or perturb link behavior.
- SR-IOV, ARI, PASID, ACS, VF BAR, and VF resizable BAR fields affect PCIe virtualization and isolation behavior. Incorrect masks in these areas can affect VF enumeration, VF BAR sizing, address decode, peer-to-peer routing, or address-space identifiers.
- BAR and ROM base address masks intentionally cover address and control subfields. Consumers must avoid treating an address mask as a full software pointer without applying PCI configuration-space rules.
- This header does not encode reset values or access permissions. Safe writes require the offset header plus the hardware register database or well-reviewed consuming code.

## Unresolved Cross-Chunk References

- Lines 64333-64335 are the mask half of `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`; the register comment and matching `CAP_ID`, `CAP_VER`, and `NEXT_PTR` shift macros are immediately before this chunk.
- The `BIF_CFG_DEV0_RC1` address block began earlier than this chunk. Earlier RC1 PCIe capability definitions, including the ACS control masks directly preceding DLF, are outside this range.
- The chunk ends after `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL__VF_BAR_TOTAL_NUM__SHIFT`. The remaining `VF_BAR_SIZE` and `VF_BAR_SIZE_SUPPORTED_UPPER` shifts plus all masks for `PCIE_VF_RESIZE_BAR1_CNTL` continue after line 66794.
- Additional `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR2` through later VF resizable BAR definitions also continue after this chunk.
- The offset values and base-index details are not in this chunk; they must be resolved through `nbio_4_3_0_offset.h`.
- Field meanings that require PCIe specification interpretation, AMD hardware programming order, reset values, side effects, or read/write permissions are not visible here and need external hardware documentation or consuming driver code.
