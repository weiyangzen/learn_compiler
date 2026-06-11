# Research: sources/bpf-next/drivers/input/touchscreen/wdt87xx_i2c.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/wdt87xx_i2c.c`
- Purpose: Weida WDT87xx multitouch I2C driver with substantial in-driver firmware/config update support.
- Important symbols/config: HID-like feature/descriptor helpers (`wdt87xx_get_desc`, `get_string`, `get_feature`, `set_feature`), firmware RIFF/WHIF chunk parsing, page-wise flash programming with checksum verification, sysfs attributes `config_csum`, `fw_version`, `plat_id`, `update_config`, `update_fw`, and MT report parsing from fixed v1 packet layouts.
- Dependencies: I2C, firmware loader, ACPI (`WDHT0001`), threaded IRQs, input MT direct mode, sysfs attribute groups.
- Integration role: probe fetches controller parameters, creates a 10-slot MT input device, and exposes userspace-triggered firmware/config flashing through sysfs store methods.
- Risks/study notes: firmware updates are side-effectful on any sysfs write payload, rely on timing delays and IRQ suppression, and validate config chunks less strictly than firmware chunks; event parsing appears hard-wired to the v1/raw 74-byte format despite legacy constants also being present.
