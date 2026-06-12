# Chunk Research: chunk_8179f024d232_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 43941-46373

## Scope

This chunk is a data-only slice of the generated NBIO 2.3 shift/mask header. It defines C preprocessor constants for PCI/PCIe configuration-space register bitfield shifts and masks under the `BIF_CFG_DEV0_EPF0_VF*` namespace. There are no functions, structs, enums, includes, conditionals, or executable statements in this range.

The range contains 2,146 visible `#define` lines. It starts in the tail of the `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_*` capability definitions, then contains complete-looking address-blocks for virtual functions `VF22`, `VF23`, and `VF24`, and ends partway through the `VF25` address-block. The visible address-block comments are:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf22_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf25_bifcfgdecp`

The visible register-comment counts are one register tail for `VF21`, 79 registers each for `VF22`, `VF23`, and `VF24`, and 37 registers for the beginning of `VF25`.

## APIs And Data Defined

The public API surface is the macro namespace itself. Each field is exposed as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, the low-bit position of the field
- `<REGISTER>__<FIELD>_MASK`, the mask for the field within the register value

The only `VF21` material in this chunk is the end of the ARI capability area. It defines `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_CNTL` fields for `ARI_MFVC_FUNC_GROUPS_EN`, `ARI_ACS_FUNC_GROUPS_EN`, and `ARI_FUNCTION_GROUP`; the preceding `VF21_PCIE_ARI_CAP` masks are also visible at the first lines, but the `ARI_CAP` comment and shifts begin outside this chunk.

For `VF22`, `VF23`, and `VF24`, the chunk repeats the same generated PCI configuration and PCIe capability layout with only the VF number changed in each macro name. The repeated layout includes:

- PCI header identity and class fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- BAR and legacy configuration fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, address/data/mask/pending registers including 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific and advanced error-reporting fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, `PCIE_VENDOR_SPECIFIC2`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable error status/mask/severity, correctable error status/mask, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- ATS and ARI extended capability fields: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

The beginning of `VF25` repeats the same layout from `VENDOR_ID` through `DEVICE_STATUS2`. The requested range ends immediately after `BIF_CFG_DEV0_EPF0_VF25_DEVICE_STATUS2__RESERVED_MASK`, before the rest of the `VF25` capability and interrupt/error/ATS/ARI registers appear.

Field families are standard PCI/PCIe bit layouts. Examples include command enables (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, `INT_DIS`), status bits (`INT_STATUS`, target/master abort flags, parity/system-error flags), device-control fields (`MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `INITIATE_FLR`), link capability/control/status fields (`LINK_SPEED`, `LINK_WIDTH`, `RETRAIN_LINK`, `DL_ACTIVE`), MSI/MSI-X address/table/PBA fields, AER status/mask/severity bits, and ATS/ARI controls.

## Control Flow

There is no runtime control flow in this chunk. The header is a generated compile-time bitfield map.

The expected consuming flow is:

1. AMDGPU/NBIO code includes this shift/mask header together with the matching register offset header.
2. Register access helpers or direct bit manipulation code use the `__SHIFT` and `_MASK` macros to encode field values before writes or decode field values after reads.
3. PCIe configuration, SR-IOV virtual-function setup, interrupt setup, AER handling, ATS setup, and ARI handling code operate on hardware registers using these constants.

Bad values in this chunk would affect control flow indirectly. For example, a wrong `COMMAND__BUS_MASTER_EN_MASK`, `DEVICE_CNTL__INITIATE_FLR_MASK`, `LINK_STATUS__DL_ACTIVE_MASK`, MSI/MSI-X mask, or AER status bit could cause downstream driver code to make the wrong branch or write the wrong hardware bit even though no C branch appears in this header.

## State And Data Effects

The chunk itself has no mutable state, performs no I/O, and allocates no data. Its constants describe hardware state layout for virtual-function PCI configuration spaces.

Hardware state represented by the visible fields includes:

- identity, class, revision, cache/latency, header, BIST, BAR, ROM, subsystem, and interrupt-line/pin fields for `VF22` through the visible part of `VF25`;
- PCI command/status control bits that enable I/O, memory, bus mastering, SERR, and interrupt disable behavior;
- PCIe capability state for payload size, read request size, error reporting enables, FLR, link capabilities, link controls, current link status, link equalization/status2 fields, and newer device capability/control fields such as ARI forwarding, atomic ops, IDO, LTR, OBFF, ten-bit tags, and end-to-end TLP prefix blocking;
- MSI and MSI-X capability state for message control, message addresses/data, per-vector masking, pending bits, table offset/BIR, and PBA offset/BIR;
- PCIe vendor-specific and AER state, including uncorrectable/correctable error status, masks, severity selection, first-error pointer, ECRC controls, multiple-header recording, header logs, and TLP prefix logs;
- ATS and ARI extended capability state, including invalidation queue depth, STU, enable bits, function group capabilities, next function number, and ARI function group control.

Reserved fields, including `DEVICE_STATUS2__RESERVED`, are part of the ABI-like register contract. Consumers should preserve reserved bits in read-modify-write sequences unless the hardware programming guide explicitly says otherwise.

## Dependencies

- This file supplies bit layout only. Register addresses are expected from the matching NBIO 2.3 offset header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`.
- Consumers depend on AMDGPU register access conventions that combine register names with generated `__SHIFT` and `_MASK` suffixes.
- The macro namespace depends on SR-IOV virtual-function naming: `BIF_CFG_DEV0_EPF0_VF21`, `VF22`, `VF23`, `VF24`, and `VF25`. Code that computes VF register names mechanically must keep the VF instance number aligned with the matching offset macros.
- The visible address-block names indicate NBIF0 BIF configuration decode paths. Correct use likely also depends on the matching NBIO/NBIF indexed configuration access path, not only on these masks.
- PCIe capability-list fields (`CAP_ID`, `NEXT_PTR`, enhanced capability `CAP_ID/CAP_VER/NEXT_PTR`) depend on the hardware capability chain being consistent with the corresponding offsets and capability headers.
- AER, ATS, ARI, MSI, and MSI-X semantics come from the PCIe specification and AMD hardware integration; this generated header does not document ordering, side effects, or write-1-to-clear behavior.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. A single mask or shift typo can compile cleanly while causing incorrect PCI configuration, interrupt setup, error handling, or VF reset behavior.
- The repeated `VF22`/`VF23`/`VF24` layouts are intentionally near-identical. Refactoring, deduplicating, or normalizing names would break the macro API because the VF-specific register names are the contract consumed by driver code.
- The range starts mid-definition family. The `VF21_PCIE_ARI_CAP` context begins before line 43941, so this chunk alone cannot validate the complete `VF21` ARI capability block.
- The range ends after `VF25_DEVICE_STATUS2`, not after a complete `VF25` address-block. A chunk-local parser must not conclude that `VF25` lacks `LINK_CAP2`, MSI/MSI-X, AER, ATS, or ARI definitions.
- Some masks are full-width or high-bit values with an `L` suffix, such as BAR/header-log masks and AER masks. Downstream code must avoid unintended signed narrowing or type-size assumptions when combining these constants.
- Fields with similar names across capability versions can have different widths and positions. For example, base PCI status bits, PCIe device status, `DEVICE_STATUS2`, and AER error status are separate registers and must not be mixed.
- Several fields control or report high-impact PCIe behavior: `INITIATE_FLR`, MSI/MSI-X enable/mask bits, AER status/mask/severity bits, ATS enable/STU fields, and ARI forwarding/function-group fields. Incorrect writes can change VF availability, interrupt delivery, error reporting, or address-translation behavior.
- Reserved fields are explicitly present. Treating reserved masks as writable scratch bits risks future hardware incompatibility or undefined register behavior.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of the `VF21` ARI capability definitions, including the full `PCIE_ARI_ENH_CAP_LIST` and the beginning of `PCIE_ARI_CAP`. This chunk only contains the tail of `VF21_PCIE_ARI_CAP` and all of `VF21_PCIE_ARI_CNTL`.
- The following chunk is needed to complete the `VF25` address-block. Based on the complete `VF22`-`VF24` pattern, the missing `VF25` continuation should include `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI registers.
- Register offsets and address calculation are outside this shift/mask slice and must be resolved from the matching generated offset header.
- Actual callers are outside this chunk, so access ordering, locking, read-modify-write policy, write-1-to-clear handling, and reserved-bit preservation cannot be confirmed from this range alone.
- The generator or hardware register database that produced this file is not visible in this chunk, so instance counts, capability ordering, and field-width authority remain external to the local text.
