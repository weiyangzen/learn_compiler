# Chunk Research: chunk_5459b5b4731d_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 5831-8703

## Scope

This chunk is a generated AMD NBIO 2.3 register-default header segment. It contains only preprocessor constants named `*_DEFAULT`; there are no C functions, types, runtime branches, or direct register accesses in the chunk. The constants describe reset/default values for PCIe configuration space, MSI/MSI-X structures, PCIe link/control blocks, software reset controls, and virtual-function config blocks.

The range starts in the middle of `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp` and ends after the first three constants of `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`, so both boundaries require adjacent chunks for a complete per-address-block view.

## APIs and Exposed Symbols

The chunk exposes 2,804 `#define` macros:

- `smn..._DEFAULT` constants for SMN-addressed NBIO/PCIe register defaults, including `smnBIF_CFG_DEV0_EPF0_VF23...VF30_*_DEFAULT`, `smnPCIEMSIX_*_DEFAULT`, `smnPCIEP_*_DEFAULT`, `smnPCIE_*_DEFAULT`, `smnSWRST_*_DEFAULT`, `smnCPM_*_DEFAULT`, and related link/power-management symbols.
- `cfg..._DEFAULT` constants for PCI config-space defaults, including `cfgBIF_CFG_DEV0_SWDS0_*_DEFAULT` and `cfgBIF_CFG_DEV0_EPF0_VF0_0...VF10_0_*_DEFAULT`.

These symbols are companion data for the NBIO 2.3 register offset/header set. For example, this chunk's `cfgBIF_CFG_DEV0_SWDS0_VENDOR_ID_DEFAULT` corresponds to offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. Direct users should pair a `*_DEFAULT` macro with the matching non-default register address/offset macro from neighboring generated headers.

## Address Blocks Covered

- Partial `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp` at lines 5831-5861: tail of SMN VF23 defaults, covering MSI pending/MSI-X fields, vendor-specific enhanced capability, AER, ATS, and ARI fields.
- Complete SMN virtual-function blocks `nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp` through `vf30_bifcfgdecp` at lines 5864-6436. Each block has 79 defaults with the same PCI config layout.
- `nbio_nbif0_pciemsix_0_usb_MSIXTDEC` at lines 6438-7462: 256 MSI-X table vectors, each with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` defaults, all zero.
- `nbio_nbif0_pciemsix_0_usb_MSIXPDEC` at lines 7465-7473: PBA entries `PBA_0` through `PBA_7`, all zero.
- `nbio_pcie0_pswusp0_pciedir_p` at lines 7476-7560: PCIe port/link-control defaults for TX/RX, flow control, link training, lane/link-management masks, equalization, CDR, L1 PM substates, clock gating, and save/restore registers.
- `nbio_pcie0_pciedir` at lines 7562-7700: general PCIe control/status/debug/performance/PRBS/reset/CPM defaults.
- `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp` at lines 7703-7877: SWDS0 PCI config-space defaults, including bridge class codes, PCIe capabilities, MSI, vendor-specific/VC/serial/AER/secondary/ACS/DLF/16GT/margining capability defaults.
- Complete CFG virtual-function blocks `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` through `vf9_bifcfgdecp` at lines 7880-8697. Each block has 79 defaults with the same PCI config layout.
- Partial `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp` at lines 8700-8703: only `VENDOR_ID`, `DEVICE_ID`, and `COMMAND` defaults are inside this chunk.

## Control Flow

There is no executable control flow. Include-time control is also absent in this chunk: no `#if`, `#ifdef`, macro expansion logic, or include guards appear in the requested range. The only ordering semantics are generated-address-block ordering and repeated register-layout ordering within each virtual-function block.

Consumers may use these constants in runtime initialization, reset comparison, diagnostics, register dumps, or generated tables elsewhere, but this chunk itself does not call or configure hardware.

## State and Defaults

Most VF config-space state defaults to `0x00000000`, which means reset/disabled/unprogrammed for BARs, command/status fields, interrupt line/pin fields, error logs, MSI address/data, MSI-X tables, ARI controls, and ATS controls in this generated view.

Repeated VF defaults visible in complete VF blocks include:

- `ADAPTER_ID_DEFAULT = 0x73101002`
- `CAP_PTR_DEFAULT = 0x00000048`
- `PCIE_CAP_LIST_DEFAULT = 0x0000a000`
- `PCIE_CAP_DEFAULT = 0x00000002`
- `LINK_CAP_DEFAULT = 0x00000d04`
- `DEVICE_CAP2_DEFAULT = 0x00010000`
- `LINK_CAP2_DEFAULT = 0x0000001e`
- `MSI_CAP_LIST_DEFAULT = 0x0000c000`
- `MSI_MSG_CNTL_DEFAULT = 0x00000082`
- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_DEFAULT = 0x11000000`
- `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT = 0x20020000`
- `PCIE_ATS_ENH_CAP_LIST_DEFAULT = 0x2c000000`

The MSI-X table/PBA defaults are entirely zero for the USB MSI-X decode blocks, so interrupt vector addresses, data payloads, vector controls, and pending bits are not preconfigured by these defaults.

The PCIe control blocks have non-zero defaults that represent hardware reset policy rather than software decisions in this file. Notable values include `smnPCIEP_PORT_CNTL_DEFAULT = 0x06000009`, `smnPCIE_TX_CNTL_DEFAULT = 0x00408000`, `smnPCIE_LC_TRAINING_CNTL_DEFAULT = 0x94009880`, `smnPCIE_LC_LINK_WIDTH_CNTL_DEFAULT = 0xda800006`, `smnPCIE_CNTL_DEFAULT = 0x80811000`, `smnPCIE_CONFIG_CNTL_DEFAULT = 0x0000000f`, and several software-reset defaults such as `smnSWRST_CONTROL_0_DEFAULT = 0x5600ff00` and `smnSWRST_CONTROL_5_DEFAULT = 0xfe20ffff`.

SWDS0 differs from VF blocks because it describes a PCIe bridge/downstream-port style config space: `VENDOR_ID_DEFAULT = 0x00001002`, `SUB_CLASS_DEFAULT = 0x00000004`, `BASE_CLASS_DEFAULT = 0x00000006`, `INTERRUPT_LINE_DEFAULT = 0x000000ff`, `PCIE_CAP_DEFAULT = 0x00000062`, `DEVICE_CNTL_DEFAULT = 0x00002810`, and `LINK_STATUS_DEFAULT = 0x00002001`. It also includes lane equalization defaults for lanes 0-15 set to `0x00007f7f` and margining lane controls for lanes 0-15 set to `0x00009c38`.

## Dependencies

- Depends structurally on generated NBIO 2.3 register address/offset headers, especially `nbio_2_3_offset.h`, for the actual register addresses corresponding to these default values.
- Depends semantically on PCI/PCIe config-space layout and AMD NBIO hardware definitions. Field names such as `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `MSI_MSG_CNTL`, `LINK_CAP2`, `ATS_CNTL`, `SWRST_CONTROL_*`, and `PCIE_LC_*` encode hardware register meaning not described in this default header.
- May be included by AMDGPU driver code or generated register tooling through aggregate ASIC register headers. This chunk does not include any headers itself.

## Risks

- Boundary risk: this chunk begins inside VF23 and ends inside VF10, so treating it as a complete register catalog would drop earlier VF23 defaults and later VF10 defaults.
- Generated-data risk: hand-editing any constant can silently desynchronize the default header from hardware XML/register sources and from matching offset/mask headers.
- Naming risk: SMN VF blocks use names like `smnBIF_CFG_DEV0_EPF0_VF24_*`, while CFG VF blocks use `cfgBIF_CFG_DEV0_EPF0_VF0_0_*`. Consumers must not assume the two prefixes are interchangeable.
- Repetition risk: VF blocks are highly repetitive. Automated consumers should verify index ranges and prefix conventions rather than special-case one VF block.
- Width/meaning risk: all values are emitted as 32-bit hex constants, but some names correspond to narrower PCI config fields. Consumers need the matching offset/mask/shift metadata before interpreting subfields.

## Unresolved Cross-Chunk References

- The start of `smnBIF_CFG_DEV0_EPF0_VF23_*_DEFAULT` is outside this chunk, before line 5831.
- The rest of `cfgBIF_CFG_DEV0_EPF0_VF10_0_*_DEFAULT` continues after line 8703.
- Adjacent chunks are needed to determine whether SMN VF blocks continue before VF23 or after VF30, and whether CFG VF blocks continue beyond VF10.
- Register masks, shifts, and offsets are not in this default header chunk; they must be resolved through sibling generated headers such as `nbio_2_3_offset.h` and related mask/shift headers.
