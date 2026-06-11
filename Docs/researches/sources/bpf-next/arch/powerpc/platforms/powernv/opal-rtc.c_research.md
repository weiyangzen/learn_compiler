# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-rtc.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-rtc.c`
- Purpose: converts OPAL RTC/TPO capability into an `opal-rtc` platform device and provides boot-time RTC read support.
- Important symbols/config: `opal_to_tm()`, `opal_get_boot_time()`, `opal_time_init()`, tokens `OPAL_RTC_READ` and `OPAL_READ_TPO`.
- Dependencies: OPAL RTC read API, BCD conversion, rtc core helpers, OF platform device creation.
- Integration role: early boot timestamp acquisition plus deferred device creation so a higher-level RTC driver can bind.
- Risks: boot-time read busy-loops with `mdelay()` and optional `opal_poll_events()`; if firmware lacks the `/ibm,opal/rtc` node but has tokens, a synthetic platform device is registered.
- Study notes: date/time fields are BCD-encoded in OPAL format, with no weekday data.
