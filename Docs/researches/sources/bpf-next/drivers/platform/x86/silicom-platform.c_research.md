# Research: sources/bpf-next/drivers/platform/x86/silicom-platform.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/silicom-platform.c`
- Purpose: platform driver for Silicom appliances with a MEC170x EC, exposing multicolor LEDs, GPIOs, hwmon fan/temperature readings, and a few sysfs controls such as EFUSE status and EC-triggered power cycle.
- Important symbols/configuration: indirect EC I/O at `0x0800`; board-specific `silicom_platform_info` selected by DMI; multicolor LED definitions (`plat_0222_*`, `cordoba_*`) describe LED-to-channel mappings; `silicom_gpio_chip` maps MEC channels to named GPIO lines; sysfs attributes are `efuse_status`, `uc_version`, and `power_cycle`.
- Dependencies/integration: uses DMI to choose one of several board layouts, then creates a platform bundle and registers with LED multicolor, GPIO, and hwmon subsystems. All indirect EC access is serialized by `mec_io_mutex`.
- Risks: a large amount of behavior depends on hardcoded channel maps and active-low semantics; global `__initdata` pointers (`silicom_led_info`, `silicom_gpiochip`, `silicom_gpio_channels`) assume one selected platform layout; `power_cycle_store()` triggers hardware action on any nonzero write.
- Study notes: the file mixes board description and driver logic. The reusable core is the MEC indirect port access layer; the rest is mostly declarative mapping of channels to subsystem objects.
