# Research: sources/bpf-next/drivers/rtc/rtc-opal.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-opal.c`
- Purpose: Firmware-backed RTC driver using IBM OPAL calls for wall-clock time and timed power-on (TPO) alarms.
- Important symbols: BCD conversion helpers `opal_to_tm()`/`tm_to_opal()`, synchronous time ops `opal_rtc_read/write`, async TPO ops `opal_tpo_read/write`, `opal_async_*` token flow.
- Dependencies/integration: platform driver gated by `firmware_has_feature(FW_FEATURE_OPAL)`, OF/platform IDs, OPAL firmware ABI.
- Risks: alarm/TPO support is conditional on DT properties and not interrupt-driven; TPO only meaningfully uses hour/minute even though conversion passes through full `rtc_time`; firmware errors `OPAL_HARDWARE`/`OPAL_INTERNAL_ERROR` are retried but still collapse to generic `-EIO`.
- Study notes: the driver explicitly handles `OPAL_BUSY_EVENT` by sleeping and polling OPAL events; `read_alarm()` returns `-ENOENT` when firmware reports no TPO programmed.
