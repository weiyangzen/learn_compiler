# Chunk Research: chunk_d58d62aacd5b_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 12327-14797

## Scope

This chunk is part of a generated AMD NBIO 2.3 register shift/mask header. It contains only C preprocessor `#define` constants and register-group comments; there are no functions, structs, inline helpers, conditionals, or executable control flow. The exposed API surface is the macro names consumed by low-level AMDGPU/NBIO code when packing or extracting register bitfields.

The line range starts in the middle of the `SYSHUB_TRANS_IDLE_SOCCLK` mask list and ends in the middle of the `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` definition.

## APIs And Macro Groups

The macros follow the file-wide generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted bit mask.

Major register groups visible in this chunk:

- `SYSHUB_*_SOCCLK`, `SYSHUB_*_SHUBCLK`, and `SYSHUB_*_LCLK` fields for system-hub idle status, timers, medium-grain clock-gating controls, scratch registers, class masks, hang behavior, doorbell reset, deep-sleep controls, and USB selection.
- `HST_CLK0_*_CNTL` and `DMA_CLK0_*` fields for FLR/link-reset-on-reset behavior, QoS mode/min/max/static override values, and read/write WRR weights.
- `NIC400_*` interconnect fields for issue override controls, ASIB QoS enable/mode bits, outstanding transaction limits, AW/AR rate parameters, target/ki flow-control latencies, and QoS ranges.
- `SION_*` fields in address block `nbio_nbif0_nbif_sion_SIONDEC`, covering CL0-CL3 read response, write response, request, and pool-credit allocation 64-bit register pairs, plus SION clock-gating soft overrides and livelock/watchdog settings.
- `SHUB_*` reset fields in address block `nbio_nbif0_gdc_rst_GDCRST_DEC`, including PF FLR reset, GFX driver reset, link reset, PF0 VF FLR reset, hard/soft reset enables, and SDP port reset bits.
- `GDCL_*`, `GDCSOC_*`, and `GDCSHUB_*` RAS fields in address block `nbio_nbif0_gdc_ras_gdc_ras_regblk`, including central status bits, leaf control enables, leaf misc controls, and leaf status flags.
- `BIF_CFG_DEV0_SWDS_*` PCI/PCIe configuration-space fields in address block `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, including vendor/device IDs, command/status, class/revision/header/BIST, BARs, bridge bus/window registers, interrupt and bridge control, power management capability, PCIe capability, device/link/slot capability and control/status, MSI, SSID, vendor-specific enhanced capability, virtual-channel capability, serial number, AER, secondary PCIe capability, lane equalization, ACS, data-link feature, 16GT PHY capability, and lane margining registers.

## Control Flow

There is no runtime control flow in this chunk. The effective usage pattern is compile-time symbolic access: driver code includes this header, reads or writes a hardware register through separate address definitions and MMIO helpers, and applies these shift/mask constants to compose or decode field values.

Repeated macro families imply external control paths, but those paths are not implemented here:

- Reset flows can set `SHUB_*_RST` and `*_RESET_EN` fields.
- Clock and power-management flows can set `SYSHUB_MGCG_*`, `SYSHUB_DS_*`, PCIe PM, and link-control fields.
- Error-handling/RAS flows can inspect or program `GDCSOC_RAS_*`, `GDCSHUB_RAS_*`, and PCIe AER status/mask/severity fields.
- PCIe training/tuning flows can inspect link status, program link controls, and use per-lane equalization/margining fields.

## State

The header defines no software-owned state. The state represented by these macros lives in hardware registers:

- Single-bit booleans: enables, reset requests, status flags, interrupt enables, error indicators, and capability flags.
- Packed numeric fields: QoS values, outstanding transaction counts, WRR weights, latency thresholds, bus numbers, address window fields, port numbers, VC IDs, lane presets, margining receiver/type/payload data, and AER first-error pointers.
- Full-width fields: scratch registers, BAR/address/log values, SION 32-bit halves of 64-bit burst/slot/credit values, PCIe header logs, and TLP prefix logs.

Many registers are logically paired or repeated across instances. Examples include SION `REG0`/`REG1` low/high halves, CL0-CL3 repeated SION resources, NIC400 ASIB0/ASIB1 QoS families, GDCSOC leaf0-leaf5 RAS families, PCIe lane0-lane15 equalization families, and lane0-lane4 margining control/status families visible before the chunk ends.

## Dependencies

This chunk depends on the surrounding generated register map for useful context:

- Address/offset macros for these registers are not in this line range. Consumers need the matching `nbio_2_3_offset.h` or adjacent register-definition header to know where these bitfields apply.
- Register access helpers are external to this header, typically AMDGPU/NBIO MMIO or indexed-register helpers.
- Field meanings are tied to AMD NBIO 2.3 hardware and PCI/PCIe specifications; this header only encodes bit positions and masks.
- Earlier and later lines in the same header complete repeated macro families split by the chunk boundaries.

## Risks

- Because this is generated hardware contract data, incorrect edits to any mask or shift would silently corrupt register programming.
- The chunk has repeated families with near-identical names; copy/paste or search-based updates can easily target the wrong instance, lane, clock domain, or leaf.
- Several fields use `_MASK_MASK` suffixes where the register field itself is named `*_MASK`; consumers must distinguish generated naming from typographical errors.
- Some definitions expose broad `0xFFFFFFFFL` fields. Callers must still respect register access size, write-one-to-clear behavior, reserved bits, and hardware-specific side effects that are not documented here.
- The reset and RAS macros represent high-impact hardware control/status paths; misuse can reset functional blocks, mask errors, or alter error propagation.
- PCIe bridge/window and capability macros are mixed with AMD-specific extended capability fields; code using them must preserve PCI/PCIe semantics and reserved bits.

## Unresolved Cross-Chunk References

- Lines before 12327 contain the start of `SYSHUB_TRANS_IDLE_SOCCLK`, including shift definitions and masks for VF0-VF9. This chunk only covers masks for VF10-VF30 and PF.
- The address block that precedes the initial `SYSHUB_*` and `NIC400_*` macros is outside this chunk, so the exact register block context for lines 12327-12706 is inherited from earlier lines.
- Lines after 14797 complete `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` with its margin payload shift and all masks, then continue the remaining lane-5 and later lane margining definitions.
- Any merged per-file report should reconcile this chunk with adjacent chunks to avoid treating split macro families as incomplete hardware definitions.
