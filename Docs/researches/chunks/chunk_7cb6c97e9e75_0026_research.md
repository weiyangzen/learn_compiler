# Chunk Research: chunk_7cb6c97e9e75_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 61101-63554

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains PCI/PCIe configuration-space bitfield constants only: 2,145 `#define` lines, with 1,077 `__SHIFT` definitions and 1,068 `_MASK` definitions. There are no functions, structs, enums, executable statements, include directives, or conditional compilation blocks in the requested range.

The range starts at the final mask for `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS`, then completes the remaining visible EPF0 lane margining definitions for lanes 6-15. It then covers full generated mask/shift blocks for `BIF_CFG_DEV2_EPF1_0_*` and `BIF_CFG_DEV2_EPF2_0_*` endpoint-function PCI configuration spaces. The last section starts the `nbio_pcie0_bifplr0_cfgdecp` address block and runs through the early bridge/root-port `BIFPLR0_0_*` PCIe capability fields, ending mid-register in `BIFPLR0_0_LINK_CAP`.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU register helpers. Each field is normally represented by:

- `REGISTER__FIELD__SHIFT`: low bit index for `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned bit mask for `FIELD`.

Representative groups in this range include:

- `BIF_CFG_DEV2_EPF0_0_LANE_6_MARGINING_LANE_CNTL__LANE_6_RECEIVER_NUMBER__SHIFT` and corresponding masks for lane margining command fields.
- `BIF_CFG_DEV2_EPF1_0_COMMAND__BUS_MASTER_EN_MASK`, `BIF_CFG_DEV2_EPF1_0_STATUS__CAP_LIST_MASK`, and the conventional PCI endpoint header fields for EPF1.
- `BIF_CFG_DEV2_EPF1_0_PCIE_UNCORR_ERR_STATUS__COMPLETION_TIMEOUT_STATUS_MASK`, AER status/mask/severity fields, correctable-error fields, and log fields.
- `BIF_CFG_DEV2_EPF2_0_MSI_MSG_CNTL__MSI_EN_MASK`, MSI/MSI-X table and pending-bit fields, and matching 64-bit message-data variants.
- `BIF_CFG_DEV2_EPF1_0_PCIE_ACS_*`, `PCIE_PASID_*`, and `PCIE_ARI_*` extended-capability fields, repeated for EPF2.
- `BIFPLR0_0_COMMAND`, `BIFPLR0_0_SECONDARY_STATUS`, `BIFPLR0_0_MEM_BASE_LIMIT`, `BIFPLR0_0_PREF_BASE_LIMIT`, `BIFPLR0_0_PMI_*`, `BIFPLR0_0_DEVICE_*`, and the visible prefix of `BIFPLR0_0_LINK_CAP`.

These names are part of a token-pasting contract. Helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and related AMDGPU register-access macros construct these symbols from register and field tokens, so both the spelling and numeric values are externally significant.

## Register Families Covered

The first visible family finishes EPF0 PCIe margining metadata:

- One carry-in line for lane 5 margining status payload mask.
- Lanes 6-15 margining control and status pairs.
- Per-lane fields are repeated with a stable layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and margin payload/status payload at bits 8-15.

The EPF1 and EPF2 families are near-identical endpoint-function configuration blocks:

- Conventional PCI config header fields: vendor/device IDs, command/status, revision/class code, cache line, latency, header type, BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM base, capability pointer, interrupts, min grant, and max latency.
- Vendor and power-management capability fields: vendor capability list, adapter ID, PMI capability, PME support, power state, PME enable/status, data select/scale, and power-management data.
- PCIe capability fields: device/link capabilities, controls, statuses, second-generation device/link fields, completion timeout controls, OBFF, atomic operation controls, LTR, emergency power reduction, DRS, and equalization/compliance status.
- MSI and MSI-X fields: capability list metadata, enable/multiple-message controls, address/data registers, masks, pending bits, table offsets, PBA offsets, function mask, and table size.
- Vendor-specific PCIe extended capability fields and advanced error reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, TLP prefix logs, and ECRC controls.
- BAR enhanced capability/control fields for BAR1-BAR6, power-budgeting fields, dynamic power allocation capability/status/control and per-substate allocations.
- Access Control Services, PASID, and ARI extended capability/control fields.

The final visible BIFPLR0 block is a PCIe/root-port or bridge-like config block:

- Conventional header and bridge-window fields: bus numbering, IO base/limit, secondary status, memory base/limit, prefetchable memory base/limit and upper dwords, IO high dword, ROM base, interrupt line/pin, and external bridge control.
- Capability prefix fields: vendor capability list, PMI capability/status/control, PCIe capability, device capability/control/status, and the beginning of link capability.

## Control Flow

There is no local runtime control flow. The file is compile-time metadata arranged as comment-delimited register groups followed by shift definitions and mask definitions.

The consuming flow is indirect:

1. NBIO 7.7.0 code includes this header together with the matching offset header.
2. Driver code selects a register offset such as `regBIF_CFG_DEV2_EPF1_0_VENDOR_ID`, `regBIF_CFG_DEV2_EPF2_0_VENDOR_ID`, or `regBIFPLR0_0_LINK_CAP`.
3. Register helpers read, update, or decode a 16-bit or 32-bit hardware config value by applying the `__SHIFT` and `_MASK` constants from this file.
4. Hardware-visible PCIe configuration, status, interrupt, error-reporting, power-management, or capability state changes occur outside this header.

No ordering rules, polling loops, reset sequencing, side-effect handling, or write-one-to-clear behavior is expressed here.

## State And Semantics

The chunk defines hardware register layout, not software state. Each macro describes where a named field lives in a PCI/NBIO configuration word.

State represented by these fields includes:

- PCI command enables, status/error bits, class-code identity, BAR layout, ROM enable/base, subsystem IDs, interrupt routing, and capability-list linkage.
- PCIe device/link capability, control, and status state, including payload/read-request sizing, relaxed ordering, no-snoop, error reporting enables, completion timeout control, LTR, OBFF, atomic operation support, emergency power reduction, link speed/width, ASPM, clock power management, bandwidth notifications, and equalization status.
- MSI/MSI-X message routing state, table/PBA offsets, mask/pending bits, enable bits, and 64-bit message variants.
- AER state for uncorrectable and correctable error classes, masks, severities, ECRC generation/check controls, header logs, and TLP prefix logs.
- Power-management state through PMI and DPA fields, including PME support/status, D-state control, power budget data, and DPA substates.
- Security/virtualization capability fields such as ACS source validation, translation blocking, request/completion redirect, upstream forwarding, egress control, direct translated P2P, PASID enable/execution/privileged mode, and ARI forwarding/function group fields.
- Bridge/root-port window state in the BIFPLR0 prefix, including IO, memory, and prefetchable memory base/limit fields.

The masks are already shifted into register position. Consumers must either use the established field helpers or apply the mask/shift pairing consistently. The constants do not encode access type: a field may be read-only capability, read/write control, sticky status, write-one-to-clear status, reserved, or hardware-defined side-effect state.

## Dependencies

- Direct include consumer in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- Matching offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. Visible examples include `regBIF_CFG_DEV2_EPF0_0_LANE_6_MARGINING_LANE_CNTL` at `0x1411c`, `regBIF_CFG_DEV2_EPF1_0_VENDOR_ID` at `0x14400`, `regBIF_CFG_DEV2_EPF2_0_VENDOR_ID` at `0x14800`, and `regBIFPLR0_0_LINK_CAP` at `0x400019`, all with base index 5 in that offset header.
- AMDGPU register helper infrastructure supplies the token-pasting and MMIO/config-space access patterns, including `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` usages visible in `nbio_v7_7.c`.
- Correct operation depends on using the same generated ASIC database for offsets and masks. This file alone does not provide register addresses, default values, access permissions, or reset values.
- Similar NBIO/NBIF versions have corresponding generated shift/mask headers. They are useful for comparison but should not be treated as interchangeable because device/function/register namespaces and bit definitions can diverge by ASIC version.

## Risks And Invariants

- Every macro is a hardware ABI constant. A one-bit error in a shift or mask can compile cleanly while corrupting adjacent PCIe configuration fields.
- The repeated EPF1 and EPF2 blocks are structurally similar. Copy/paste or generator mistakes can be hard to detect because the names and masks look plausible across both endpoint functions.
- Lane margining definitions are index-sensitive. Lanes 6-15 share the same layout but different lane-numbered symbols; using a lane 7 mask with a lane 6 register token would be a semantic bug even if the numeric layout matches.
- Capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` define linked PCI/PCIe capability chains. Incorrect masks or offsets can break capability discovery or cause consumers to parse the wrong structure.
- AER status, mask, and severity fields have nearly identical names with different semantics. Consumers must not treat status bits, mask bits, and severity bits as interchangeable.
- Full-width masks such as `0xFFFFFFFFL` appear for BARs, MSI addresses, header logs, TLP prefix logs, and similar payload fields. They are not evidence that all bits are always writable.
- Reserved fields are explicitly named in some registers. These masks describe bit positions but do not license arbitrary writes to reserved hardware bits.
- The chunk has artificial boundaries. The first line is a carry-in mask from a register that started earlier, and the ending `BIFPLR0_0_LINK_CAP` group is incomplete inside this range.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS` comment and its shift definitions. This range only includes `LANE_5_MARGIN_PAYLOAD_STATUS_MASK` at line 61101.
- Earlier EPF0 lane margining definitions for lanes 0-5 are outside this range. A merged report should combine them with the lane 6-15 definitions here to describe the complete EPF0 margining set.
- The next chunk is needed for the rest of `BIFPLR0_0_LINK_CAP`. This range ends after `ASPM_OPTIONALITY_COMPLIANCE__SHIFT`; the `PORT_NUMBER__SHIFT` and all `BIFPLR0_0_LINK_CAP` masks continue after line 63554.
- Later BIFPLR0 capability, AER, link, lane, and extended capability fields are outside this chunk, so this report covers only the beginning of the `nbio_pcie0_bifplr0_cfgdecp` address block.
- Runtime access permissions, write-one-to-clear behavior, reset values, reserved-bit requirements, and side effects must be resolved from hardware documentation or consumer code. This generated header only supplies field positions and masks.
