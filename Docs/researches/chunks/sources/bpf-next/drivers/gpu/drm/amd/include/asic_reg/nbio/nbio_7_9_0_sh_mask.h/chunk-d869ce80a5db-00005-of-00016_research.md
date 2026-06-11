## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

Partial generated AMD NBIO 7.9.0 register bitfield header. This chunk defines `#define` constants for register field shifts and masks, mostly for PCIe configuration space exposed through BIF/NBIO blocks.

Purpose: provide symbolic bit positions for low-level AMDGPU register access code. The visible macros cover EPF0 SR-IOV and GPU IOV vendor-specific capability fields, then transition into EPF1 standard PCI/PCIe configuration fields.

Important symbol groups:
- `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_*`: SR-IOV VF stride, VF device ID, supported/system page sizes, VF BAR base addresses, migration state array offset.
- `BIF_CFG_DEV0_EPF0_0_*_ENH_CAP_LIST`: enhanced capability list headers with common `CAP_ID`, `CAP_VER`, `NEXT_PTR` fields.
- `DATA_LINK_FEATURE_*`, `LINK_*_16GT`, `LINK_*_32GT`: PCIe data link feature capability/status and Gen4/Gen5-style link equalization, modified TS, precoding, and no-equalization bits.
- Per-lane `LANE_0` through `LANE_15` equalization and margining control/status fields. The margining fields repeat receiver number, margin type, usage model, and payload masks.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV VSEC fields, mailbox interrupt enable/status, reset control, HVVM mailbox dwords, context, framebuffer accounting, region and P2P-over-XGMI enablement.
- `*_VF0_FB` through `*_VF30_FB`: per-VF framebuffer size/offset fields packed as low/high 16-bit halves.
- `*_OFFSETS*`: scheduler offset fields for VCN and GFX scheduler regions.
- `*_UVDnSCH_DWm` and `*_GFXnSCH_DWm`: full 32-bit scheduler dword payload fields.
- `ENGA_*` and `ENGB_*` interrupt enable/status groups: command complete, hang self-recovered, hang needs FLR, and VM busy transition bits packed per engine.
- EPF1 block starts at `addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, defining standard PCI config fields: vendor/device IDs, command/status, revision/class, BARs, ROM BAR, capability pointers, PM capability, PCIe capability, MSI/MSI-X, vendor-specific capability, and AER uncorrectable error status/mask.

Dependencies are purely preprocessor-level. The header does not include code, types, functions, or register addresses in this chunk; consumers must combine these masks/shifts with corresponding register address macros and MMIO/config-space read/write helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use `FIELD_GET`, `FIELD_PREP`, or local AMD register macros against these constants to inspect or program PCIe, SR-IOV, GPU virtualization, mailbox, interrupt, link training, and error reporting state.

Risks:
- The chunk starts mid-token (`EV0_EPF0_0_PCIE_SRIOV_VF_STRIDE`) and ends mid-macro (`PCIE_UNCORR_ERR_M`), so file boundaries and complete surrounding definitions are unavailable.
- Many repeated generated macros are easy to misuse by copying the wrong lane/VF/engine index.
- Several names contain doubled suffixes like `__DLP_ERR_MASK_MASK`, because the field itself is named `*_MASK`; this is expected generated style but can confuse review/search.
- Masks use `L` literals; consumers should ensure register values are treated with the intended unsigned width when shifting or complementing.
- No semantic values/enums are visible, only bit layouts, so interpreting field meanings requires external PCIe/AMD documentation or nearby driver code.

Study notes: read this as a hardware register schema, not hand-authored logic. The recurring pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; related registers usually share identical layouts across lanes, VFs, or engines. For analysis, group by capability block first, then by repeated index ranges.
