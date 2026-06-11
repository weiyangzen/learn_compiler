# Research: sources/bpf-next/drivers/rtc/rtc-palmas.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-palmas.c`
- Purpose: RTC/alarm driver for TI Palmas PMIC family, with optional backup-battery charging configuration from DT.
- Important symbols: `struct palmas_rtc`, `PALMAS_NUM_TIME_REGS`, `palmas_{bulk_read,bulk_write,update_bits}`, `palmas_clear_interrupts()`.
- Dependencies/integration: child platform device of the Palmas MFD, OF properties `ti,backup-battery-chargeable` and `ti,backup-battery-charge-high-current`, threaded alarm IRQ.
- Risks: `read_alarm()` reports `enabled` but not `pending`; register bit naming is non-intuitive because “stop RTC” is cleared before writes and set afterward; no explicit range metadata is configured on the RTC device.
- Study notes: `read_time()` first latches counting registers using `GET_TIME`; probe can also enable backup-battery charging through PMU control registers before starting the RTC.
