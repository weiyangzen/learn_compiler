## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU hardware register bitfield header. It defines `#define` constants for register field shifts and masks in NBIO 7.7.0 BIF/PCIe configuration spaces. There are no functions, structs, includes, or executable logic visible here.

Important symbol groups:
- `BIF_CFG_DEV1_RC_*`: root-complex PCIe advanced error reporting, corrected/uncorrected error masks, root error status, ACS, data link feature, 16GT PHY/equalization, lane error, and per-lane margining controls/status.
- `BIF_CFG_DEV2_RC_*`: another root-complex/bridge config block, including PCI config identity/class registers, bridge windows, PM, PCIe capability, slot capability/control/status, MSI, SSID, MSI map, vendor-specific enhanced capability, VC resources, serial number, AER, ACS, and selected 16GT/margining capability list entries.
- `BIF_CFG_DEV0_EPF0_*`: endpoint function 0 PCI config fields: vendor/device IDs, command/status, BARs, subsystem IDs, PM, PCIe device/link capabilities and controls, MSI/MSI-X, VSEC, VC resources, serial number, AER, BAR enhanced capability, power budget, DPA, secondary PCIe capability, and lane equalization fields.

Dependencies and integration role:
- This header is meant to be consumed by AMD DRM/AMDGPU register access code that reads or writes NBIO PCIe configuration registers.
- The `_SHIFT` constants identify bit offsets; `_MASK` constants isolate fields before shifting or after packing.
- Address block comments, such as `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, organize the defines by hardware register block.
- The constants are ABI/binary-tooling relevant because they encode hardware-visible bit layouts for PCIe capability/configuration space and MMIO/config register programming.

Risks and cautions:
- The chunk starts and ends mid-file; the first visible line and final `BIF_CFG_DEV0_EPF0_PCIE_LANE_13_EQUALIZATION_CNTL__UPSTREAM_PORT_8GT_TX_PRESET_MASK` line are truncated, so this view is not independently complete.
- Many names are mechanically generated. Fields whose semantic name already contains `MASK` produce identifiers like `*_MASK_MASK`; this is intentional naming, not necessarily duplication.
- Register widths vary: many fields are 8/16/32-bit PCI config fields, while masks are expressed as C integer literals with `L` suffix. Consumers must use appropriately sized register accessors.
- Incorrect shift/mask pairing can silently program the wrong PCIe capability bit, affecting link training, AER reporting, MSI/MSI-X, ACS isolation, BAR sizing, or power-management behavior.

Study notes:
- Treat this file as hardware metadata, not driver policy.
- To understand behavior, search for consumers of specific prefixes such as `BIF_CFG_DEV0_EPF0_DEVICE_CNTL__`, `*_PCIE_UNCORR_ERR_STATUS__`, or `*_LINK_CNTL2__`.
- The repeated per-lane definitions show x16-oriented PCIe support for equalization and margining.
- DEV0 EPF0 appears endpoint-oriented, while DEV1/DEV2 RC sections are root-complex/bridge-oriented within the visible chunk.
