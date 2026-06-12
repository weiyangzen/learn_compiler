# Chunk Research: chunk_a578527ae49e_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Line range: 26863-29353

## Scope

This chunk is part of the generated AMD NBIO 2.3 register shift/mask header. It contains preprocessor constants only: each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, types, storage definitions, or executable control flow in the chunk.

The visible range covers three main regions:

- The tail of `BIF_CFG_DEV0_EPF2` PCIe extended capabilities, starting at `BIF_CFG_DEV0_EPF2_PCIE_DPA_CNTL`.
- A full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` section for endpoint function `EPF3`.
- The start and most of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, ending just before the next `EPF0_VF1` command mask lines are complete.

## APIs And Exports

The chunk exports C preprocessor macros used by AMDGPU code to assemble, mask, and decode NBIO/PCIe config-space register fields. The naming contract is:

- `REGISTER__FIELD__SHIFT` gives the bit offset for `FIELD`.
- `REGISTER__FIELD_MASK` gives the shifted mask for `FIELD`.
- Register comments such as `//BIF_CFG_DEV0_EPF3_DEVICE_CAP` group macros but are not C declarations.
- Address-block comments identify generated register namespaces and are relevant to matching these field masks with offset/default headers.

Known direct consumers of this header in the tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

The macros are not self-sufficient register addresses. They depend on corresponding offset/default headers, including `nbio_2_3_offset.h` and `nbio_2_3_default.h`, to identify register locations and reset values.

## Register Groups

Lines 26863-27313 finish the `EPF2` PCIe capability block:

- Dynamic Power Allocation: `PCIE_DPA_CNTL` and `PCIE_DPA_SUBSTATE_PWR_ALLOC_0` through `_7`.
- Access Control Services: `PCIE_ACS_ENH_CAP_LIST`, `PCIE_ACS_CAP`, and `PCIE_ACS_CNTL`.
- PASID: `PCIE_PASID_ENH_CAP_LIST`, `PCIE_PASID_CAP`, and `PCIE_PASID_CNTL`.
- ARI: `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.
- TPH requester: `PCIE_TPH_REQR_ENH_CAP_LIST`, `PCIE_TPH_REQR_CAP`, and `PCIE_TPH_REQR_CNTL`.
- TPH steering table entries: `PCIE_TPH_ST_TABLE_0` through `_63`, each with lower and upper 8-bit entries.

Lines 27318-28636 define `EPF3` config fields. This is a broad endpoint function register map:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class, cache line, latency, header, BIST, BARs, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management and PCIe capability fields: vendor capability, PMI capability/status, SBRN, FLADJ, DBESL/DBESLD, PCIe capability list, device/link capability/control/status and their version 2 equivalents.
- Interrupt capability fields: MSI and MSI-X capability list, message control, address/data/mask/pending registers, MSI-X table and PBA.
- SATA capability and index/data fields.
- Vendor-specific extended capability fields.
- Advanced error reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- BAR, power budget, DPA, ACS, PASID, ARI, TPH requester, and TPH steering-table extended capability fields.

Lines 28640-29333 begin `EPF0_VF0`, a virtual-function config-space block:

- Standard PCI config header fields for VF0, matching the layout pattern used for `EPF3`.
- PCIe capability fields for VF0: device/link capability/control/status and capability version 2 registers.
- MSI/MSI-X capability fields.
- Vendor-specific extended capability fields.
- Advanced error reporting fields, including error status/mask/severity and TLP header/prefix logs.
- ATS and ARI extended capability fields near the end of the chunk.

Lines 29336-29353 enter the next address block, `EPF0_VF1`, and include only the beginning of VF1: vendor ID, device ID, and command-field shifts through `FAST_B2B_EN`. The matching `INT_DIS` shift and all command masks continue beyond this chunk.

## Control Flow

There is no runtime control flow. The effective flow is compile-time textual inclusion:

1. A C source includes `nbio_2_3_sh_mask.h`.
2. Callers include or otherwise know matching register offsets.
3. Register helper code combines a value with `FIELD_MASK` and `FIELD__SHIFT` to set or read bits.

The generated file order mirrors hardware register/address-block order. Cross-register "next pointer" fields in capability list macros model PCI/PCIe capability-chain data, but this header does not traverse those chains.

## State Model

The chunk does not store state. It describes hardware-visible state encoded in PCI/NBIO config registers:

- Command/status bits gate device access, bus mastering, interrupts, parity/SERR behavior, and error status.
- Device/link control and status fields represent negotiated PCIe link state, error reporting enables, payload sizes, read request sizes, link retraining, clocking, ASPM, bandwidth notifications, and FLR initiation.
- MSI/MSI-X fields describe interrupt enablement, vector counts, table/PBA locations, masks, pending state, and 64-bit message addressing.
- AER fields represent correctable/uncorrectable error latches, masks, severity policy, ECRC controls, first-error pointer, and captured TLP header/prefix logs.
- DPA/power-budget/PMI fields describe power-state, allocation, and power-management metadata.
- ACS/PASID/ARI/ATS/TPH fields describe isolation, address-translation, function-routing, and traffic-processing capabilities.

Mutating these registers from driver code would change hardware or virtual-function behavior, but this header only supplies bit constants.

## Dependencies

This chunk depends structurally on the rest of the generated register suite:

- Offset macros in the matching NBIO 2.3 offset header provide register addresses. Masks here are ambiguous without those addresses.
- Default macros in `nbio_2_3_default.h` define reset values for some registers, for example defaults exist for `smnBIF_CFG_DEV0_EPF2_PCIE_DPA_CNTL_DEFAULT` and `smnBIF_CFG_DEV0_EPF0_VF0_PCIE_ATS_CNTL_DEFAULT`.
- Shared AMDGPU register helper macros/functions outside this header normally perform read-modify-write, field extraction, and shifted-value construction.
- Other ASIC generation headers contain near-identical field names for related NBIO/NBIF versions, so users must include the header matching the active ASIC generation.

The file-level include guard appears before this chunk, so duplicate inclusion protection is handled outside the line range.

## Risks

- Because these are generated constants, any single incorrect shift or mask silently corrupts register programming at compile time. There is no type checking that `BIF_CFG_DEV0_EPF3_*` masks are used with `EPF3` offsets or that `EPF0_VF0` masks are used with VF0 offsets.
- The chunk contains repeated register layouts across `EPF2`, `EPF3`, and `EPF0_VF0`. Copy/paste or generator template defects can be hard to spot because many fields legitimately share identical masks.
- Some names preserve generated spelling, including `TPH_REQR_EXTND_TPH_REQR_SUPPORED` and `DRS_SUPPORTEDRESERVED`. Consumers must use the exact generated identifiers.
- The line range cuts through logical blocks at both ends. The first visible `EPF2` DPA block starts after preceding DPA capability/status definitions, and the final `EPF0_VF1_COMMAND` block is incomplete.
- Macros use integer literals with `L` suffix. In expression contexts that mix signed/unsigned widths, callers should rely on established register helper macros rather than ad hoc arithmetic.
- AER, ACS, ATS, PASID, ARI, and FLR-related fields can affect isolation, error containment, interrupt delivery, or address translation. Wrong masks in driver writes could cause security or stability issues in SR-IOV/virtual-function paths.

## Unresolved Cross-Chunk References

- The start of the `EPF2` DPA capability chain is before line 26863. Earlier chunks are needed to connect `DPA_CAP`, `DPA_LATENCY_INDICATOR`, and `DPA_STATUS` with the DPA control/allocation macros in this chunk.
- `EPF2` itself begins in an earlier chunk. This range only contains its late PCIe extended-capability tail.
- The `EPF3` section likely continues from address/offset definitions outside this header and may be referenced by surrounding `nbio_2_3_offset.h` rows not visible here.
- `EPF0_VF0` begins in this chunk but its relationship to the physical function and other VFs requires neighboring chunks and the offset header.
- `EPF0_VF1_COMMAND` continues after line 29353. The masks for the visible VF1 command shifts are not in this chunk, so the VF1 command register is unresolved here.
- File-level purpose and generation provenance require earlier header prologue and later closing sections, outside this line range.
