# Research: sources/bpf-next/drivers/watchdog/bcm2835_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/bcm2835_wdt.c`
- Purpose: Broadcom BCM2835 watchdog driver that also doubles as a platform power-off mechanism on Raspberry Pi systems.
- Important symbols/config: PM block registers `PM_RSTC`, `PM_RSTS`, `PM_WDOG`, password constant `0x5a000000`, and conversion helpers between seconds and hardware ticks. Global `bcm2835_power_off_wdt` supports `pm_power_off`.
- Hardware behavior: start writes watchdog ticks then configures full reset in `PM_RSTC`; stop writes `PM_RSTC_RESET`. Restart uses a very short ~150 µs timeout. Poweroff marks a special halt pattern in `PM_RSTS` so firmware will not reboot after reset.
- Dependencies/integration: sits under a parent `bcm2835_pm` device and reuses its MMIO base, uses watchdog core registration, and conditionally installs a global `pm_power_off` handler if the parent DT node is a system power controller.
- Risks: firmware interpretation of `PM_RSTS` is part of the contract; misuse can affect reboot/boot partition behavior. `bcm2835_wdt_wdd` is a static global watchdog_device, so the driver assumes singleton usage.
- Study notes: this file is a good example of a watchdog driver that integrates with broader platform reset/poweroff semantics rather than only `/dev/watchdog`.
