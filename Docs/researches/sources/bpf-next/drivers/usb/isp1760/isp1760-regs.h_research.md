# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-regs.h

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-regs.h`
Purpose: register map and symbolic field enumeration for ISP1760/1761/1763 host and device controllers.

Important symbols/configuration:
- Register offsets for:
  - ISP176x host controller (`ISP176x_HC_*`)
  - ISP1763 host controller (`ISP1763_HC_*`)
  - ISP176x device controller (`ISP176x_DC_*`)
  - ISP1763 device controller (`ISP1763_DC_*`)
- Field enums:
  - `enum isp176x_host_controller_fields`
  - `enum isp176x_device_controller_fields`
- Bit helpers/macros for interrupt enables and OTG/device-controller control values.

Dependencies/integration:
- Consumed by regfield tables in `isp1760-core.c` and direct register accesses in HCD/UDC code.

Risks:
- This is ABI-level hardware description; any incorrect offset/bit assignment breaks controller operation.
- Host-field enums intentionally cover both ISP1760 and ISP1763 even when register layouts differ.

Study notes:
- Treat this as the authoritative hardware vocabulary used by the rest of the driver family.
