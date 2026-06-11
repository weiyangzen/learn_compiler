# Research: sources/bpf-next/drivers/rtc/sysfs.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/rtc/sysfs.c`
Purpose: Core RTC sysfs interface implementation for common attributes such as time, date, wakealarm, offset, and range.

Important symbols/configuration:
- Read-only attributes: `name`, `date`, `time`, `since_epoch`, `hctosys`, `range`.
- Read-write attributes: `max_user_freq`, `wakealarm`, `offset`.
- `rtc_attr_is_visible()` hides `wakealarm`, `offset`, and `range` when the device lacks the supporting feature/ops.
- `rtc_add_groups()` / `rtc_add_group()` let RTC drivers append custom attribute groups.

Dependencies:
- RTC core APIs (`rtc_read_time`, `rtc_read_alarm`, `rtc_set_alarm`, `rtc_read_offset`, `rtc_set_offset`), generic sysfs attribute machinery.

Integration role:
- Shared subsystem glue: every RTC device gets these attributes unless filtered by visibility rules.
- `wakealarm_store()` implements relative (`+`), push (`+=`), absolute, and disable semantics centrally.

Risks:
- `wakealarm_store()` has only light protection against concurrent userspace alarm updates and explicitly notes lack of `/dev/rtcN`-style locking.
- Visibility check for offset only tests `set_offset`; a read-only offset provider would still hide the attribute.
- `range_show()` suppresses output when min/max difference is zero, not when values are semantically invalid.

Study notes:
- Wakealarm semantics assume one-shot behavior; drivers for repeating alarms must disable the hardware alarm after trigger.
- `hctosys` is compile-time-device-name based, not a runtime RTC property.
