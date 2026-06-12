# Chunk Research: chunk_5f20c1401575_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 53641-56083

## Scope

This chunk is a generated C preprocessor section from the NBIO 7.2.0 shift/mask register header. It contains only `#define` constants and register block comments; there are no functions, structs, enums, include directives, or executable statements.

The visible range starts mid-register with the last mask for `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL`, then covers a large `BIF_CFG_DEV0_EPF1_0` PCIe capability and GPU IOV vendor-specific region. At line 55552 it switches to `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, starting the `BIF_CFG_DEV0_EPF2_0` PCI configuration function block. It ends at the complete `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` field group.

The chunk contains 2,093 macro definitions: 1,046 `__SHIFT` constants and 1,047 `_MASK` constants. Of those, 1,627 definitions are for `BIF_CFG_DEV0_EPF1_0` and 466 are for `BIF_CFG_DEV0_EPF2_0`. The extra mask count is explained by the first line, which belongs to a register group whose shifts and earlier masks are in the preceding chunk.

## APIs And Data Defined

The public surface is a generated macro API for register bitfield extraction and construction. Fields are represented as paired constants named like:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`

Major EPF1 families visible here include:

- PCIe virtual-channel and resource controls: `PCIE_PORT_VC_STATUS`, `PCIE_VC0_RESOURCE_*`, and `PCIE_VC1_RESOURCE_*`.
- PCIe extended capabilities: device serial number, advanced error reporting, resizable BAR, power budget, dynamic power allocation, secondary PCIe, ACS, ATS, page request/PRI, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16 GT/s PHY, margining, VF resizable BAR, and GPUIOV vendor-specific capability headers.
- AER registers: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- Per-lane link controls and diagnostics: lane 0-15 equalization controls, lane error status, 16 GT/s equalization status and per-lane controls, margining port capability/status, and lane 0-15 margining control/status registers.
- Virtualization and isolation: ACS controls, ATS enable/STU, PRI page-request controls/status/capacity/allocation, PASID capabilities/control, multicast receive/block controls, ARI forwarding/groups, and SR-IOV capability/control/status/VF enumeration/VF BAR fields.
- GPU IOV vendor-specific fields: GPUIOV enhanced capability and VSEC header, SR-IOV shadow, interrupt enable/status bits for GFX/UVD/UVD1/VCE/HVVM mailbox events, soft PF FLR, HVVM mailbox DW0-DW2, context and framebuffer accounting, scheduler offsets, region metadata, P2P-over-XGMI enablement, VF0-VF30 framebuffer size/offset pairs, and UVDSCH/VCESCH/GFXSCH/UVD1SCH full-DWORD scheduler payload fields.

The EPF2 portion defines a standard PCI/PCIe function configuration surface:

- Identity and PCI header fields: vendor/device IDs, command/status, revision and class bytes, cache line, latency, header type, BIST, BAR1-BAR6, CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, and adapter ID write view.
- Power-management and PCIe capability fields: PMI capability list, power-management capability/status/control, SBRN, FLADJ, DBESL/DBESLD, PCIe capability header, device capability/control/status, link capability/control/status, device capability 2/control 2/status 2, link capability 2/control 2/status 2.
- Interrupt capability fields: MSI list/control/message address/data/mask/pending variants, MSI-X list/control/table/PBA, and the EPF2 vendor-specific enhanced capability list.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated register-map order: field groups are introduced by `//<REGISTER>` comments, followed by shift macros and mask macros.

At runtime, consuming code normally combines this header with `nbio_7_2_0_offset.h`. A register access helper reads a register, uses a `_MASK` constant to clear or test a field, uses the matching `__SHIFT` constant to place or extract values, and writes the result through NBIO/PCIe MMIO accessors. Branches, polling, interrupt acknowledgement, posted-write handling, and sequencing are all in consumers, not in this header.

## State And Data Effects

The header itself has no mutable state and performs no I/O. Its constants describe hardware state that other code may read or mutate.

Visible state categories include:

- PCIe error state: AER correctable/uncorrectable status, masks, severity, first-error pointer, ECRC controls, header log registers, and TLP prefix logs.
- Link training and diagnostics: VC arbitration status, VC resource enablement, link equalization, 16 GT/s training state, lane error bits, per-lane equalization controls, and margining controls/status.
- Power and latency metadata: power budget data/select/capability, DPA capability/status/control/substate allocations, LTR max snoop/no-snoop latency values and scales, and EPF2 power-management state.
- Address translation and isolation: ACS, ATS, PRI/page request, PASID, multicast blocking, ARI, SR-IOV, and P2P-over-XGMI controls.
- Virtualization state: SR-IOV VF enable/count/stride/device/BAR fields, GPUIOV VF framebuffer allocation, GPUIOV context location/offset, mailbox transmit/receive valid/ack bits for VF0-VF30 and PF, and engine-specific scheduler payload registers.
- Interrupt state: GPUIOV interrupt enable/status bits, EPF2 MSI/MSI-X enablement, message address/data, per-vector mask/pending fields, MSI-X table metadata, and PBA metadata.

Masks use hexadecimal literals with an `L` suffix and cover 8-bit, 16-bit, and 32-bit fields. Several payload-like fields intentionally have full-width `0xFFFFFFFFL` masks and shift `0x0`.

## Dependencies

The direct C source include user visible in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`, which includes both `nbio/nbio_7_2_0_offset.h` and this shift/mask header. Display resource files under `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/` and `dcn31/` include the matching offset header but not this shift/mask header directly.

The companion address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. For this chunk, that file supplies register names such as `regBIF_CFG_DEV0_EPF1_0_PCIE_SRIOV_CONTROL`, `regBIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, and the EPF2 PCIe/MSI/MSI-X register offsets, while this file supplies bit positions and masks.

Runtime dependencies are the AMDGPU/NBIO register-access and field helpers used by consumers, such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `SOC15_REG_OFFSET`. The generated macro names must remain compatible with those token-pasting conventions.

Sibling generated NBIO headers for other IP revisions may expose similar names, but the bit positions and register availability are ASIC-specific. This chunk is the NBIO 7.2.0 field contract.

## Risks And Invariants

- Macro name fidelity is critical. Token-pasting field helpers depend on exact register and field names, including generated double-underscore structure.
- Shift/mask pairs must remain mathematically consistent. Single-bit masks should correspond to `1 << SHIFT`; multi-bit masks must start at the shift bit and preserve the expected width.
- The first visible line is only `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL__VC_ARB_SELECT_MASK`; its matching shift and any earlier fields are outside this chunk.
- Generated field names can naturally end in repeated `MASK`, such as MSI mask fields or AER mask registers. These identifiers are not automatically duplicates or errors.
- AER status/mask/severity groups have parallel layouts. Copying a value between them can look plausible while changing behavior for error reporting or masking.
- ACS, ATS, PRI, PASID, ARI, SR-IOV, and P2P-over-XGMI fields affect isolation, translation, and virtualization behavior. Incorrect constants can compile successfully while weakening VF isolation or breaking VF provisioning.
- GPUIOV mailbox and interrupt fields are sensitive PF/VF coordination surfaces. Wrong enable/status or valid/ack bit definitions can lose mailbox messages, spuriously acknowledge events, or mis-handle engine hang/FLR notifications.
- Repeated lane and VF groups must preserve instance numbering. Lane 0-15 equalization/margining fields, VF0-VF30 framebuffer fields, and VF0-VF30 mailbox valid/ack bits are regular but not interchangeable.
- Full-register payload masks, including header logs, TLP prefix logs, scheduler DWORDs, MC vectors, BARs, and MSI pending/mask registers, should not be narrowed by generic field-width assumptions.
- EPF2 fields are a separate function/configuration block. Consumers must not apply EPF1 GPUIOV or SR-IOV assumptions to EPF2 simply because adjacent register families appear in the same generated header.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL`; this chunk only includes the final `VC_ARB_SELECT_MASK` line for that register.
- The following chunk starts after `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` and is needed for the rest of EPF2 vendor-specific/extended capability definitions.
- Register offsets, base indices, and address blocks are outside this file and require `nbio_7_2_0_offset.h`.
- Reset/default values are not present here and would require a defaults header or the upstream ASIC register database.
- Access semantics such as write-one-to-clear status bits, read-only capability bits, posted-write flushing, locking, reset ordering, and interrupt acknowledgement rules cannot be proven from this data-only header.
- The generator source for this register map is not present in the chunk, so reserved gaps, duplicated field layouts, and ASIC-version deltas remain external context.
