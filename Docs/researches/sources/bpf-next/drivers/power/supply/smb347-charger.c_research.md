# Research: sources/bpf-next/drivers/power/supply/smb347-charger.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/smb347-charger.c`
- Full-featured Summit SMB345/347/358 charger driver using `regmap`, two optional input `power_supply` instances (`mains` and `usb`), and an OTG/VBUS regulator; platform/battery data is translated into hardware lookup-table encodings for current, voltage, temperature limits, and current compensation.
- Important pieces are the per-chip lookup tables (`fcc_tbl`, `pcc_tbl`, `tc_tbl`, `icl_tbl`, `ccc_tbl`), the writable-config window controlled by `CMD_A_ALLOW_WRITE`, power-source tracking from undervoltage IRQ/status bits, and `smb347_get_battery_info()` which imports limits from `power_supply_battery_info`.
- Integration/risk notes: DT controls supported inputs, OTG, enable polarity, current limits, temperature policy, and some OTG quirks like `summit,needs-inok-toggle`. Study IRQ interactions and writable-window sequencing carefully: the driver often disables the IRQ around configuration/property reads, but there is still plenty of stateful register choreography and no broader locking beyond that.
