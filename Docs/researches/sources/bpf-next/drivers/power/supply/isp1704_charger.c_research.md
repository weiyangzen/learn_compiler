# Research: sources/bpf-next/drivers/power/supply/isp1704_charger.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/isp1704_charger.c`
- Purpose: ULPI/USB charger-detection driver for NXP ISP1704/1707 transceivers; it distinguishes plain USB, CDP, and DCP and exposes charger presence/current through `power_supply`.
- Important symbols/config: detection logic lives in `isp1704_charger_verify()`, `isp1704_charger_detect()`, and `isp1704_charger_type()` and works by manipulating ULPI OTG/function-control/vendor power-control registers; USB PHY events are handled asynchronously in `isp1704_charger_work()`.
- Dependencies/integration: requires a USB PHY, ULPI register access via `usb_phy_io_{read,write}()`, an `"nxp,enable"` GPIO, optional DT `"usb-phy"` phandle, and optionally a gadget instance whose pullups are disconnected/reconnected during detection.
- Risks/study notes: the driver deliberately interferes with gadget pullups and comments admit this can disrupt enumeration; `current_max` is populated as `500` / `1800`, which looks like mA while the property convention is typically microamps; a function-local static mutex serializes work across all instances, not just one device.
