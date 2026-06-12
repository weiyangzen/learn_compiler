# Chunk Research: chunk_b5f4f645fd2f_0040

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 96088-98566

## Scope

This chunk is a generated-style AMD NBIO 2.3 register shift/mask header segment. It contains only C preprocessor constants for bit shifts and bit masks; it defines no functions, structs, enums, storage, or executable logic.

The range begins mid-register with the mask for `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`, completes the visible EPF1 UVD schedule doublewords `DW4` through `DW8`, then covers a full `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block. It then starts `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and proceeds through `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27`, ending before that table register's upper-entry mask.

Major visible areas:

- EPF1 GPU IOV vendor-specific UVD scheduler payload doubleword masks.
- Complete EPF2 PCI/PCIe configuration-space field masks, from vendor/device ID through TPH steering tag table entries `0` through `63`.
- EPF3 PCI/PCIe configuration-space field masks matching the same layout through TPH steering tag table entry `27`, but ending mid-register.

## APIs And Macro Surface

The public surface is macro-only. Each register field is exposed through the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with matching NBIO 2.3 register offsets or addresses, likely from sibling generated headers such as `nbio_2_3_offset.h`, and with AMDGPU bitfield helpers or direct shift/mask operations.

Visible macro families include:

- `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW[3-8]`: full 32-bit vendor-specific payload words for a GPU IOV UVD scheduler capability/header area.
- `BIF_CFG_DEV0_EPF[2-3]_1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class-code, revision, cache-line, latency, header, BIST, BAR, ROM, subsystem ID, capability pointer, and interrupt-line/pin fields: conventional PCI configuration header fields.
- `BIF_CFG_DEV0_EPF[2-3]_1_PMI_*`: PCI power management capability list, PM capability bits, current power state, PME enable/status, data select/scale, bus power enable, and PMI data fields.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_*`: PCIe capability list, device/link capability, control, and status fields, including payload size, read request size, FLR, link speed/width, ASPM/power management, link retrain, link bandwidth notifications, link status, completion timeout, LTR, OBFF, 10-bit tag, emergency power reduction, and equalization status.
- `BIF_CFG_DEV0_EPF[2-3]_1_MSI*` and `MSIX*`: MSI/MSI-X capability, enable, table size, table/PBA BAR indicator and offsets, MSI message address/data, per-vector masks, and pending bits.
- `BIF_CFG_DEV0_EPF[2-3]_1_SATA_*`: SATA capability and index/data-pair fields, including BAR location/offset and IDP index/data.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_VENDOR_SPECIFIC*`: vendor-specific enhanced capability list/header and scratch words.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_HDR_LOG*`, and `PCIE_TLP_PREFIX_LOG*`: PCIe Advanced Error Reporting capability, uncorrectable/correctable error status, masks, severity controls, first error pointer, ECRC controls, and header/TLP-prefix logging.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_BAR*`: Resizable BAR-style enhanced capability fields, including supported BAR sizes, selected BAR index, total BAR count, and active BAR size.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_PWR_BUDGET_*` and `PCIE_DPA_*`: power budget data selection/reporting plus dynamic power allocation capability, status, control, latency indicators, and substate power-allocation bytes.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_ACS_*`, `PASID_*`, `ARI_*`, and `TPH_*`: Access Control Services, PASID, Alternative Routing-ID Interpretation, and TPH requester capability/control fields, including TPH steering tag table entries.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow belongs to external code that reads or writes PCI configuration-space registers using these constants.

Implied programming flows include:

- PCI enumeration and enablement: external code can decode vendor/device identity, class codes, BARs, command bits such as memory space and bus mastering, interrupt wiring, and capability-list pointers.
- PCIe link and device setup: device/link capability registers describe supported payload size, link speed/width, latency, ASPM, FLR, LTR, OBFF, 10-bit tags, DRS, equalization, and related features; control registers expose knobs for enabling or requesting some of those features.
- Power management: PMI, power budget, and DPA fields allow consumers to inspect or program power states, PME behavior, power budgeting records, dynamic power substates, latency indicators, and substate allocation values.
- Interrupt setup: MSI and MSI-X fields support discovery and programming of MSI/MSI-X enablement, message address/data, table/PBA locations, masks, and pending state.
- Error handling: AER status/mask/severity fields allow consumers to classify uncorrectable and correctable PCIe errors, enable or mask reporting, inspect first-error/ECRC capability/control state, and read captured packet header or TLP-prefix logs.
- Virtualization/isolation features: ACS, PASID, ARI, TPH, and vendor-specific GPU IOV fields imply external flows for function routing, address space identifiers, peer-to-peer isolation, traffic hints, and AMD-specific virtualization scheduling data.

## State Represented

The chunk models bit-level state for PCIe endpoint functions under NBIF device 0:

- EPF identity and configuration header state: IDs, command/status bits, revision/class information, header type, BIST, BARs, ROM base, subsystem IDs, capability pointers, and interrupt-line metadata.
- Capability-list state: standard and extended capability IDs, versions, and next-pointer fields for PMI, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and TPH capabilities.
- Link/device operational state: payload and request sizes, relaxed ordering, no-snoop, extended tags, FLR request, link disable/retrain, common clock, link bandwidth notification, current speed/width, link training, data-link active, and Gen3-style equalization flags.
- Error-reporting state: AER uncorrectable/correctable status bits, matching masks, uncorrectable severity bits, ECRC generate/check controls, multi-header recording, first error pointer, header logs, and TLP prefix logs.
- Interrupt state: MSI and MSI-X enable/control bits, message payloads, vector masks, pending bits, MSI-X table/PBA offsets, and function mask state.
- Power and performance state: PM power state and PME fields, power budget data entries, DPA substate capabilities/control/status, per-substate power allocation, PASID enablement, ARI controls, ACS isolation controls, and TPH requester controls plus steering tag table contents.
- Vendor-specific state: AMD-specific EPF1 UVD scheduler doublewords and EPF2/EPF3 vendor scratch/header fields whose detailed semantics are not described by the macro names alone.

## Dependencies

This header segment depends on the broader generated AMD register-header set:

- Matching NBIO 2.3 offset/address definitions are required to map these shift/mask constants to real MMIO or configuration-space addresses.
- AMDGPU register-access helpers or PCI config access paths must supply the actual read/modify/write mechanics and correct access widths.
- Field semantics are derived from PCI/PCIe specifications and AMD NBIO generator inputs; this file only encodes bit positions.
- Adjacent chunks are required to complete the EPF1 register that starts before this range and the EPF3 TPH table register that continues after this range.

No local include, function, type, or global-data dependency is introduced by this chunk itself.

## Risks

- The chunk starts at line 96088 with only the mask for `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`; its comment and shift define are in the previous chunk. Treating this range in isolation makes that register look incomplete.
- The chunk ends at line 98566 with `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27__TPH_ST_LOWER_ENTRY_MASK`; the corresponding upper-entry mask is on the next line outside the requested range. The EPF3 TPH table set also continues past table `27`.
- EPF2 and EPF3 blocks are mechanically duplicated. A generator or copy/paste mismatch between function numbers would compile cleanly but could misdescribe one endpoint function's PCIe configuration layout.
- Several macro names contain fields ending in `MASK`, so generated mask macros include doubled suffixes such as `...__DLP_ERR_MASK_MASK`. Consumers must use the full generated name rather than assuming a normalized semantic name.
- The header cannot indicate read-only, write-one-to-clear, self-clearing, side-effect, or reserved-bit write behavior. Names like `*_STATUS`, `*_PENDING`, `*_INITIATE_FLR`, and AER status fields require confirmation from the PCIe/AMD register semantics before writes.
- Many fields represent multi-bit enumerations or encoded values, including link speeds, link widths, ASPM states, payload/request sizes, PME support, DPA substates, TPH modes, PASID width, ARI next function number, and BAR sizes. This chunk provides placement, not legal values or policy.
- Full-width `0xFFFFFFFFL` masks are used for BARs, logs, scratch, MSI mask/pending, TLP prefix logs, and vendor-specific payloads. External code must avoid blind writes to fields whose hardware behavior may include reserved or side-effect bits.
- The `L` suffix and mixed 8/16/32-bit mask shapes require consumers to use types and access widths that match the target register; sign or truncation mistakes are possible if these are passed through narrower intermediates.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3` and to identify the preceding EPF1 vendor-specific GPUIOV UVD scheduler header context.
- Previous chunk: needed to determine the full EPF1 function layout before the UVD scheduler doublewords visible here.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27` with its upper-entry mask and to continue EPF3 TPH table entries after `27`.
- Next chunk: needed to verify whether EPF3 continues to table `63` and then to subsequent EPF3/EPF4 blocks using the same generated pattern.
- External consumers: needed to determine which fields are actually used by AMDGPU NBIO, SR-IOV/GPU IOV, PCIe power-management, MSI/MSI-X, AER, ACS/PASID/ARI, and TPH setup paths, and which are purely generated but unused.
