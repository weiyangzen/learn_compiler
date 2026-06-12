# Chunk Research: chunk_180bd1d23be7_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 9843-12291

## Scope

This chunk is part of a generated AMD NBIO 7.11.0 shift/mask header. It contains C preprocessor constants only: there are no functions, structs, inline helpers, branches, loops, or runtime side effects in this line range.

The visible API surface is the register-field macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

Within the requested lines there are 2,138 `#define` macros covering 309 visible register names. They are split between 1,418 `BIF_CFG_DEV2_EPF0_*` macros and 720 `BIF_CFG_DEV0_EPF4_*` macros. The line range starts mid-register with the mask half of `BIF_CFG_DEV2_EPF0_HEADER` and ends after `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CAP`; the following `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CNTL` register starts on the next line outside this chunk.

## Major Register Groups

### DEV2 EPF0 PCI configuration continuation, lines 9843-10290

The chunk begins with the remaining masks for `BIF_CFG_DEV2_EPF0_HEADER`, then covers a conventional PCI/PCIe endpoint function configuration layout for `DEV2_EPF0`:

- Base PCI identity and resource fields: `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- Vendor and power-management capability fields: `VENDOR_CAP_LIST`, `ADAPTER_ID_W`, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability and link/device control fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, address/data/mask/pending registers for 32-bit and 64-bit MSI layouts, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- SATA-style capability and indirect data port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and `SATA_IDP_DATA`.

These macros expose bit positions for common PCI command/status flags, payload and request sizes, error reporting enables, link speed/width, ASPM, link training state, slot/electromechanical fields, atomic operations, TPH/LTR/OBFF, MSI vector layout, and MSI-X table/PBA descriptors.

### DEV2 EPF0 extended capabilities, lines 10319-11472

The `DEV2_EPF0` section continues into extended PCIe capability blocks:

- Vendor-specific extended capability: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, and two scratch registers.
- Virtual-channel capability and resource controls: `PCIE_VC_ENH_CAP_LIST`, port VC capability/control/status, and VC0/VC1 resource capability/control/status.
- Advanced Error Reporting: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability control, header logs, and TLP prefix logs.
- BAR enhanced capability: `PCIE_BAR_ENH_CAP_LIST` plus `PCIE_BAR1_CAP/CNTL` through `PCIE_BAR6_CAP/CNTL`.
- Power and dynamic power allocation: `PCIE_PWR_BUDGET_ENH_CAP_LIST`, power-budget select/data/capability fields, `PCIE_DPA_ENH_CAP_LIST`, `DPA_CAP`, latency indicator, status, control, and substate power allocation registers 0 through 7.
- Secondary PCIe capability and lane equalization: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`.
- Isolation and address-space features: ACS capability/control, PASID capability/control, LTR capability, ARI capability/control, and Data Link Feature capability/status.
- 16 GT/s physical-layer capability: `PCIE_PHY_16GT_ENH_CAP_LIST`, `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, parity mismatch status registers, and lane 0 through lane 15 16 GT/s equalization controls.
- PCIe margining and readiness-time reporting: margining enhanced capability, port cap/status, lane 0 through lane 15 margining control/status pairs, RTR enhanced capability, and `RTR_DATA1/2`.

This is the densest part of the chunk. It describes status and control fields for PCIe error containment, link training, lane equalization, margining, ACS/PASID/ARI/LTR negotiation, BAR sizing metadata, and power management capability reporting.

### DEV0 EPF4 PCI configuration start, lines 11473-12291

Line 11473 starts a new generated address-block comment, `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, and the macros switch to `BIF_CFG_DEV0_EPF4_*`.

Visible `DEV0_EPF4` groups mirror the earlier endpoint-function layout but only through the beginning of the enhanced BAR block within this chunk:

- PCI identity and command/status fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- BAR, subsystem, ROM, capability pointer, and interrupt fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- Vendor and PM capability fields: `VENDOR_CAP_LIST`, `ADAPTER_ID_W`, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe device/link capabilities and controls: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X and SATA capability fields: the same message, mask, pending, table, PBA, SATA cap, and IDP fields visible for `DEV2_EPF0`.
- Vendor-specific and AER fields: vendor-specific extended capability, AER capability, uncorrectable/correctable status and masks, severity control, header logs, and TLP prefix logs.
- BAR enhanced capability through `PCIE_BAR6_CAP`. The control fields for BAR6 begin after the requested line range.

## Control Flow and State

There is no C control flow in this chunk. Runtime control flow is entirely external: AMDGPU code includes this header, combines these shifts/masks with register offsets, and uses register access helpers such as `RREG32*`, `WREG32*`, `REG_SET_FIELD`, and `REG_GET_FIELD`.

The represented state is hardware configuration space and PCIe capability state, not software-owned memory:

- Configuration state: command enables, BAR sizing/control, ROM base, subsystem IDs, MSI/MSI-X table configuration, power-management controls, ACS/PASID/ARI/DLF enables, VC resource controls, DPA controls, and lane/margining controls.
- Status state: PCI status/error bits, link status/training bits, AER uncorrectable/correctable status, VC negotiation and arbitration status, MSI pending bits, DPA status, data-link feature status, parity mismatch status, lane error status, margining status, and readiness-time validity.
- Descriptor or metadata state: capability IDs, versions, next pointers, MSI/MSI-X vector and table metadata, BAR supported-size fields, AER header/TLP-prefix logs, vendor-specific scratch fields, and PCIe link/device capability values.

## Dependencies

- This chunk depends on the outer include guard and generated-file context from earlier in `nbio_7_11_0_sh_mask.h`.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`, which supplies register addresses such as `regBIF_CFG_DEV0_EPF4_0_*`; this file supplies only field shifts and masks.
- The matching NBIO 7.11.0 runtime consumer in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both `nbio_7_11_0_offset.h` and `nbio_7_11_0_sh_mask.h`. That C file primarily uses other NBIO fields in the same generated headers; the macros in this chunk are part of the same public register definition surface.
- Display resource code under `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/` and `dcn351/` includes the NBIO 7.11.0 offset header but not this mask header in the visible include search.
- Semantic interpretation depends on the PCI/PCIe configuration-space contract and AMD NBIO hardware documentation. The macro names identify fields but do not encode access type, reset value, write-one-to-clear behavior, or hardware sequencing requirements.

## Risks

- This is generated hardware contract data. Manual changes can break PCIe configuration, interrupt delivery, error reporting, link training, or capability discovery while still compiling cleanly.
- Several masks use bit 31, for example `0x80000000L`, and many masks cover 32-bit fields. Consumers should continue using unsigned 32-bit register values and existing AMDGPU bitfield helpers to avoid signedness or truncation mistakes.
- The same macro style is used for read-only capability bits, writable control bits, sticky status bits, and log registers. Call sites must know the register access semantics externally.
- AER, ACS, PASID, ARI, DPA, margining, 16 GT/s equalization, FLR, and D3/D0 timing fields can affect reliability, isolation, peer-to-peer routing, error containment, and PCIe link behavior. Incorrect writes may cause device reset, failed training, hidden errors, or broken interrupt routing.
- The `DEV2_EPF0` and `DEV0_EPF4` sections are highly repetitive but not guaranteed to be interchangeable. Copying offsets or field names between endpoint functions without checking the matching offset header can target the wrong function or capability instance.
- Chunk-local processing is risky because the range starts and ends on partial register boundaries.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV2_EPF0_HEADER__HEADER_TYPE__SHIFT`, `BIF_CFG_DEV2_EPF0_HEADER__DEVICE_TYPE__SHIFT`, and the `//BIF_CFG_DEV2_EPF0_HEADER` comment are immediately before line 9843.
- Earlier `DEV2_EPF0` PCI identity fields such as vendor/device ID, command/status, revision/class, cache-line, and latency are outside this chunk.
- `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CNTL` starts at line 12292 after this chunk, and subsequent `DEV0_EPF4` power-budget/DPA/secondary/ACS/PASID/LTR/ARI/DLF/16GT/margining/RTR definitions likely continue in later chunks.
- Register addresses and base-index definitions are outside this mask header in the matching NBIO 7.11.0 offset header.
- Runtime access semantics and sequencing are unresolved from this generated header alone and must be inferred from AMDGPU call sites plus hardware documentation.
