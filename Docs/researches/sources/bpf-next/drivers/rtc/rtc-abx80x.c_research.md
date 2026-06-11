# Research: sources/bpf-next/drivers/rtc/rtc-abx80x.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-abx80x.c`
- Purpose: feature-rich driver for Abracon/Micro Crystal ABx80x/RV1805 family, covering RTC, alarms, trickle charger, oscillator/autocalibration sysfs, watchdog, and battery-backed SRAM via nvmem.
- Important symbols: chip tables `enum abx80x_chip`, `abx80x_caps`; RTC ops; `abx80x_handle_irq`; sysfs attrs `autocalibration` and `oscillator`; watchdog helpers; `abx80x_nvmem_xfer`; `abx80x_setup_nvmem`.
- Dependencies/config: uses SMBus/I2C block operations, OF trickle-charge properties, `CONFIG_WATCHDOG`, and RTC nvmem helper from `nvmem.c`.
- Integration role: probes part/revision, applies chip-specific setup (including RV1805 reserved-bit and EXTI handling), optionally enables trickle charging, exposes watchdog and SRAM, and registers alarm support only if an IRQ is present.
- Risks/study notes: many features are runtime-capability-dependent (`has_tc`, `has_wdog`, IRQ presence). NVMEM access windows through `EXTRAM` banking, so study `abx80x_nvmem_xfer()` carefully if debugging persistence or partial transfers.
