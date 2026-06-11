# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-watchdog.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-watchdog.c`
- Purpose: watchdog driver backed by MCU watchdog commands.
- Important symbols: start/stop/ping all map to simple MCU state writes; `omnia_wdt_set_timeout()` writes deciseconds; `omnia_wdt_get_timeleft()` reads and converts back to seconds; module params `timeout` and `nowayout` feed watchdog registration.
- Dependencies/config: watchdog core, MCU command helpers, `linux/units.h` for `DECI`.
- Integration role: optional watchdog registration during MCU probe when firmware supports `OMNIA_FEAT_WDT_PING`.
- Risks: `omnia_wdt_set_timeout()` return value is ignored during initial registration; hardware-running status is inferred from a one-byte read at probe time; conversion truncates deciseconds to whole seconds.
- Study notes: timeout range derives from 16-bit decisecond storage (`65535 / DECI`).
