## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a partial view of an AMDGPU NBIO 2.3 register shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bitfields, primarily for SR-IOV virtual functions `VF8` through the start of `VF12` under `BIF_CFG_DEV0_EPF0_*`. The file is data-like hardware ABI surface: driver code can include it to extract or set fields in MMIO/config register values without hardcoding bit positions.

Important symbols are generated `#define`s following the pattern:

`BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`  
`BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

Visible register groups include PCI identity/header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, ROM base, subsystem IDs), PCIe capability fields (`PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`), interrupt capabilities (`MSI_*`, `MSIX_*`), vendor-specific enhanced capability fields, Advanced Error Reporting (`PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status/mask/severity, header/TLP prefix logs), ATS capability/control, and ARI capability/control.

The constants encode PCIe standard bit layouts: examples include `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `INITIATE_FLR`, link speed/width/status, MSI/MSI-X enable/table/PBA fields, AER status bits such as `CPL_TIMEOUT`, `ECRC_ERR`, `ACS_VIOLATION`, and ATS/ARI enablement. Repeated blocks for `VF9`, `VF10`, and `VF11` are structurally identical in the visible chunk, suggesting generated per-VF register definitions. The chunk also contains the tail of `VF8` AER/ATS/ARI definitions and begins `VF12`, ending mid-line at `MAX_LATENCY__MAX_LAT_MASK`, so this is not a complete file view.

Dependencies are implicit: this header has no functions, includes, types, or runtime logic in the visible chunk. Its consumers are expected to be AMD DRM/NBIO code that already knows the register addresses and uses these masks/shifts with register read/modify/write helpers. The companion address definitions are likely elsewhere or in other parts of this generated ASIC register set, but they are not visible here.

Integration role is low-level hardware binding. These macros are part of the compile-time contract between AMDGPU driver code and the NBIO PCIe configuration register layout for multiple virtual functions. Any mismatch can affect SR-IOV VF enumeration, PCIe capability reporting, interrupt setup, AER handling, ATS/ARI behavior, or FLR/link control operations.

Risks: because this is generated register metadata, manual edits are high risk. A wrong mask or shift silently corrupts bit extraction or writes to unrelated control bits. The repetition across VFs increases copy/paste or generation-error risk, especially where names contain doubled suffixes such as `*_MASK_MASK` for mask-register fields. The chunk boundary starts and ends in the middle of definitions, so conclusions about file guards, generator provenance, includes, or full VF coverage cannot be made from this view.

Study notes: read these macros as register field schemas, not executable code. For any field, use `MASK` to isolate the bits and `SHIFT` to normalize or position values. Pay attention to field width from the mask, not just the shift. The recurring VF blocks are useful for comparing per-function PCIe capability parity; visible `VF9`-`VF11` definitions appear consistent for the same registers and fields.
