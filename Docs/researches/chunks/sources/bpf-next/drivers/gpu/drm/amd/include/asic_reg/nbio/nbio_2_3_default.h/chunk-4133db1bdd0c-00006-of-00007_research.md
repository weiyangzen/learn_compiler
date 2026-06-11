## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMD NBIO/PCIe register-default header. It contains only preprocessor constants, mostly `#define ..._DEFAULT 0x...`, for default PCI configuration-space values across NBIO BIF configuration address blocks. The visible content is declarative data, not executable logic.

Important symbol groups:

- `cfgBIF_CFG_DEV0_EPF1_1_*_DEFAULT`: tail end of EPF1 defaults, including PCIe ACS/ATS/PASID/MC/LTR/ARI/SRIOV/TPH, 16GT PHY, link equalization, margining, VF resizable BAR, and GPU IOV vendor-specific registers.
- `cfgBIF_CFG_DEV0_EPF2_1_*_DEFAULT`: defaults for `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`; visible PCI identity is AMD vendor `0x1002`, device `0x7316`, adapter ID `0x73161002`, base class `0x0c`, subclass `0x03`, programming interface `0x30`, interrupt pin `0x03`.
- `cfgBIF_CFG_DEV0_EPF3_1_*_DEFAULT`: defaults for `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`; visible PCI identity is AMD vendor `0x1002`, device `0x7314`, adapter ID `0x73141002`, base class `0x0c`, subclass `0x80`, interrupt pin `0x04`.
- `cfgBIF_CFG_DEV0_EPF0_VF0_1_*_DEFAULT` through visible `VF27`: repeated virtual-function config-space defaults. Most identity/class fields are zeroed, while `ADAPTER_ID_DEFAULT` remains `0x73101002`, `CAP_PTR_DEFAULT` is `0x48`, PCIe capability list defaults are present, and MSI capability defaults use `MSI_MSG_CNTL_DEFAULT 0x82`.

The constants model PCI/PCIe capability layout and reset/default state: standard config header fields, BARs, PM capability, PCIe device/link capability and control registers, MSI/MSI-X fields, AER registers, ATS/ARI/PASID/ACS, TPH requester tables, DPA/power budget, 16GT equalization, lane margining, SR-IOV, and GPU IOV vendor-specific mailbox/scheduling/framebuffer fields.

Dependencies are implicit: consumers must include this header alongside matching NBIO register offset/shift/mask headers for the same ASIC generation. This file itself has no includes or type dependencies in the visible chunk; it relies entirely on C preprocessor substitution.

Integration role: these macros likely feed AMDGPU register initialization, reset-state comparison, emulation/shadow config-space setup, or generated register tables. The address-block comments are important anchors because the same register names repeat across EPFs and VFs with only the function/VF index changing.

Risks:

- The chunk begins mid-token (`AULT 0x00007f00`) and ends mid-define, so this view is incomplete.
- Values are hardware ABI-like constants; changing them can affect PCI enumeration, capability exposure, SR-IOV behavior, interrupt setup, and guest/host virtualization semantics.
- Many VF blocks are mechanically repeated; copy/paste or generator drift can produce subtle per-VF inconsistencies.
- Several capability list values encode offsets/IDs in packed hex form, so edits require PCIe spec/register-map validation rather than visual pattern matching.

Study notes: treat this file as generated register metadata. The useful reading strategy is to group by `addressBlock`, then compare identities and capability defaults across EPF2, EPF3, and the VF blocks. Pay attention to nonzero defaults such as vendor/device IDs, adapter IDs, capability pointers, MSI message control, AER masks, BAR control defaults, SR-IOV page size, lane equalization/margining values, and GPU IOV offsets.
