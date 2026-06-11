## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It defines `#define` constants for field shifts and masks used to access PCI/PCIe configuration-space registers for SR-IOV virtual functions under `DEV0_EPF0`, mainly `VF3_1`, `VF4_1`, `VF5_1`, and the beginning of `VF6_1`.

Purpose: provide compile-time symbolic names for extracting or programming hardware register fields. Each register field has a `__SHIFT` value and a matching `_MASK`, e.g. `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` with `..._MASK`. The values map PCIe capability layout bits such as command/status, link capabilities, device control/status, MSI/MSI-X, AER, ATS, and ARI.

Important symbol groups visible:
- `BIF_CFG_DEV0_EPF0_VF*_1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields: standard PCI config header fields.
- `..._PCIE_CAP_LIST`, `..._PCIE_CAP`, `..._DEVICE_CAP`, `..._DEVICE_CNTL`, `..._LINK_CAP`, `..._LINK_CNTL`, `..._LINK_STATUS`: PCIe capability and link management fields.
- `..._DEVICE_CAP2`, `..._DEVICE_CNTL2`, `..._LINK_CAP2`, `..._LINK_CNTL2`, `..._LINK_STATUS2`: PCIe extended capability/control for timeout, ARI, atomics, LTR, OBFF, ten-bit tags, compliance, equalization, and DRS-related bits.
- `..._MSI_*` and `..._MSIX_*`: interrupt capability fields, message address/data/mask/pending, MSI-X table/PBA BIR and offset.
- `..._PCIE_ADV_ERR_*`, `..._PCIE_UNCORR_ERR_*`, `..._PCIE_CORR_ERR_*`, `..._PCIE_HDR_LOG*`, `..._PCIE_TLP_PREFIX_LOG*`: Advanced Error Reporting status, mask, severity, and log fields.
- `..._PCIE_ATS_*` and `..._PCIE_ARI_*`: Address Translation Service and Alternative Routing-ID Interpretation capability/control fields.

Dependencies are preprocessor-only: this chunk introduces no includes, types, functions, or runtime code. Consumers are expected to combine these masks/shifts with register read/write helpers elsewhere in the AMD DRM driver. The naming convention encodes the hardware block, virtual function number, register, and field, so integration depends on exact string matching with generated register address headers and driver macros.

Integration role: this file is ABI/binary-tooling relevant in the sense that the constants describe hardware register layouts. Driver code using these symbols can safely read, mask, shift, and write PCIe/NBIO fields without hardcoding bit positions. The repeated `VF4`, `VF5`, and `VF6` blocks appear structurally identical to the preceding `VF3` block visible here, suggesting per-virtual-function register replicas.

Risks:
- Any incorrect mask or shift silently programs the wrong hardware bits; there is no type checking.
- Many names are extremely similar across VF indices, so copy/paste or search/replace mistakes are easy.
- Some masks cover reserved or multi-bit fields, e.g. `OBFF_EN_MASK 0x6000L`, `DRS_SIGNALING_CONTROL_MASK 0xC000L`; callers must preserve unrelated bits during read-modify-write.
- The chunk starts mid-definition and ends mid-`VF6_1_PCIE_UNCORR_ERR_STATUS`, so this is only a partial view of the full header.

Study notes: treat this as generated hardware metadata, not hand-written logic. When reading call sites, focus on which VF index is selected, whether fields are shifted after masking, and whether writes preserve reserved bits. For AER/MSI/MSI-X/ATS/ARI behavior, compare the field names directly against PCIe specification concepts, but do not assume policy from this header alone.
