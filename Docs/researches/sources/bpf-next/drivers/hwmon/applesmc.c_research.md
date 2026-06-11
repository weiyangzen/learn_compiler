# Research: sources/bpf-next/drivers/hwmon/applesmc.c

Source group: `group-001880-d718994f92b1`
Grouped report: `Docs/researches/groups/group-001880-d718994f92b1_research.md`

## `sources/bpf-next/drivers/hwmon/applesmc.c`
- Purpose: platform/port-I/O driver for Intel Apple SMC, covering hwmon-style sensors plus accelerometer input, fan control, ambient light, and keyboard backlight.
- Important symbols: low-level transaction helpers `wait_status()`, `send_byte()`, `read_smc()`, `write_smc()`; register-cache model `struct applesmc_entry` and global `smcreg`; dynamic sysfs node builders `applesmc_create_nodes()` / `applesmc_destroy_nodes()`.
- Integration role: module init claims I/O ports `0x300-0x31f`, registers a platform driver/device, builds custom sysfs files directly on the platform device, registers a hwmon device, an input polled accelerometer, and an LED class device for keyboard backlight.
- Discovery model: SMC keys are enumerated lazily via `APPLESMC_GET_KEY_BY_INDEX_CMD` and cached; temperature keys are indexed by scanning the keyspace between `"T"` and `"U"` and filtering for type `"sp78"`.
- Dependencies: raw x86 port I/O, DMI whitelist, mutex-protected SMC access, input polling, workqueue for LED writes, PM resume/restore hooks.
- Risks/study notes: nearly all driver state is global/singleton (`pdev`, `hwmon_dev`, `smcreg`, `key_at_index`), so the code assumes one device instance; light-sensor parsing uses a static cached data length; sysfs surface is custom rather than the modern `hwmon_chip_info` API.
