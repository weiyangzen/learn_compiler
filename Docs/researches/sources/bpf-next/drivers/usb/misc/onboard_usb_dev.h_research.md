# Research: sources/bpf-next/drivers/usb/misc/onboard_usb_dev.h

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/onboard_usb_dev.h`
- Purpose: shared configuration header defining per-compatible power/reset metadata and the OF match table consumed by the onboard USB platform driver.
- Important symbols/config: `MAX_SUPPLIES`, `struct onboard_dev_pdata`, and many `static const` pdata instances such as `microchip_usb5744_data`, `parade_ps5511_data`, `bison_intcamera_data`, and `usb_a_conn_data`.
- Dependencies: OF matching and the platform driver in `onboard_usb_dev.c`.
- Integration role: each `compatible` entry in `onboard_dev_match[]` maps to a small hardware policy bundle: reset pulse width, optional power-on delay, number and names of regulators, and whether the device is treated as a hub.
- Risks: supply count is hard-limited to two here, which constrains future compatibles unless the ABI/header changes; pdata is compile-time/static, so quirks are only expressible through DT compatible selection.
- Study notes: visibility of the `always_powered_in_suspend` sysfs attribute depends on `is_hub`, which is sourced from these pdata entries.
