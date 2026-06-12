# Chunk Research: chunk_6f7b68ce64fe_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 113145-115572

## Scope

This chunk is a generated-style AMD NBIO 2.3 register field mask header slice. It contains preprocessor constants only: no functions, structs, enums, executable code, include directives, or include-guard boundaries are visible in this range.

The range exports `#define` names for PCI configuration-space bit shifts and masks for SR-IOV virtual-function configuration blocks under `BIF_CFG_DEV0_EPF0_VF*_1_*`. The naming convention follows the usual AMD register header contract: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed bit mask. Consumers combine these field constants with matching `cfg...` register address constants from `nbio_2_3_offset.h`.

## APIs And Data Defined

The visible macro API covers the tail of virtual function 20, all of virtual functions 21 through 23, and the beginning of virtual function 24:

- `VF20`: starts mid-register at the mask entries for `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, then continues through Advanced Error Reporting status/mask/severity, correctable error status/mask, AER capability control, AER header and TLP prefix logs, ATS capability/control, and ARI capability/control.
- `VF21`, `VF22`, and `VF23`: complete repeated address blocks labeled `nbio_nbif0_bif_cfg_dev0_epf0_vf21_bifcfgdecp`, `...vf22...`, and `...vf23...`.
- `VF24`: begins a new address block at `nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp` and includes the base PCI header fields through `CAP_PTR`; later VF24 capability and error-reporting fields are outside this chunk.

For the complete VF21-VF23 blocks, each virtual function receives the same field layout:

- Standard PCI header/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers including 64-bit aliases, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific PCIe extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- ATS and ARI extended capability fields: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

The individual fields map directly to PCI/PCIe configuration bits: command enables such as I/O, memory, bus master, SERR, and interrupt disable; status bits such as capability list, interrupt status, parity/system/abort errors; PCIe device and link capabilities/control/status; interrupt-vector configuration; AER uncorrectable and correctable error bits; ECRC and header-log controls; ATS invalidate queue and ATC enable; and ARI function grouping controls.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are consumed by driver code or generated tables.

The effective consuming flow is:

1. NBIO 2.3 driver code includes `nbio_2_3_offset.h` for register addresses and `nbio_2_3_sh_mask.h` for field layout.
2. Code uses AMDGPU bitfield helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`, or equivalent mask/shift expressions, to assemble or decode register values.
3. The resulting values are read from or written to PCI configuration/register space for the relevant NBIO virtual function.

The repeated VF21-VF23 blocks imply data-driven or token-pasted access patterns are possible: the macro names are themselves part of the API, even though no access logic appears in this file.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware/configuration state:

- PCI command/status fields gate access enablement, bus mastering, interrupt disablement, and error reporting visibility for each virtual function.
- BAR, ROM, subsystem adapter, class-code, revision, header, and BIST fields describe PCI function identity and resource layout.
- PCIe capability fields describe and control device/link properties, including payload/read-request sizes, error enables, relaxed ordering/no-snoop behavior, link speed/width, retraining, ASPM-related fields, and second-generation PCIe capability/control/status fields.
- MSI and MSI-X fields describe interrupt capability, vector enablement, table/PBA location, and message address/data/mask/pending state.
- AER fields describe uncorrectable/correctable error status, masks, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- ATS and ARI fields describe address translation support/control and alternative routing-ID interpretation controls.

Because this is macro data, local memory safety is not the issue. Incorrect constants would instead misprogram or misdecode hardware configuration fields in consumers.

## Dependencies

- The matching address definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk only provides shifts and masks.
- Direct NBIO 2.3 include users found in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`, each including both the offset and mask headers. Display resource files include the NBIO 2.3 offset header as well.
- Common AMDGPU field helpers defined outside this file depend on exact macro spellings of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Hardware semantics come from the NBIO/PCIe register specification. This generated header is a hardware contract for NBIO 2.3 and should stay synchronized with the corresponding offset header and any generated register database.

## Risks And Invariants

- Numeric fidelity is the key invariant. A single wrong shift or mask can silently target the wrong bit in PCIe configuration space.
- Macro names are API surface. Renaming a register or field macro can break token-pasting helper use even if the numeric value remains correct.
- VF21, VF22, and VF23 are repeated layouts and should remain structurally identical except for the virtual-function number embedded in the macro prefix.
- The chunk begins mid-definition group for VF20 and ends mid-address-block for VF24. Completeness checks limited to this range will falsely report missing fields unless adjacent chunks are considered.
- Some register fields are full-width `0xFFFFFFFFL` payloads, such as BARs, message addresses, AER header logs, TLP prefix logs, and vendor scratch registers. Consumers must not assume all macros describe narrow bitfields.
- Some MSI 32-bit and 64-bit register names intentionally share adjacent/overlapping address-space concepts in the matching offset header; field constants should be interpreted with the selected MSI capability mode.
- Manual edits to this generated-style header risk diverging from authoritative ASIC register data and from parallel VF blocks elsewhere in the same file.

## Unresolved Cross-Chunk References

- Lines before 113145 contain the start of the `BIF_CFG_DEV0_EPF0_VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` block, including its comment and shift macros. This chunk starts at the remaining mask entries for that register.
- Earlier lines also contain the VF20 base PCI, PCIe, MSI/MSI-X, and vendor-specific capability blocks; only the VF20 AER/ATS/ARI tail is visible here.
- Lines after 115572 continue the VF24 block beginning with `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, `MAX_LATENCY`, PCIe capabilities, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI fields.
- The file-level include guard, earlier VF blocks, later VF blocks, and closing `#endif` are outside this chunk.
- Absolute register addresses, base-index metadata, and any register-access functions are outside this header. They must be resolved through `nbio_2_3_offset.h` and NBIO/AMDGPU implementation files.
