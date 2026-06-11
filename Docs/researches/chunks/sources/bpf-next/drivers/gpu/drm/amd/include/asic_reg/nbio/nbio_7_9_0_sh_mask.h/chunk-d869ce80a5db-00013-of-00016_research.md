## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

Partial header chunk defining AMD NBIO 7.9.0 register bitfield macros. It contains only C preprocessor constants: `__SHIFT` values and `_MASK` values for extracting or composing fields in PCIe/NBIO configuration registers. No functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- Root complex / device 0 PCIe capability fields: ACS capability/control, Data Link Feature capability/status, 16GT PHY/link status, per-lane 16GT equalization control for lanes 0-15, margining capability/status, per-lane margining control/status for lanes 0-15, and 32GT link capability/control/status.
- SR-IOV-like virtual function config blocks under address comments:
  - `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`
  - `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`
  - `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp`
- For each visible VF block, the macros mirror PCI/PCIe config-space fields: vendor/device ID, command/status, class/revision, BARs, ROM BAR, capability pointer, PCIe capability, device/link caps and controls, MSI/MSI-X, vendor-specific enhanced capability, AER status/mask/severity/header logs, ATS, and ARI.

Dependencies are implicit: consumers must combine these masks with register addresses from elsewhere and with kernel register access helpers. This chunk provides hardware ABI constants rather than standalone behavior. The naming convention encodes register, field, and operation, for example `BIF_CFG_DEV0_EPF0_VF1_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.

Integration role: this file is part of AMDGPU ASIC register metadata. Driver code can use these constants to read, modify, and write NBIO/PCIe configuration fields without hard-coding bit positions. Because the fields map PCIe capabilities, they are relevant to link training, equalization, AER error handling, MSI/MSI-X interrupt setup, ATS/ARI virtualization features, and VF PCI config emulation or access.

Risks and cautions:

- This is a hardware contract: incorrect masks or shifts can silently corrupt PCIe config fields.
- Many VF0/VF1/VF2 definitions are mechanically repeated; copy/paste or generator errors would be hard to spot by inspection.
- Several masks cover reserved or full-width fields, such as `0xFFFFFFFFL`; callers must still respect register access width and read-modify-write rules.
- The chunk starts and ends mid-file, so include guards, generation metadata, adjacent register address definitions, and later VF2 fields are not visible.
- Reserved fields and status bits should not be written blindly; many PCIe status registers use write-one-to-clear semantics, but that behavior is not documented in this chunk.

Study notes: treat this header as generated register-schema material. The useful way to read it is by capability block: ACS for peer-to-peer and access control, DLF for data-link feature negotiation, 16GT/32GT for link equalization state, margining for per-lane signal diagnostics, AER for PCIe error reporting, MSI/MSI-X for interrupts, ATS/ARI for virtualization/IOMMU-related features.
