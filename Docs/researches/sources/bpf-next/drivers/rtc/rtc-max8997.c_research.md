# Research: sources/bpf-next/drivers/rtc/rtc-max8997.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max8997.c`
- Purpose: MAX8997 RTC driver with alarm support plus PMIC-specific WTSR/SMPL watchdog/power-loss configuration.
- Important symbols/configuration: module params `wtsr_en` and `smpl_en`; update register write with mandatory 20ms delay; weekday stored as one-hot bit; alarm start/stop manipulates per-field enable bits; WTSR/SMPL configuration through `MAX8997_RTC_WTSR_SMPL`.
- Dependencies/integration: parent MAX8997 MFD, RTC I2C client, IRQ domain mapping, RTC core.
- Risks/study notes: init forces binary and 24-hour mode; shutdown explicitly disables WTSR/SMPL; alarm enable semantics vary by field nonzero state, so blank month/year/date fields suppress matching on those fields.
