# Research: sources/bpf-next/drivers/rtc/rtc-rc5t619.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rc5t619.c`
- Purpose: RTC driver for Ricoh `RC5T619`/`RN5T618` PMICs, with time, year alarm, power-on initialization recovery, and 12h/24h conversion helpers.
- Important symbols/config: `CTRL1_ALARM_ENABLED`, `CTRL1_24HR`, `CTRL2_PON`, `MONTH_CENTFLAG`, and `MDAY_DAL_EXT` drive encoding; `rtc5t619_12hour_*()` handles 12-hour register conversion.
- Dependencies: parent `rn5t618` MFD/regmap/IRQ domain, RTC core, platform device glue.
- Integration role: `probe()` locates the PMIC IRQ, disables periodic RTC mode, clears power-on/alarm flags, requests the alarm IRQ if available, and registers the RTC with a `1900..2099` range.
- Risks: `rc5t619_rtc_set_alarm()` mutates the caller-supplied `alrm->time.tm_mon` by incrementing it in place. `read_time()` rejects reads while `CTRL2_PON` is set, so the block stays invalid until explicit setup/set-time completes.
- Study notes: unlike simpler PMIC RTCs, this one preserves century via a month high bit and can operate in either 12h or 24h mode depending on control register state.
