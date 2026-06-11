# Research: sources/bpf-next/drivers/platform/chrome/cros_hps_i2c.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_hps_i2c.c`
- Purpose: manages power for a ChromeOS human presence sensor over I2C, surfaced as a misc char device whose open count controls runtime PM.
- Important symbols: `struct hps_drvdata` holds client, miscdevice, and enable GPIO; `hps_open()` calls `pm_runtime_resume_and_get()`, `hps_release()` calls `pm_runtime_put()`; runtime PM callbacks `hps_suspend()`/`hps_resume()` toggle the GPIO.
- Dependencies/config: I2C, ACPI ID `GOOG0020`, miscdevice, gpiod, runtime PM.
- Integration role: minimal userspace-visible handle named `cros-hps`; no read/write/ioctl API, only lifetime-based power control.
- Risks: device node name is global (`"cros-hps"`), so multiple devices would collide; remove path forcibly powers sensor back on to restore firmware default; no explicit synchronization beyond runtime PM.
- Study notes: probe preserves firmware-on state by requesting `enable` GPIO as `GPIOD_OUT_HIGH`, then powers off after registration.
