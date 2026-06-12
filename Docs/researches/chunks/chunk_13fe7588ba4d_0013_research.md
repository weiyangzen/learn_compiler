# Chunk Research: chunk_13fe7588ba4d_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 29479-31909

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains C preprocessor constants only: no functions, types, storage objects, inline helpers, or runtime control flow. The constants describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for PCI configuration-space registers exposed through the NBIF/BIF configuration decode path for virtual functions under `BIF_CFG_DEV0_EPF0`.

The visible range covers the tail of `VF4_1`, complete repeated blocks for `VF5_1` and `VF6_1`, most of `VF7_1`, and ends partway through the VF7 ATS control register.

## APIs And Constants

The exported API surface is a large set of macros named:

`BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT`
`BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`

where `<N>` is mainly `4`, `5`, `6`, or `7` in this chunk. Consumers use these macros with the companion register-address header to extract, construct, or update register fields by shifting and masking values.

Major register groups visible here:

- PCI command/status and header identity for VF5, VF6, and VF7: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCI Express capability registers for VF4 through VF7: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and slot capability/control/status placeholders.
- MSI/MSI-X registers for VF4 through VF7: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data registers, mask and pending registers including 64-bit forms, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific enhanced capability registers: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting registers: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs `PCIE_HDR_LOG0..3`, and TLP prefix logs `PCIE_TLP_PREFIX_LOG0..3`.
- Address Translation Services and Alternative Routing-ID Interpretation enhanced capabilities: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`. VF7 ATS definitions continue beyond the end of the chunk.

Representative field families include PCIe error enables/status bits, payload and read-request sizing, link speed/width and training state, completion timeout and LTR/OBFF controls, MSI/MSI-X table layout fields, AER uncorrectable/correctable error status/mask/severity bits, ECRC controls, ATS invalidation and ATC enable bits, and ARI forwarding/group/function-number fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative: each comment names a register, followed by the associated `__SHIFT` macros and matching `_MASK` macros for its fields.

The generated structure is highly regular:

- Register comments delimit logical groups.
- Shift constants precede mask constants for the same register.
- The same register layout repeats across adjacent virtual functions.
- VF address block comments introduce complete per-VF regions, for example `nbio_nbif_bif_cfg_dev0_epf0_vf5_bifcfgdecp`, `vf6_bifcfgdecp`, and `vf7_bifcfgdecp`.

## State Model

The macros model hardware state in PCI configuration registers, but they do not store state themselves. Runtime state is held in NBIO/NBIF PCIe configuration hardware for each virtual function. Driver code can use these constants to:

- Read status and capability fields from PCIe config-space registers.
- Compose writes to control registers such as `COMMAND`, `DEVICE_CNTL`, `LINK_CNTL`, `DEVICE_CNTL2`, MSI/MSI-X control registers, AER masks/severity controls, ATS control, and ARI control.
- Decode latched status/log registers such as AER status, header logs, TLP prefix logs, link status, device status, and MSI pending bits.

Because the same bit layouts are repeated per VF, changes to one VF macro family are expected to be mirrored in the corresponding VF families unless the hardware specification intentionally diverges.

## Dependencies

This header depends only on the C preprocessor. It is not self-sufficient for register access: consumers also need register offset/address definitions, usually from adjacent AMDGPU ASIC register headers, and access helpers that know whether a register is MMIO, indirect, or PCI config-space backed.

External semantic dependencies are the PCI/PCIe specifications and AMD NBIO 6.1 register definitions. Many field names map directly to standard PCIe concepts: device/link capabilities, MSI/MSI-X capabilities, Advanced Error Reporting, ATS, ARI, completion timeout, LTR, OBFF, ECRC, TLP header logs, and TLP prefix logs.

The macros are likely included transitively by AMDGPU NBIO, PCIe, SR-IOV, reset, error handling, and interrupt setup code. This chunk does not reveal those call sites.

## Risks And Edge Cases

- Boundary risk: line 29479 starts inside `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CAP`; earlier shift definitions for the same register are outside this chunk. Any per-register analysis of VF4 `DEVICE_CAP` must merge with the previous chunk.
- Boundary risk: line 31909 ends inside `BIF_CFG_DEV0_EPF0_VF7_1_PCIE_ATS_CNTL`; remaining mask or subsequent ATS/ARI definitions for VF7 are outside this chunk. Consumers relying on full VF7 ATS/ARI coverage need the next chunk.
- Copy/paste or generation drift would be high impact because the same PCIe layout repeats across VF4, VF5, VF6, and VF7. A wrong shift/mask value can silently corrupt field extraction or writes.
- Several masks occupy 16-bit PCI config registers while others occupy 32-bit enhanced capability registers. Consumers must use access widths consistent with the underlying register, not merely the C literal type.
- Macros use `L` suffixes and raw hexadecimal constants. On normal kernel targets this is expected, but generated constants should still be treated as unsigned bitfields by consumers to avoid sign or promotion surprises around high-bit masks such as `0xFFFFFFFFL` and `0xFF000000L`.
- Write-sensitive fields are present, including FLR initiation, link disable/retrain, error masks/severities, MSI/MSI-X enables/masks, ATS `ATC_ENABLE`, and ARI controls. Incorrect use can affect virtual-function availability, interrupt delivery, link behavior, or error reporting.
- Read/clear semantics for AER status and log fields are not described by this header. Driver code must rely on hardware documentation and existing register access helpers for correct clearing and ordering.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of VF4 `DEVICE_CAP`, the VF4 address block introduction, and earlier VF4 standard PCI header/capability definitions.
- Next chunk: needed for the rest of VF7 `PCIE_ATS_CNTL`, likely the remaining VF7 ATS/ARI fields, and whatever VF8 or later blocks follow.
- Companion address headers: required to pair these shift/mask macros with actual register offsets for each `BIF_CFG_DEV0_EPF0_VF<N>_1_*` register.
- Consumer code: not visible here, so actual runtime paths for SR-IOV VF setup, PCIe capability programming, MSI/MSI-X setup, AER handling, ATS/ARI enablement, and reset/link management remain unresolved.
