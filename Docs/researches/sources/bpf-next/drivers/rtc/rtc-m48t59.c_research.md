# Research: sources/bpf-next/drivers/rtc/rtc-m48t59.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-m48t59.c`
- Purpose: RTC/NVRAM driver for M48T59-family parts, supporting both memory-mapped and I/O-mapped access, optional alarms, and nvmem export.
- Important symbols/configuration: access macros dispatch through platform data callbacks; chip type in `m48t59_plat_data->type` selects register offset and alarm availability; NVRAM hooks `m48t59_nvram_read/write()` register battery-backed storage below the RTC register window.
- Dependencies/integration: platform resources plus optional platform-supplied byte ops, RTC core, nvmem subsystem, optional IRQ.
- Risks/study notes: alarm support is disabled for M48T02/M48T08; `setalarm()` accepts wildcard day by translating invalid `tm_mday` to current day; NVRAM read/write ignore the passed `offset` and iterate from zero, which is notable if caller expects offset-relative behavior.
