# Research: sources/bpf-next/drivers/rtc/rtc-optee.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-optee.c`
- Purpose: RTC frontend to an OP-TEE pseudo trusted application, including optional offset correction and alarm/event waiting via a dedicated kernel thread.
- Important symbols: PTA command enum `PTA_CMD_RTC_*`, shared-memory structs `optee_rtc_time/alarm/info`, `struct optee_rtc`, `optee_rtc_handle_alarm_event()`.
- Dependencies/integration: TEE client driver matched by UUID, two OP-TEE sessions when alarm support exists, kernel shared memory, RTC class ops including `read_offset`/`set_offset`.
- Risks: driver complexity is dominated by two-session coordination and a long-lived `kthread` waiting on alarm events; feature bits are discovered at runtime, so unsupported functionality must be cleared after RTC registration; teardown depends on successfully canceling wait-alarm from the primary session.
- Study notes: `GET_INF` supplies version, feature bits, and RTC range; if alarm support is present, a second session is opened because OP-TEE sessions cannot serve parallel blocking and non-blocking calls.
