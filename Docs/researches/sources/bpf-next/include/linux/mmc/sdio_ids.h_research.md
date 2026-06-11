# Research: sources/bpf-next/include/linux/mmc/sdio_ids.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/sdio_ids.h`
- Purpose: SDIO standard class codes and a catalog of vendor/device IDs used for driver matching.
- Important symbols/config:
  - Standard interface classes like `SDIO_CLASS_UART`, `SDIO_CLASS_WLAN`, `SDIO_CLASS_BT_*`.
  - Many `SDIO_VENDOR_ID_*` and `SDIO_DEVICE_ID_*` constants for common devices.
- Dependencies/integration:
  - Used in SDIO driver ID tables with `struct sdio_device_id`.
- Risks:
  - Pure constant table; main risk is stale or incorrect ID usage in drivers.
- Study notes:
  - This file is declarative inventory, not logic.
