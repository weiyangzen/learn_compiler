# Chunk Research: chunk_ba5983d5303f_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 12204-14629

## Scope

This chunk is a generated AMD NBIO 6.1 ASIC register bitfield-mask header slice. It contains preprocessor constants only: no functions, structs, runtime branches, storage definitions, or executable code. The exported API surface is a dense set of `#define` names that describe field shifts and masks for PCI configuration-space registers belonging to `BIF_CFG_DEV0_EPF0` virtual functions.

The visible line range contains 2,137 macro definitions: 1,068 `__SHIFT` constants and 1,069 mask constants. The prefix distribution is:

- `BIF_CFG_DEV0_EPF0_VF9_0`: 465 definitions, starting mid-register from the previous chunk and continuing through the end of VF9 PCIe/ATS/ARI capability masks.
- `BIF_CFG_DEV0_EPF0_VF10_0`: 572 definitions, covering the full VF10 block.
- `BIF_CFG_DEV0_EPF0_VF11_0`: 572 definitions, covering the full VF11 block.
- `BIF_CFG_DEV0_EPF0_VF12_0`: 528 definitions, covering the beginning and most of VF12 through `PCIE_HDR_LOG2`.

## APIs And Exports

The chunk exports C preprocessor constants following the local generated naming scheme:

- Register field shift: `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- Register field mask: `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

For consumers, these macros provide register-field metadata used by AMDGPU/NBIO code and generated register helpers to extract or compose bitfields. The constants are not guarded per field in this slice; they rely on the enclosing header guard and include discipline outside the chunk.

Visible register families include:

- Standard PCI configuration header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCI Express capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and placeholder slot capability/control/status 2 registers.
- MSI and MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, `MSI_MASK`, 64-bit MSI data/mask/pending aliases, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific PCIe extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, and header/TLP-prefix log registers.
- ATS and ARI fields for VF9-VF11: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`. VF12 begins later capability coverage but this chunk ends before its ATS/ARI region.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is generated declaration order:

1. The chunk starts inside the VF9 PCIe capability definition with `BIF_CFG_DEV0_EPF0_VF9_0_PCIE_CAP__INT_MESSAGE_NUM_MASK`.
2. It completes the remaining VF9 PCIe capability, device, link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field constants.
3. It starts the `nbio_nbif_bif_cfg_dev0_epf0_vf10_bifcfgdecp` address block and emits a complete VF10 register-field set.
4. It starts the `nbio_nbif_bif_cfg_dev0_epf0_vf11_bifcfgdecp` address block and emits a complete VF11 register-field set.
5. It starts the `nbio_nbif_bif_cfg_dev0_epf0_vf12_bifcfgdecp` address block and emits VF12 register fields through `PCIE_HDR_LOG2`.

Ordering matters for human review and generated-header consistency, but C preprocessing does not impose runtime dependencies between these macros.

## State And Data Model

This chunk models hardware register layouts, not mutable program state. Each macro encodes one of:

- A bit offset, for example shift `0x0`, `0x4`, `0x10`, or `0x1c`.
- A bit mask, usually expressed as a hexadecimal literal with `L` suffix.

The data model is repeated per virtual function. VF10 and VF11 appear complete and structurally identical in this slice. VF9 is partial because its earlier PCI config header and beginning of `PCIE_CAP` are in the previous chunk. VF12 is partial because later AER log, ATS, and ARI definitions continue in the next chunk.

The constants reflect PCI/PCIe semantics:

- `COMMAND` and `STATUS` expose enable/status bits such as IO space, memory space, bus mastering, parity errors, capability-list presence, and interrupt status.
- `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS` cover payload/read-request sizing, error enables, FLR, relaxed ordering, no-snoop, and pending transaction bits.
- `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS` cover link speed, width, power management, retraining, link disable, clock settings, bandwidth notification, and active/training state.
- `DEVICE_CAP2` and `DEVICE_CNTL2` cover completion-timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, and TLP prefix blocking.
- MSI/MSI-X fields encode message control, address/data, masks, pending bits, table size/BIR/offset, and PBA BIR/offset.
- AER fields encode uncorrectable/correctable error status, masks, severities, ECRC capability/control, first-error pointer, multi-header recording, and header/TLP-prefix logs.

## Dependencies

The chunk has no local include dependencies and defines no symbols requiring linker support. It depends on external conventions:

- The enclosing header guard, file-level license/comments, and any surrounding generated metadata outside the chunk.
- Register address headers or offset headers that pair these `_SHIFT` and `_MASK` constants with actual register addresses. This file slice exposes masks only; it does not reveal register offsets.
- AMDGPU/NBIO helper macros elsewhere that likely combine masks and shifts to read, write, or update fields.
- Generated register naming stability. Consumers may refer to exact macro spellings, so prefix or field-name changes are source-breaking even though the values are simple constants.

## Risks

- Boundary risk: the first visible line is a mask for `VF9_0_PCIE_CAP` whose comment and shift definitions are immediately before the chunk. Any merged report must connect this line back to the prior chunk.
- Boundary risk: the chunk ends after `VF12_0_PCIE_HDR_LOG2` and before `VF12_0_PCIE_HDR_LOG3`, TLP prefix logs, ATS, and ARI fields. VF12 is not complete from this chunk alone.
- Generated duplication risk: VF10 and VF11 have near-identical layouts, and VF12 appears to follow the same pattern. Manual edits would be error-prone because a one-bit mismatch across copied VF blocks could silently corrupt register access.
- Macro naming risk: several mask names intentionally contain repeated words, such as `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register is itself named `*_MASK` and the generated field suffix adds `_MASK`. Consumers must use exact generated names rather than trying to normalize them.
- Width risk: masks use both 16-bit-looking and 32-bit-looking literals with an `L` suffix. Code that stores them in too-narrow temporary types could truncate fields such as BARs, AER status, MSI-X table offsets, or full header-log values.
- Semantic risk: write-one-to-clear, read-only, or hardware side-effect behavior is not represented by these macros. The header only states bit positions; safe access rules must come from register documentation and driver code.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of VF9 and the `VF9_0_PCIE_CAP` field shifts/masks preceding `INT_MESSAGE_NUM_MASK`, plus all earlier VF9 PCI config header definitions before `DEVICE_CAP`.
- Next chunk: needed for the remainder of VF12 after `PCIE_HDR_LOG2`, including at least `PCIE_HDR_LOG3`, TLP prefix log registers, ATS capability/control fields, and ARI capability/control fields if VF12 mirrors VF9-VF11.
- Whole-file context: needed to identify the enclosing include guard, generated source/version metadata, companion register-offset headers, and whether later VF blocks continue beyond VF12.
