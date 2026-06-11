# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_ioc.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ioc.c`
- **Purpose/integration:** Misc board-control helpers: EEPROM MAC read (`mantis_get_mac()`), GPIO bit twiddling (`mantis_gpio_set_bits()`), and stream routing between host interface and CAM (`mantis_stream_control()` toggling `MANTIS_BYPASS`).
- **Risks/study notes:** `mantis_get_mac()` reads and logs the EEPROM MAC but does not copy it into `mantis->mac_address`, so visible state retention is absent here. GPIO writes are done through `MANTIS_GPIF_ADDR`/`DOUT`, making those registers shared control points for power/reset and LNB/polarization helpers elsewhere.
